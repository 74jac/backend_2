# Backend II - Entrega Final: API Backend Plataforma de Eventos e Inscripciones

API RESTful completa para una **Plataforma de Eventos e Inscripciones** desarrollada en Node.js, Express y MongoDB, estructurada bajo una **arquitectura profesional en capas (`Routes` → `Controllers` → `Services` → `Repositories` → `DAOs` → `Models`) + `DTOs`**, autenticación con **Passport.js + JWT en cookies `httpOnly` firmadas**, autorización por roles (`user`, `organizer`, `admin`) y propiedad de recursos, gestión de eventos con filtros y paginación, control de cupos e inscripciones con notificaciones por email mediante **Nodemailer**.

---

## 🎯 Temática del Proyecto

La plataforma permite gestionar el ciclo de vida completo de eventos (conferencias, workshops, recitales, etc.) y la inscripción de asistentes:
- Los **organizadores (`organizer`)** y **administradores (`admin`)** pueden crear eventos, publicarlos, actualizarlos o cancelarlos (baja lógica).
- Los **usuarios (`user`)** pueden explorar eventos publicados mediante filtros avanzados, inscribirse obteniendo un ticket con código de reserva único (`reservationCode`), recibir confirmación por correo electrónico y cancelar su inscripción liberando automáticamente el cupo.

---

## 🛠 Tecnologías Utilizadas

- **Node.js** y **Express.js** (Servidor web y ruteo REST)
- **MongoDB** y **Mongoose** (Persistencia de datos y modelado con referencias `ObjectId`)
- **Passport.js** (`passport-local` y `passport-jwt`) (Estrategias `register`, `login` y `current`)
- **JSON Web Tokens (`jsonwebtoken`)** y **Cookie-Parser** (Sesiones stateless en cookies `httpOnly` firmadas)
- **Bcrypt** (Hasheo seguro de contraseñas)
- **Nodemailer** (Notificaciones por email al confirmar inscripciones)
- **Dotenv** (Gestión de variables de entorno)

---

## 🏗️ Arquitectura en Capas (DAO, Repository, Service, Controller y DTO)

```text
src/
├── config/          # Configuración de DB (db.js), variables de entorno (env.js) y Passport (passport.config.js)
├── routes/          # Definición de endpoints y aplicación de middlewares
├── middlewares/     # Autenticación 401 (auth.middleware.js), autorización 403 (authorize.middleware.js) y errores (error.middleware.js)
├── controllers/     # Coordinación exclusiva de request/response (sin lógica de negocio ni modelos)
├── services/        # Lógica de negocio (cupos, estados, duplicados, fechas, envío de emails)
├── repositories/    # Métodos orientados al dominio consumiendo DAOs (sin importar modelos Mongoose)
├── dao/             # Única capa que importa y consulta los modelos de Mongoose directamente
├── dto/             # Transformación y filtrado de respuestas (oculta password y filtra populates)
├── models/          # Esquemas de Mongoose (Users, Events, Tickets)
└── utils/           # Utilidades transversales (jwt.js, bcrypt.js, mailer.js)
```

### Responsabilidad de cada capa
1. **DAO (`src/dao/user.dao.js`, `event.dao.js`, `ticket.dao.js`)**: Únicos archivos que importan `userModel`, `eventModel` y `ticketModel`.
2. **Repository (`src/repositories/user.repository.js`, `event.repository.js`, `ticket.repository.js`)**: Consumen el DAO correspondiente y exponen métodos de dominio (`findByEmail`, `findPublishedEvents`, `countActiveTickets`, `cancelTicket`).
3. **Services (`src/services/user.services.js`, `sessions.services.js`, `event.services.js`, `ticket.services.js`)**: Concentran todas las reglas de negocio y consumen únicamente Repositories y DTOs.
4. **Controllers (`src/controllers/`)**: Extraen datos de `req`, llaman al Service y devuelven la respuesta HTTP o delegan errores a `next(error)`.
5. **DTO (`src/dto/user.dto.js`, `event.dto.js`, `ticket.dto.js`)**: Filtran todas las respuestas de usuario, evento y ticket (incluyendo `.populate()`), garantizando que **nunca se exponga `password`**.
6. **Middleware Centralizado de Errores (`src/middlewares/error.middleware.js`)**: Distingue `400` (datos inválidos), `401` (no autenticado), `403` (sin permisos), `404` (no encontrado), `409` (conflicto de negocio/duplicado/cupo) y `500` (error interno).

---

## ⚙️ Instalación, Variables de Entorno y Comandos

### 1. Clonar e instalar dependencias
```bash
git clone https://github.com/74jac/backend_2.git
cd backend_2
npm install
```

### 2. Configurar variables de entorno
Crear un archivo `.env` en la raíz copiando el formato de `.env.example`:

