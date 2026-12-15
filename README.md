#  ShipNow API — Backend Logístico Profesional

API RESTful desarrollada con **Node.js**, **Express** y **MongoDB** para la gestión integral de logística y envíos (usuarios, productos, pedidos, entregas, generación de datos de prueba, carga de archivos y monitoreo).

---

##  Tecnologías Utilizadas
* **Runtime & Framework:** Node.js (v20+), Express.js
* **Base de Datos & ODM:** MongoDB, Mongoose
* **Documentación:** Swagger / OpenAPI 3.0 (`swagger-ui-express`)
* **Testing Funcional:** Mocha, Chai, Supertest
* **Carga de Archivos:** Multer (`multipart/form-data`)
* **Logging & Monitoreo:** Winston + `winston-daily-rotate-file`
* **Datos de Prueba:** `@faker-js/faker`
* **Contenerización:** Docker (Multi-stage) & Docker Compose

---

##  Arquitectura del Proyecto

El proyecto implementa una **arquitectura en 3 capas** desacoplada y escalable:
* **`src/routes/`**: Definición de rutas HTTP y middlewares (`upload`, validación en producción). Sin lógica de negocio ni acceso directo a BD.
* **`src/controllers/`**: Recepción de peticiones HTTP, extracción de parámetros/archivos y delegaciones al servicio.
* **`src/services/`**: Lógica de negocio, reglas de validación, cálculo de envíos y manejo de metadatos.
* **`src/repositories/` & `src/models/`**: Acceso encapsulado a MongoDB, consultas paginadas (`.lean()`) y esquemas Mongoose.
* **`src/errors/`**: Diccionario centralizado de errores (`ERROR_DICTIONARY`) y clase `CustomError` capturados por `errorHandler.js`.
* **`src/config/`**: Configuración validada de variables de entorno (`env.config.js`), Winston (`logger.config.js`), Multer (`multer.config.js`) y OpenAPI (`swagger.config.js`).

---

##  Variables de Entorno

Crea un archivo `.env` en la raíz del proyecto basado en `.env.example` (nunca subas `.env` ni `.env.test` al repositorio):

| Variable | Descripción | Ejemplo |
| :--- | :--- | :--- |
| `NODE_ENV` | Entorno de ejecución (`development`, `test`, `production`) | `development` |
| `PORT` | Puerto donde escucha el servidor HTTP | `8080` |
| `MONGODB_URI` | URI de conexión a MongoDB | `mongodb://localhost:27017/shipnow` |
| `JWT_SECRET` | Clave secreta interna de la aplicación | `mi_clave_secreta` |
| `SHIPPING_API_KEY` | API Key para el servicio externo de cotización | `shipnow_api_key` |
| `LOG_LEVEL` | Nivel mínimo de registro en Winston (`debug`, `info`, `error`) | `debug` |
| `SHIPPING_SERVICE_URL` | URL base del proveedor logístico externo | `https://shipping-external.local` |

> **Nota:** Si falta alguna variable crítica al iniciar, la aplicación detiene el arranque con un mensaje descriptivo en consola.

---

##  Instalación y Ejecución Local

1. **Clonar el repositorio e instalar dependencias:**
   ```bash
   git clone https://github.com
   cd Backend3
   npm install
   ```
2. **Configurar variables de entorno:**
   Copia `.env.example` a `.env` y completa tus credenciales.
3. **Levantar el servidor en desarrollo:**
   ```bash
   npm run dev
   ```
   El servidor quedará disponible en `http://localhost:8080`.

---

##  Ejecución con Docker y Docker Compose

El proyecto cuenta con un **`Dockerfile` multi-stage** optimizado (usuario no-root `node`, solo dependencias de producción) y un **`docker-compose.yml`** que levanta la API junto con una instancia de **MongoDB 7** con `healthcheck` integrado.

1. **Levantar todos los servicios (API + MongoDB):**
   ```bash
   docker-compose up --build -d
   ```
2. **Construir y ejecutar únicamente la imagen de la API (alternativa):**
   ```bash
   docker build -t shipnow-api:1.0.0 .
   docker run -d -p 8080:8080 --env-file .env --name shipnow-container shipnow-api:1.0.0
   ```
3. **Detener los contenedores:**
   ```bash
   docker-compose down
   ```

---

##  Testing Funcional Automatizado

La suite de pruebas funcionales (**Mocha**, **Chai** y **Supertest**) valida flujos exitosos y manejo de errores sobre una base de datos independiente (`shipnow_test` configurada en `.env.test`), limpiando automáticamente los registros y archivos temporales al finalizar.

1. **Crear `.env.test`** en la raíz con `NODE_ENV=test` y `MONGODB_URI` apuntando a una base de datos de pruebas.
2. **Ejecutar la suite completa:**
   ```bash
   npm test
   ```

---

##  Documentación Interactiva (Swagger)

Con el servidor corriendo (localmente o en Docker), accede a la interfaz interactiva de **Swagger UI**:
* **URL:** `http://localhost:8080/api/docs`

Allí encontrarás documentados todos los endpoints, esquemas reutilizables (`User`, `Product`, `Order`, `Delivery`, `SuccessResponse`, `ErrorResponse`), cargas `multipart/form-data` y códigos de error HTTP.

---

##  Endpoints Principales y Criterios de Producción

* **Usuarios (`/api/users`):** CRUD paginado (`?page=1&limit=10`) y carga de documentos (`POST /api/users/:id/documents`).
* **Pedidos (`/api/orders`):** Creación, listado paginado y actualización de estado (`PATCH /api/orders/:id/status`).
* **Entregas (`/api/deliveries`):** Creación, seguimiento/tracking (`GET /api/deliveries/:id`), cambio de estado y carga de comprobante (`POST /api/deliveries/:id/receipt`).
* **Health Check (`GET /api/health`):** Devuelve estado, entorno, `uptime` y `timestamp` sin exponer datos sensibles.
* **Endpoints Internos (`/api/mocks` y `/api/logger-test`):** Habilitados en `development`/`test` y restringidos con HTTP `403` en `production`.

### Aclaraciones sobre Logs y Uploads
* **Logs (`logs/`):** Winston guarda errores en `logs/error-YYYY-MM-DD.log` y actividad general en `logs/combined-YYYY-MM-DD.log` con rotación diaria. La salida por consola se muestra únicamente en `development`. Esta carpeta está excluida en `.gitignore` y `.dockerignore`.
* **Uploads (`uploads/`):** Multer valida formato (`JPG`, `PNG`, `WEBP`, `PDF`) y tamaño máximo (`5MB`), almacenando los archivos localmente en subcarpetas por categoría y guardando únicamente sus **metadatos** en MongoDB. Esta carpeta no se versiona en Git.
