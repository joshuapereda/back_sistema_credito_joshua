# Sistema de Control de Créditos — Backend

API REST para que un negocio administre sus **clientes, productos, ventas al contado o a crédito y pagos (abonos)**. Calcula totales y saldos automáticamente y muestra un resumen de lo que queda por cobrar.

## Funcionalidades

- Inicio de sesión con **JWT** (access token y refresh token).
- Gestión de usuarios, roles y permisos.
- CRUD de clientes, categorías, productos y tipos de compra.
- Registro de compras con varios productos; el precio se toma siempre de la base de datos.
- Abonos a compras a crédito, con saldo y estado (`PENDIENTE` / `PAGADO`) actualizados.
- Listados con paginación, orden y filtros.
- Subida de fotos de productos y categorías.
- Dashboard con saldo por cobrar, ventas del mes, cobros del día y productos más vendidos.
- Manejo centralizado de errores y registro de logs.

## Tecnologías

| Área | Tecnología |
|---|---|
| Lenguaje | Java 25 |
| Framework | Spring Boot 4.1.0 (Web MVC, Data JPA, Validation, Security) |
| Autenticación | JWT (jjwt 0.13.0), contraseñas con BCrypt |
| Base de datos | PostgreSQL (17 en Docker) |
| ORM | Hibernate / JPA |
| Utilidades | Lombok |
| Build | Maven (wrapper incluido) |
| Contenedores | Docker y Docker Compose |

## Cómo levantar el proyecto

Primero clona el repositorio (botón **Code** de GitHub) y entra en su carpeta.

Antes de arrancar, copia `.env.example` como `.env` y completa `DB_PASSWORD` y `JWT_SECRET`.

### Opción A: con Docker (recomendada)