```env
PORT=3000
NODE_ENV=development
MONGO_URL=mongodb://localhost:27017/95160
MONGO_URI=mongodb://localhost:27017/95160
COOKIE_SECRET=tu_secreto_de_cookies
JWT_SECRET=tu_secreto_de_jwt
JWT_EXPIRES_IN=1h
MAIL_HOST=smtp-mail.outlook.com
MAIL_PORT=587
MAIL_USER=tu_correo@outlook.com
MAIL_PASS=tu_app_password
MAIL_FROM="Plataforma de Eventos <tu_correo@outlook.com>"
```

### 3. Comandos disponibles
- **Modo Desarrollo (con recarga automática `--watch`):**
  ```bash
  npm run dev
  ```
- **Modo Producción:**
  ```bash
  npm start
  ```

---

## 👥 Roles, Matriz de Permisos y Cómo Crear Usuarios de Prueba

### Roles del Sistema
- **`user`** *(por defecto en el registro público)*: Puede consultar eventos publicados, inscribirse a eventos con cupo disponible, ver sus propios tickets y cancelar sus propias inscripciones.
- **`organizer`**: Puede crear eventos y modificar o cancelar **únicamente sus propios eventos**, además de consultar la lista de inscriptos de sus eventos. No puede inscribirse a su propio evento.
- **`admin`**: Tiene acceso total (puede gestionar usuarios en `/api/users` y modificar/cancelar o ver inscriptos de cualquier evento).

| Acción / Recurso | Endpoint | Público | `user` | `organizer` | `admin` |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Registro e inicio de sesión | `POST /api/sessions/register` / `login` | ✅ | ✅ | ✅ | ✅ |
| Ver sesión actual (DTO sin password) | `GET /api/sessions/current` | ❌ (`401`) | ✅ | ✅ | ✅ |
| Cerrar sesión | `POST` o `DELETE /api/sessions/logout` | ✅ | ✅ | ✅ | ✅ |
| Listar eventos (con filtros y paginación) | `GET /api/events` | ✅ | ✅ | ✅ | ✅ |
| Consultar evento por ID | `GET /api/events/:id` | ✅ | ✅ | ✅ | ✅ |
| Crear evento | `POST /api/events` | ❌ (`401`) | ❌ (`403`) | ✅ | ✅ |
| Modificar evento propio | `PUT /api/events/:id` | ❌ (`401`) | ❌ (`403`) | ✅ *(solo propio)* | ✅ |
| Modificar evento ajeno | `PUT /api/events/:id` | ❌ (`401`) | ❌ (`403`) | ❌ (`403`) | ✅ |
| Cambiar estado / cancelar evento | `PATCH /api/events/:id/status` | ❌ (`401`) | ❌ (`403`) | ✅ *(solo propio)* | ✅ *(cualquiera)* |
| Inscribirse a un evento | `POST /api/events/:eid/tickets` | ❌ (`401`) | ✅ | ✅ *(no al propio -> `403`)* | ✅ *(no al propio -> `403`)* |
| Ver mis tickets | `GET /api/tickets/my-tickets` | ❌ (`401`) | ✅ *(propios)* | ✅ *(propios)* | ✅ *(propios)* |
| Ver inscriptos de un evento | `GET /api/events/:eid/tickets` | ❌ (`401`) | ❌ (`403`) | ✅ *(solo evento propio)* | ✅ *(cualquiera)* |
| Cancelar un ticket | `PATCH /api/tickets/:tid/cancel` | ❌ (`401`) | ✅ *(solo propio)* | ✅ *(solo propio)* | ✅ *(cualquiera)* |
| Ver / buscar / actualizar usuarios | `GET` / `PUT /api/users` | ❌ (`401`) | ❌ (`403`) | ❌ (`403`) | ✅ |

### 🧪 Cómo crear usuarios de prueba (`user`, `organizer`, `admin`)
Por seguridad, `POST /api/sessions/register` **siempre asigna el rol `user`** e ignora cualquier campo `role` enviado en el body. Para probar los tres roles:
1. Registrar tres usuarios en `POST /api/sessions/register`:
   - `user@test.com`
   - `organizer@test.com`
   - `admin@test.com`
2. En MongoDB Compass (o `mongosh`), promover inicialmente a `admin@test.com`:
   ```javascript
   db.users.updateOne({ email: "admin@test.com" }, { $set: { role: "admin" } })
   ```
3. Iniciar sesión con `admin@test.com` y usar el endpoint administrativo `PUT /api/users/organizer@test.com` con body `{ "role": "organizer" }` para asignarle el rol de organizador.

---

## 🛣️ Listado Completo de Endpoints y Ejemplos de Uso

### 1. Autenticación y Sesiones (`/api/sessions`)
- **`POST /api/sessions/register`**: Registra un usuario nuevo.
  - **Body:**
    ```json
    {
      "first_name": "Juan",
      "last_name": "Pérez",
      "email": "user@test.com",
      "password": "12345678"
    }
    ```
  - **Respuesta (`201 Created`):**
    ```json
    {
      "status": "success",
      "message": "Usuario registrado exitosamente",
      "payload": {
        "id": "671a...",
        "first_name": "Juan",
        "last_name": "Pérez",
        "email": "user@test.com",
        "role": "user"
      }
    }
    ```
