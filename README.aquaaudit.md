# AquaAudit GeoNode — Despliegue

GeoNode 4.x sobre Docker Compose para el sistema MVC de AquaAudit (AVICON).  
Basado en [geonode-project](https://github.com/GeoNode/geonode-project).

## Requisitos

- Ubuntu 22.04 / 24.04
- Docker >= 24.x
- Docker Compose >= 2.x
- 8 GB RAM mínimo (16 GB recomendado)
- Acceso a red Tailscale (para datastores remotos)

## Instalación

```bash
# 1. Clonar el repositorio
git clone <URL_REPO> geonode
cd geonode

# 2. Configurar variables de entorno
cp .env.example .env
# Editar .env: reemplazar todos los CHANGE_ME_* con valores reales
nano .env

# 3. Construir imágenes (tarda ~10-15 min la primera vez)
docker compose build

# 4. Arrancar
docker compose up -d

# 5. Verificar que todos los contenedores están healthy
docker compose ps
```

GeoNode disponible en: `http://<SERVER_IP>:506`  
GeoServer disponible en: `http://<SERVER_IP>:8080/geoserver`

## Variables de entorno clave

| Variable | Descripción |
|----------|-------------|
| `SITEURL` | URL pública completa con puerto (ej: `http://10.0.0.1:506/`) |
| `HTTP_HOST` / `NGINX_BASE_URL` | IP o dominio del servidor |
| `POSTGRES_PASSWORD` | Contraseña PostgreSQL (misma en todas las `*_PASSWORD`) |
| `GEOSERVER_ADMIN_PASSWORD` | Contraseña admin de GeoServer |
| `ADMIN_PASSWORD` | Contraseña admin de GeoNode |
| `SECRET_KEY` | Clave secreta Django (generar única por instalación) |
| `CSRF_TRUSTED_ORIGINS` | URL base para CSRF (ej: `http://10.0.0.1:506`) |
| `GEOSERVER_JAVA_OPTS` | Actualizar IP en `-DPRINT_BASE_URL` |

Generar `SECRET_KEY`:
```bash
python3 -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

## Archivos customizados de AquaAudit

| Archivo | Propósito |
|---------|-----------|
| `geoserver-entrypoint.sh` | Fix charset UTF-8 en WMS (bug GeoServer 2.28) — se ejecuta en cada arranque |
| `geoserver-tasks.py` | Fix charset en inicialización fresh (docker compose down -v) |
| `src/geonode_project/settings.py` | CSRF deshabilitado para HTTP, ALLOWED_HOSTS, CSRF_TRUSTED_ORIGINS |
| `src/geonode_project/static/img/avicon_logo.png` | Logo AVICON para la interfaz GeoNode |

Estos archivos se montan sobre las imágenes Docker vía bind volumes en `docker-compose.yml` — no es necesario rebuild al modificarlos.

## Operaciones comunes

```bash
# Ver estado
docker compose ps

# Logs de un servicio
docker compose logs -f django
docker compose logs -f geoserver

# Reiniciar GeoServer (sin perder datos)
docker restart geoserver4geonode_project

# Importar capas de GeoServer a GeoNode
docker exec django4geonode_project python manage.py updatelayers --workspace <WORKSPACE>

# Restaurar settings.py si Django se recrea sin rebuild
docker cp src/geonode_project/settings.py django4geonode_project:/usr/src/project/geonode_project/settings.py
docker exec django4geonode_project pkill -HUP uwsgi

# Rebuild imagen Django (para baking permanente de settings.py)
docker compose build django
docker compose up -d django
```

## Backup y restauración

```bash
# Backup completo (DB + archivos + GeoServer config)
docker exec django4geonode_project python manage.py backup \
  --backup-dir=/backup_restore --force-reloading-fixtures

# Restaurar
docker exec django4geonode_project python manage.py restore \
  --backup-file=/backup_restore/<archivo>.zip
```

## Notas técnicas

### Bug GeoServer 2.28: "Null charset name" en WMS
`WMS.getCharSet()` llama a `SettingsInfo.getCharset()` (no a `WMSInfo`). El campo no se inicializa en `global.xml` por defecto. Los scripts `geoserver-entrypoint.sh` y `geoserver-tasks.py` corrigen esto vía REST API en cada arranque.

### GeoFence: capas bloqueadas
GeoFence sin reglas = deny-all. Se creó una regla catch-all ALLOW (priority MAX). Al hacer `docker compose down -v` esta regla se pierde y hay que recrearla:
```bash
curl -u admin:<PASSWORD> -X POST -H 'Content-Type: application/json' \
  -d '{"Rule":{"priority":2147483647,"access":"ALLOW"}}' \
  'http://localhost:8080/geoserver/rest/geofence/rules'
```

### Sin SSL (HTTP)
`CSRF_COOKIE_SECURE=False` y `SESSION_COOKIE_SECURE=False` en `settings.py` son necesarios para funcionar sobre HTTP puro.
