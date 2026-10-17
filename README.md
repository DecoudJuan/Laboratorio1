<!-- repo-check: sin-deploy -->
# Laboratorio1

Proyecto de Laboratorio 1 de la Universidad Austral: una aplicación web para gestionar estacionamientos. Permite a los
usuarios registrar sus vehículos, marcar llegada y salida de una cochera, chatear y denunciar o reportar otros
vehículos, y a los administradores de cada establecimiento manejar sectores y cocheras. Hecho por Larisa Beni y Juan
Decoud.

El proyecto estuvo desplegado en Railway durante 2025; hoy no se sabe si el deploy sigue activo, por eso no se publica
ningún link.

## Qué hace
- Registro e inicio de sesión de usuarios y de administradores de establecimiento, con recuperación de contraseña por
  mail.
- Alta, edición y baja de establecimientos, sectores y cocheras (con cantidad de lugares libres).
- Alta de vehículos (marca y modelo desde un catálogo), vehículo principal por usuario y datos de propietario.
- Marcar llegada y salida de una cochera, tanto por el usuario como por el administrador (por patente).
- Chat entre usuarios con mensajes no leídos y reacciones; contacto por patente.
- Denuncias, reportes y multas, con aviso por mail y caja de notificaciones.

## Stack
- **Backend:** Python con Flask 3.1, Flask-SQLAlchemy, Flask-JWT-Extended, Flask-CORS, Flask-SocketIO y envío de mail
  por `smtplib`. Base de datos PostgreSQL (`psycopg2`).
- **Frontend:** HTML, CSS y JavaScript sin framework (plantillas en `frontend/templates`, scripts en
  `frontend/static/js`), Bootstrap 5, jQuery y `lite-server` para servirlo en desarrollo.
- Las dependencias de Python están en `backend/requirements.txt` y las de Node en `frontend/package.json`.

## Cómo correrlo en local
Requisitos: Python 3, Node.js y PostgreSQL.

1. Clonar el repositorio e instalar el backend:
   ```bash
   pip install -r backend/requirements.txt
   ```
2. Crear una base PostgreSQL local. La conexión está escrita en `backend/app/config.py` y en `backend/app/__init__.py`
   (usuario `postgres`, `localhost:5432`, base `postgres`): ajustarla a tu instalación.
3. Copiar `backend/.env.sample` a `backend/.env` y completar las variables de mail (`MAIL_*`). Opcionalmente definir
   `JWT_SECRET_KEY`; si no está, se usa un valor por defecto de desarrollo.
4. Levantar el backend (crea las tablas al iniciar) desde la carpeta `backend/app`:
   ```bash
   python main.py
   ```
   Queda escuchando en `http://localhost:5000`.
5. En otra terminal, levantar el frontend:
   ```bash
   cd frontend
   npm install
   npm run frontend
   ```
   Se abre en `http://localhost:8080`. El script `npm run dev` levanta ambos a la vez.

Notas del README original del equipo: instalar `requirements.txt` y, para PostgreSQL, `npm install pg pg-pool dotenv`.

## Deploy
Hoy el repositorio no tiene un deploy activo. En 2025 la aplicación estuvo desplegada en Railway, pero no se sabe si
sigue en pie, así que no se enlaza ninguna URL. Es un trabajo práctico de la facultad: para usarlo se corre en local
como se explica arriba.

## Documentos
- [Arquitectura](docs/arquitectura.md): estructura del backend y del frontend, modelo de datos y endpoints.
- [CLAUDE.md](CLAUDE.md): guía para trabajar el repo con Claude Code.
- [backend/.env.sample](backend/.env.sample): variables de entorno esperadas.

## Licencia
Distribuido bajo licencia MIT, ver [LICENSE](LICENSE).