- **`POST /api/sessions/login`**: Valida credenciales y guarda el JWT en una cookie `httpOnly` firmada.
- **`GET /api/sessions/current`**: Devuelve el `UserDTO` del usuario autenticado (`401` si no hay sesión).
- **`POST /api/sessions/logout`** (también soporta `DELETE`): Limpia la cookie de sesión.

### 2. Eventos (`/api/events`)
- **`GET /api/events`**: Listado público con filtros (`status`, `category`, `location`, `dateFrom`, `dateTo`), paginación (`page`, `limit`) y ordenamiento (`sort`).
  - **Ejemplo:** `GET /api/events?status=published&category=workshop&page=1&limit=5&sort=date`
  - **Respuesta (`200 OK`):**
    ```json
    {
      "status": "success",
      "data": [
        {
          "id": "671a00000000000000000001",
          "title": "Congreso Tech 2027",
          "description": "Taller intensivo de Node.js",
          "category": "workshop",
          "date": "2027-06-15T18:00:00.000Z",
          "location": "Buenos Aires",
          "capacity": 50,
          "price": 1500,
          "status": "published",
          "organizer": "671a..."
        }
      ],
      "page": 1,
      "limit": 5,
      "total": 1,
      "totalPages": 1
    }
    ```
- **`GET /api/events/:id`**: Obtiene el detalle de un evento (`404` si no existe).
- **`POST /api/events`** *(`organizer`, `admin`)*: Crea un evento asignando `organizer: req.user._id`. Valida fecha futura, `capacity > 0` y `price >= 0`.
- **`PUT /api/events/:id`** *(Dueño o `admin`)*: Modifica un evento (rechaza con `409` si está `cancelled` y con `403` si otro `organizer` intenta editarlo).
- **`PATCH /api/events/:id/status`** *(Dueño o `admin`)*: Cambia el estado (`draft`, `published`, `cancelled`, `finished`). Cancelar es una baja lógica (`status: "cancelled"`).

### 3. Tickets e Inscripciones (`/api/events/:eid/tickets` y `/api/tickets`)
- **`POST /api/events/:eid/tickets`** *(Autenticado)*:
  - **Body:** `{ "quantity": 2 }`
  - **Respuesta (`201 Created`):**
    ```json
    {
      "status": "success",
      "message": "Inscripción confirmada con éxito",
      "payload": {
        "id": "671a00000000000000000002",
        "reservationCode": "RES-8F3A1C9B",
        "status": "confirmed",
        "quantity": 2,
        "user": "671a...",
        "event": "671a00000000000000000001",
        "createdAt": "2026-10-29T13:00:00.000Z",
        "cancelledAt": null
      },
      "availableSeatsAfterBooking": 48,
      "emailSent": true
    }
    ```
- **`GET /api/tickets/my-tickets`** *(Autenticado)*: Lista los tickets propios con `.populate()` de `title`, `date` y `location` del evento.
- **`GET /api/events/:eid/tickets`** *(Dueño del evento o `admin`)*: Lista los tickets del evento y el resumen de cupos (`capacity`, `occupiedSeats`, `availableSeats`).
- **`PATCH /api/tickets/:tid/cancel`** *(Dueño del ticket o `admin`)*: Cambia `status` a `cancelled`, registra `cancelledAt` y libera automáticamente el cupo.

---

## 🔄 Flujo Completo de Autenticación e Inscripción

1. **Autenticación**: El usuario se registra en `POST /api/sessions/register`, inicia sesión en `POST /api/sessions/login` (recibe cookie firmada `httpOnly`) y verifica su perfil en `GET /api/sessions/current`.
2. **Creación y Publicación del Evento**: Un usuario con rol `organizer` crea un evento en `POST /api/events` con estado `published` (o lo publica mediante `PATCH /api/events/:id/status`).
3. **Inscripción y Control de Cupos**: El usuario autenticado envía `POST /api/events/:eid/tickets`. El `TicketService` verifica que el evento exista, esté `published`, que el usuario no tenga otra inscripción activa duplicada (`409 Conflict`) y que `capacity - countActiveTickets >= quantity`.
4. **Confirmación por Email**: Al confirmarse el ticket, `Nodemailer` envía automáticamente un correo con el título del evento, fecha, ubicación, cantidad de entradas y `reservationCode`.
5. **Cancelación y Liberación de Cupo**: Si el usuario ejecuta `PATCH /api/tickets/:tid/cancel`, el ticket pasa a `status: "cancelled"` con fecha `cancelledAt`. Como los tickets `cancelled` no se contabilizan en `countActiveTickets`, el cupo vuelve a estar disponible de forma inmediata.

> 📬 **Colección de Postman incluida:** En la raíz del repositorio se encuentra el archivo [`postman_collection.json`](./postman_collection.json) listo para importar y probar todo el flujo.

---
**Autor:** José Agustín Cordero