Solo necesitas [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```bash
docker compose up -d --build
```

| Servicio | Dirección |
|---|---|
| API | `http://localhost:9600` |
| PostgreSQL | `localhost:5433` (base `control-clientes`) |

```bash
docker compose logs -f backend   # ver logs
docker compose down              # detener y conservar los datos
docker compose down -v           # detener y borrar la base de datos
```

> Las fotos subidas se guardan dentro del contenedor y se pierden si este se vuelve a crear.

### Opción B: en local

Requisitos: **JDK 25** y **PostgreSQL** en `localhost:5432`.

1. Crea la base de datos:

```sql
CREATE DATABASE "control-clientes";
```

2. Pon en `.env` el usuario y la contraseña de tu PostgreSQL.

3. Arranca la aplicación:

```bash
./mvnw spring-boot:run
```

En Windows:

```bash
mvnw.cmd spring-boot:run
```

Las tablas se crean automáticamente al iniciar.

## Configuración

Archivo: `src/main/resources/application.yaml`

| Propiedad | Descripción | Valor por defecto |
|---|---|---|
| `server.port` | Puerto de la API | `9600` |
| `spring.datasource.*` | Conexión a PostgreSQL | base `control-clientes` |
| `application.jwt.secret-key` | Clave para firmar los tokens | variable `JWT_SECRET` |
| `application.jwt.access-token-expiration` | Duración del access token | 15 minutos |
| `application.jwt.refresh-token-expiration` | Duración del refresh token | 7 días |
| `storage.location` | Carpeta de las fotos | `images` |

Las claves se leen del archivo `.env` o de variables de entorno (`DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET`). **No subas `.env` al repositorio.**

## Autenticación

En el primer arranque se crea un usuario administrador **solo para desarrollo**:

```http
POST http://localhost:9600/api/auth/login
Content-Type: application/json

{ "username": "Admin2026@gmail.com", "password": "Admin2026" }
```

El `username` del login es el **correo**. La respuesta incluye `accesToken` y `refreshToken`. Envía el access token en las demás peticiones:

```http
Authorization: Bearer <accesToken>
```

Para renovar los tokens usa `POST /api/auth/refresh-token` con la cabecera `authenticate: Bearer <refreshToken>`.

Son públicas las rutas `/api/auth/**` y `GET /api/files/{nombre}`. El resto requiere token.

## Endpoints

| Recurso | Ruta base | Paginación |
|---|---|---|
| Categorías | `/api/categorias` | Sí |
| Productos | `/api/productos` | Sí |
| Clientes | `/api/clientes` | Sí |
| Usuarios | `/api/usuarios` | Sí |
| Roles | `/api/roles` | Sí |
| Permisos | `/api/permisos` | Sí |
| Tipos de compra | `/api/tipoCompras` | No |
| Compras | `/api/compra` | Sí |
| Pagos | `/api/pago` | Sí |

Cada recurso ofrece `GET`, `GET /{id}`, `POST`, `PUT /{id}` y `DELETE /{id}`. Categorías y productos reciben `multipart/form-data` (para la foto); los demás reciben JSON.

| Otras rutas | Descripción |
|---|---|
| `GET /api/dashboard/resumen` | Indicadores del negocio |
| `GET /api/files/{nombre}` | Ver una foto subida |

### Paginación

`POST {ruta base}/pagination`

```json
{
  "pageNumber": 0,
  "pageSize": 10,
  "sortField": "id",
  "sortOrder": "desc",
  "filterValue": ""
}
```

## Ejemplo de uso

Después de iniciar sesión:

**1. Crear una categoría** — `POST /api/categorias` (`form-data`): `nombre`, `descripcion`, `foto` (opcional).

**2. Crear un producto** — `POST /api/productos` (`form-data`): `nombre`, `precioVenta`, `precioCompra`, `categoriaId`, `foto` (opcional).

**3. Crear un tipo de compra** — `POST /api/tipoCompras`

```json
{ "nombre": "Credito", "descripcion": "Venta a crédito", "esCredito": true }
```

**4. Registrar un cliente** — `POST /api/clientes`

```json
{
  "nombre": "Juan Perez",
  "gmail": "juan@example.com",
  "telefono": "987654321",
  "direccion": "Lima",
  "docIdentidad": "12345678"
}
```

**5. Registrar una compra** — `POST /api/compra` (usa los ids creados)

```json
{
  "clienteId": 2,
  "usuarioId": 1,
  "tipoCompraId": 1,
  "detalles": [{ "productoId": 1, "cantidad": 2 }]
}
```

**6. Registrar un abono** — `POST /api/pago`

```json
{ "compraId": 1, "monto": 50.00 }
```

## Reglas de negocio

- En una compra a **crédito** el saldo inicial es el total y queda `PENDIENTE`; al **contado** queda `PAGADO`.
- Un pago debe ser mayor a cero y no puede superar el saldo.
- Al editar o eliminar un pago se recalculan los saldos.
- No se puede eliminar un cliente que tiene compras registradas.

## Arquitectura

```
Cliente HTTP → Filtro JWT → controller → service → repository → PostgreSQL
```

```
src/main/java/
├── com/codeper/ControlClientes/
│   ├── auth/         login y JWT
│   ├── config/       seguridad y CORS
│   ├── controller/   endpoints REST
│   ├── service/      reglas de negocio
│   ├── repository/   acceso a datos y filtros
│   ├── entity/       tablas
│   ├── dto/          datos de entrada y salida
│   ├── exception/    manejo de errores
│   └── util/         datos iniciales
└── validator/        validación @UniqueName
```

Más detalle en [`docs/arquitectura.html`](docs/arquitectura.html) y [`docs/historias-usuario.md`](docs/historias-usuario.md).

## Pruebas

```bash
./mvnw test
```

Algunas pruebas pueden requerir PostgreSQL en ejecución.

## Limitaciones conocidas

- Las contraseñas de usuarios creados o editados por `/api/usuarios` se guardan sin cifrar y se cifran recién al reiniciar la aplicación; hasta entonces esos usuarios no pueden iniciar sesión.
- Los roles y permisos se guardan, pero las rutas de la API solo exigen estar autenticado.
