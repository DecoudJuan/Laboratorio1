# CLAUDE.md

Laboratorio 1 (Universidad Austral): aplicación web de gestión de estacionamientos. Backend Flask + PostgreSQL,
frontend de HTML/JS sin framework. Autores: Larisa Beni y Juan Decoud.

## Stack
- Python 3 con Flask 3.1, Flask-SQLAlchemy, Flask-JWT-Extended, Flask-CORS, Flask-SocketIO, psycopg2.
- HTML, CSS y JavaScript plano, Bootstrap 5, jQuery, lite-server.
- PostgreSQL.

## Comandos
- Instalar backend: `pip install -r backend/requirements.txt`
- Backend (desde `backend/app`): `python main.py` (puerto 5000, crea las tablas al iniciar)
- Frontend (desde `frontend`): `npm install` y `npm run frontend` (puerto 8080)
- Ambos: `npm run dev` desde `frontend`
- Tests: no hay (`npm test` es un placeholder).

## Estructura
- `backend/app/main.py`: todas las rutas `/api/*`; `models.py`: modelos; `config.py`: configuración.
- `frontend/templates/*.html` con su script en `frontend/static/js/`.
- `docs/arquitectura.md`: detalle de rutas y modelo de datos.

## Convenciones del código
- Respuestas JSON con `jsonify`; rutas de API en español e inglés mezclados (`/api/crear_sector`, `/api/user-vehicles`).
- Los scripts del frontend llaman a `http://localhost:5000/api/...` directamente.
- `backend/.env` no se versiona (ver `backend/.env.sample`); no commitear credenciales.
- `main.py` importa `from models import ...`: correrlo desde `backend/app`.

## Reglas del repo
- Commits y PRs sin atribución a Claude: nada de `Co-Authored-By: Claude` ni "Generated with Claude Code".
- Sin emojis de color en documentos ni mensajes.
- No borrar el archivo `et --hard b98f863` de la raíz sin que Juan lo decida.
