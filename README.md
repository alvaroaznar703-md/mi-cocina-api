# 🍳 Mi Cocina – Backend

## 📌 Descripción

Mi Cocina es una aplicación web de recetas que permite explorar diferentes preparaciones, consultar sus detalles y gestionar recetas favoritas.

Este repositorio contiene el desarrollo del backend, encargado de gestionar la lógica del servidor, las consultas a la base de datos y los endpoints de la API REST.

## 🛠️ Tecnologías utilizadas

- Node.js
- Express.js
- MySQL
- mysql2
- JavaScript (ES Modules)
- dotenv

## 📂 Estructura del proyecto

```text
mi-cocina-api/
│
├── controllers/
│   ├── recetaController.js
│   └── ...
│
├── db/
│   ├── conexion.js
│   └── models/
│
├── routes/
│   └── recetaRoutes.js
│
├── services/
│
├── index.js
├── app.js
├── package.json
├── package-lock.json
└── .env
```

## ✨ Funcionalidades

- Obtener el listado de recetas.
- Consultar el detalle de una receta por su ID.
- Crear nuevas recetas.
- Eliminar recetas.
- Consultar los ingredientes asociados a cada receta.
- Conexión con base de datos MySQL.

## ⚙️ Instalación

Clonar el repositorio:

```bash
git clone https://github.com/alvaroaznar703-md/mi-cocina-api.git
```

Ingresar a la carpeta:

```bash
cd mi-cocina-api
```

Instalar las dependencias:

```bash
npm install
```

## 🔐 Variables de entorno

Crear un archivo `.env` en la raíz del proyecto con las siguientes variables:

```env
PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=tu_password
DB_NAME=cocina
DB_CONNECTION_LIMIT=10
```

**Importante:** No subir el archivo `.env` a GitHub. Las credenciales deben mantenerse privadas.

## 🚀 Ejecución del proyecto

Iniciar el servidor en modo desarrollo:

```bash
npm run dev
```

El servidor estará disponible en:

```text
http://localhost:3000
```

## 🗄️ Base de datos

El proyecto utiliza MySQL para almacenar las recetas y sus ingredientes.

Se utiliza mysql2 para establecer la conexión y ejecutar consultas SQL.

## 👨‍💻 Autor

**Alvaro Aznar**

Proyecto desarrollado con fines educativos y de práctica de desarrollo backend.
