# Arquitectura

Aplicación cliente-servidor para gestionar estacionamientos: un backend Flask que expone una API REST bajo `/api/*` y
un frontend de páginas HTML estáticas que la consumen con `fetch`.

## Estructura
```
backend/
  app/
    main.py       Aplicación Flask: todas las rutas (unas 67), JWT, CORS, SocketIO y mail (3800 líneas)
    models.py     Modelos de SQLAlchemy
    config.py     Configuración de desarrollo (URI de PostgreSQL)
    __init__.py   Otra inicialización de Flask + db.create_all()
  requirements.txt
  .env.sample     Variables de mail y de base de datos
frontend/
  templates/      Páginas HTML (index, principal, register, cocheras, chat, admin, reportes...)
  static/js/      Un script por página
  static/css/     styles.css
  static/images/  Imágenes y carrusel de la portada
  package.json    lite-server, scripts frontend / backend / dev
```

## Backend
- `main.py` crea la app con `create_app(config['development'])`: registra `JWTManager`, CORS para `/api/*` y lee de
  `backend/.env` los datos de mail (`MAIL_SERVER`, `MAIL_PORT`, `MAIL_USE_TLS`, `MAIL_USERNAME`, `MAIL_PASSWORD`) y
  `JWT_SECRET_KEY`. Corre con `debug=True` en `0.0.0.0:5000`.
- Autenticación con JWT (`/api/login`); la recuperación de contraseña genera un token con vencimiento de 30 minutos y
  lo manda por mail.
- Tiempo real con Flask-SocketIO (modo `threading`) para el chat.
- Importa `from models import ...`, por eso se corre desde `backend/app`.

## Modelo de datos (`models.py`)
`User`, `car_brands`, `car_models`, `Vehicle`, `Owns` (propiedad de vehículos), `EstablishmentAdmin`, `Establishment`,
`Sectors`, `SectorEstablishment`, `ParkingSpot`, `Mensaje`, `Message`, `ReadMessage`, `ReadComplaints`,
`UsuarioReaccion`, `Reports` y `Complaints`. Las tablas se crean al iniciar con `db.create_all()`.

## Grupos de endpoints
| Grupo | Rutas (prefijo `/api`) |
|---|---|
| Cuenta | `login`, `register`, `register/admin`, `check-email`, `send-recovery-email`, `validate-recovery-token`, `reset-password`, `mis_datos`, `guardar_datos`, `usuario/...` |
| Establecimientos y sectores | `crear_establecimiento`, `establecimientos`, `establecimiento/<nombre>`, `crear_sector`, `sectores`, `sector/<nombre>`, `actualizar_*`, `borrar_*` |
| Vehículos | `brands`, `models/<id>`, `register_vehicle`, `user-vehicles/<id>`, `vehicles/<id>`, `set-primary-vehicle`, `user-primary-vehicle` |
| Cocheras | `cocheras/<sector>`, `registrar_cochera`, `marcar_llegada`, `marcar_salida`, `marcar_llegada_patente`, `marcar_salida_admin` |
| Chat y avisos | `chat`, `chat/reaction`, `unread-messages`, `mark-messages-read`, `mark-complaints-read` |
| Denuncias | `report`, `denuncia`, `complaint`, `send-complaint-email` |

## Frontend
Cada página en `templates/` tiene su script en `static/js/` con el mismo nombre aproximado. Los scripts llaman al
backend con `fetch('http://localhost:5000/api/...')`. `bs-config.json` hace que `lite-server` sirva la carpeta actual y
`templates/`.

## Puntos a tener en cuenta
- La URI de la base de datos está escrita en `config.py` y en `__init__.py`, no sale de `.env`.
- `backend/instance/database.db` y `backend/database/.idea/workspace.xml` están versionados.
- En la raíz hay un archivo llamado `et --hard b98f863`, que parece un comando de git pegado por error.

## Ver también
- [README](../README.md)
