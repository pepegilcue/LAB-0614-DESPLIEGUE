# Despliegue seguro en capas (0614)

## 1. Flujo de red

    Cliente -> HTTPS (443) -> Proxy (Nginx) -> Internal Net (backend_net) -> Backend (Node:3000)

- El puerto 80 solo redirige (301) a HTTPS.
- Nginx termina el TLS y reenvía en HTTP a `app:3000` con las cabeceras `Host`, `X-Real-IP`, `X-Forwarded-For` y `X-Forwarded-Proto`.
- `backend_net` es `internal: true` y `app` no publica puertos.
- El proxy espera a que `app` esté `healthy` antes de arrancar.

Estructura: `app/` (backend), `nginx/` (certificados y configuración) y `logs/nginx/` (registros).

## 2. Despliegue paso a paso (Git Bash o Linux)

Desde la raíz del proyecto, generar certificado y clave (la `.key` no se sube a Git):

```bash
MSYS_NO_PATHCONV=1 openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout nginx/certs/app.daw.local.key \
  -out nginx/certs/app.daw.local.crt \
  -subj "/CN=app.daw.local/O=DAW/OU=DAW0614" \
  -addext "subjectAltName=DNS:app.daw.local,DNS:localhost,IP:127.0.0.1"
docker compose up -d --build
```

## 3. Pruebas de verificación

| Nº | Prueba | Comando | Interpretación |
|----|--------|---------|----------------|
| 1 | Estado y salud | `docker compose up -d --build` y `docker compose ps` | `app` está healthy y solo el proxy publica 80 y 443 |
| 2 | Redirección | `curl -I --resolve app.daw.local:80:127.0.0.1 http://app.daw.local/api/health` | 301 con `Location` en HTTPS: no se sirve contenido en claro |
| 3 | TLS y cabeceras | `curl -kIv --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/health` | HSTS obliga a usar HTTPS, nosniff evita adivinar el tipo MIME, DENY impide iframes; `-k` acepta el autofirmado |
| 4 | Proxy -> App | `curl -ks --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/info` | `trust proxy` hace que Express lea protocolo e IP de las cabeceras |
| 5 | Aislamiento | `curl -I http://127.0.0.1:3000/api/health` y `docker exec daw0614_app whoami` | El 3000 no está publicado y el proceso no es root |
| 6 | Logs | `tail -n 5 logs/nginx/app_access.json.log` | Un objeto JSON por petición, con latencia y backend |

### Prueba 1

```text
PEGAR SALIDA

```

### Prueba 2

```text
PEGAR SALIDA
```

### Prueba 3

```text
PEGAR SALIDA
```

Comprobación del sujeto y la SAN del certificado:

```text
PEGAR SALIDA
```

### Prueba 4

```text
PEGAR SALIDA
```

### Prueba 5

```text
PEGAR SALIDA

```

### Prueba 6

```text
PEGAR SALIDA
```

## 4. Logs

- `access_log` (`app_access.json.log`): todas las peticiones en JSON. `request_time` es el tiempo total y `upstream_response_time` lo que tarda Node; `upstream_addr` y `upstream_status` indican qué backend respondió y cómo.
- `error_log` (`error.log`, nivel `warn`): problemas del propio Nginx, como un backend caído.
- Al ser JSON, Loki o ELK pueden leer los campos sin expresiones regulares.

## 5. Recomendaciones para producción real

- Sustituir el certificado autofirmado por uno de Let's Encrypt, renovado con certbot.
- Gestionar claves y secretos con Docker Secrets o HashiCorp Vault, nunca en el repositorio.
- Enviar el log JSON a Grafana Loki o ELK para crear búsquedas, paneles y alertas.
