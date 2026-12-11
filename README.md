# Despliegue seguro en capas (0614)

## 1. Flujo de red

    Cliente -> HTTPS (443) -> Proxy (Nginx) -> Internal Net (backend_net) -> Backend (Node:3000)

El puerto 80 solo redirige (301) a HTTPS. El backend no publica puertos.

## 2. Despliegue paso a paso (Git Bash o Linux)

Generar el certificado (la clave .key no se sube a Git):

```bash
MSYS_NO_PATHCONV=1 openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout app.daw.local.key \
  -out app.daw.local.crt \
  -subj "/CN=app.daw.local/O=DAW/OU=DAW0614" \
  -addext "subjectAltName=DNS:app.daw.local,DNS:localhost,IP:127.0.0.1"
```

Levantar el entorno:

```bash
touch app_access.json.log
docker compose up -d --build
docker compose ps
```

## 3. Pruebas de verificación

| Nº | Prueba | Qué demuestra |
|----|--------|---------------|
| 1 | Estado y salud | app está healthy y solo el proxy publica 80 y 443 |
| 2 | Redirección | HTTP responde 301 hacia HTTPS |
| 3 | TLS y cabeceras | TLS 1.2/1.3, HTTP/2, HSTS, nosniff, DENY y sin versión de Nginx |
| 4 | Proxy -> App | Express recibe el protocolo y la IP que le pasa Nginx |
| 5 | Aislamiento | El puerto 3000 no es accesible y la app no corre como root |
| 6 | Logs | Los accesos se guardan en JSON |

### Prueba 1
`docker compose up -d --build` y `docker compose ps`

```
PEGAR SALIDA
```

### Prueba 2
`curl -I --resolve app.daw.local:80:127.0.0.1 http://app.daw.local/api/health`

```
PEGAR SALIDA
```

### Prueba 3
`curl -kIv --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/health`

```
PEGAR SALIDA
```

### Prueba 4
`curl -ks --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/info`

```
PEGAR SALIDA
```

### Prueba 5
`curl -I http://127.0.0.1:3000/api/health` y `docker exec daw0614_app whoami`

```
PEGAR SALIDA
```

### Prueba 6
`tail -n 5 app_access.json.log`

```
PEGAR SALIDA
```

## 4. Recomendaciones para producción real

- Sustituir el certificado autofirmado por uno de Let's Encrypt, renovado automáticamente con certbot.
- Gestionar claves y secretos con Docker Secrets o HashiCorp Vault, nunca en el repositorio.
- Enviar el log JSON a Grafana Loki o ELK para buscar, crear paneles y alertas.
