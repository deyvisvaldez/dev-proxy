# dev-proxy

Proxy reverso compartido para todos los proyectos locales. Permite usar URLs
como `http://mi-proyecto.local` (sin puerto) sin que los proyectos choquen entre sí
por los puertos 80/8081/8082.

Usa **Traefik v3** y descubre automáticamente los contenedores que tengan las
labels de Traefik. Solo este stack publica el puerto 80; cada proyecto se une a
la red externa `proxy` y declara su propio hostname.

## Requisitos

-   Docker con Docker Compose v2.
-   Puerto 80 libre en el host.

## Levantar el proxy (una vez por máquina)

```bash
git clone <url-de-este-repo> ~/dev-proxy
cd ~/dev-proxy
docker compose up -d
```

Comprobar que está corriendo:

```bash
docker compose ps
docker compose logs -f traefik
```

## Detener / actualizar

```bash
docker compose down          # detener (no afecta a los proyectos)
docker compose pull          # actualizar Traefik
docker compose up -d
```

## Añadir un proyecto

En el `docker-compose.yml` del proyecto:

1.  Expón el puerto interno (sin publicarlo al host):

    ```yaml
    services:
      app:
        expose:
          - "80"
    ```

2.  Conéctalo a la red externa `proxy`:

    ```yaml
    services:
      app:
        networks:
          - mi_red_interna
          - proxy

    networks:
      proxy:
        external: true
        name: proxy
    ```

3.  Declara el hostname con labels:

    ```yaml
    services:
      app:
        labels:
          - traefik.enable=true
          - "traefik.http.routers.mi-proyecto.rule=Host(`mi-proyecto.local`)"
          - traefik.http.routers.mi-proyecto.entrypoints=web
          - "traefik.http.services.mi-proyecto.loadbalancer.server.port=80"
    ```

4.  Agrega el hostname a `/etc/hosts` (macOS/Linux) o a
    `C:\Windows\System32\drivers\etc\hosts` (Windows):

    ```
    127.0.0.1 mi-proyecto.local
    ```

5.  Levanta el proyecto:

    ```bash
    docker compose up -d
    ```

No hace falta reiniciar Traefik: detecta los contenedores automáticamente.

## Varias instancias del mismo proyecto

Usa un hostname y nombres de router distintos por instancia, por ejemplo:

-   `mi-proyecto.local` / router `mi-proyecto`
-   `mi-proyecto-b.local` / router `mi-proyecto-b`

No hay conflicto de puertos porque ambos proyectos solo exponen el 80 dentro de
la red Docker.

## Solución de problemas

-   **`Bind for 0.0.0.0:80 failed`**: otro proceso usa el puerto 80
    (`lsof -nP -iTCP:80 -sTCP:LISTEN`). Detén ese proceso o cambia el puerto del
    proxy.
-   **`network proxy declared as external, but could not be found`**: el proxy
    no está levantado; ejecuta `docker compose up -d` en este repo.
-   **404 de Traefik**: revisa que el contenedor tenga `traefik.enable=true`, que
    esté en la red `proxy` y que el `Host(...)` coincida exactamente.
-   **Linux**: el usuario que ejecuta Traefik necesita acceso a
    `/var/run/docker.sock`.

## HTTPS local (opcional, futuro)

Traefik puede emitir certificados locales, pero requiere un certificado de
desarrollo confiable (por ejemplo `mkcert`) y configuración adicional. No es
necesario para el flujo HTTP actual.
