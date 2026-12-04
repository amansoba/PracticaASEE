# Despliegue en AWS (EC2)

## Sección para la memoria de la Práctica 3

Esta sección documenta el despliegue definitivo de Subsonic Festival en la nube
usando una instancia Amazon EC2. Forma parte de la mejora opcional del enunciado
de la práctica y aporta hasta 2 puntos adicionales. Andrea debe integrarla
después de la sección "Pruebas de funcionamiento" y antes de "Conclusiones".

---

## Despliegue en Amazon EC2

### Elección del entorno

La arquitectura definida en el `docker-compose.yml` es portable: cualquier
host con Docker Compose puede ejecutarla sin modificarla. Se seleccionó
Amazon EC2 por ser el entorno que el grupo conoce del grado y por la
sencillez de aprovisionar una máquina virtual con un sistema operativo Linux
estándar y un Security Group configurable.

La aplicación quedó expuesta públicamente en la dirección **`56.228.39.22`**.

### Especificación de la instancia

| Parámetro | Valor |
|---|---|
| Servicio | Amazon EC2 |
| Tipo de instancia | `t2.micro` (1 vCPU, 1 GB RAM) o `t2.small` (recomendado) |
| Sistema operativo | Ubuntu Server 24.04 LTS (free tier) |
| Zona de disponibilidad | Elegida por defecto por AWS |
| Almacenamiento | 8 GB gp3 (mínimo del free tier) |
| Dirección IP pública | Elastic IP fija (`56.228.39.22`) |

La elección de una instancia pequeña (`t2.micro`) permite aprovechar el free
tier de AWS, pero impone dos restricciones que se resolvieron durante el
despliegue: la memoria limitada y la CPU escasa. Se documentan más abajo.

### Configuración del Security Group

El grupo de seguridad define el tráfico entrante permitido hacia la instancia.
Se configuraron exactamente dos reglas de entrada:

| Tipo | Puerto | Protocolo | Origen |
|---|---|---|---|
| SSH | 22 | TCP | `0.0.0.0/0` (o IP del administrador) |
| HTTP | 80 | TCP | `0.0.0.0/0` |

**Deliberadamente no se abrieron** los puertos locales de PostgreSQL (5432)
ni los de las cinco APIs (8001–8005), porque el Compose los publica solo en
`127.0.0.1`. Toda la comunicación hacia las APIs pasa por el proxy Nginx del
frontend, que expone rutas `/api/...` sobre el puerto 80. Así se mantiene la
superficie expuesta mínima y se evita el acceso directo a servicios internos.

Para visualizar las interfaces Swagger durante la entrega, se puede abrir un
túnel SSH desde la máquina del administrador sin modificar el Security Group:

```bash
ssh -N -L 8001:localhost:8001 -L 8002:localhost:8002 \
    -L 8003:localhost:8003 -L 8004:localhost:8004 \
    -L 8005:localhost:8005 ubuntu@56.228.39.22
```

En el navegador local del administrador se accede entonces a
`http://localhost:8001/docs` para Auth, `http://localhost:8002/docs` para
Eventos, `http://localhost:8003/docs` para Catálogo,
`http://localhost:8004/docs` para Comercio y `http://localhost:8005/docs`
para Proveedores.

### Preparación del sistema operativo

En la instancia recién creada se instalaron Docker Engine y el plugin
docker-compose-plugin desde el repositorio oficial de Docker (la versión en
los repositorios de Ubuntu queda desfasada). Los comandos ejecutados como
`root` fueron:

```bash
apt-get update
apt-get install -y ca-certificates curl gnupg
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
    gpg --dearmor -o /etc/apt/keyrings/docker.gpg
chmod a+r /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) \
    signed-by=/etc/apt/keyrings/docker.gpg] \
    https://download.docker.com/linux/ubuntu \
    $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
    tee /etc/apt/sources.list.d/docker.list > /dev/null

apt-get update
apt-get install -y docker-ce docker-ce-cli containerd.io \
    docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker
usermod -aG docker ubuntu
```

Una vez añadido el usuario `ubuntu` al grupo `docker`, se puede usar
`docker compose` sin `sudo`. Las salidas de `docker --version` y
`docker compose version` confirman la instalación.

[Captura EC2-Docker-version]
*Figura: salida de `docker compose version` tras la instalación.*

### Resolución de la memoria con swap

Las once imágenes del Compose se construyen en paralelo. En una instancia
con 1 GB de RAM, cinco `pip install` concurrentes de servicios Python pesan
suficiente como para agotar la memoria y provocar que el kernel mate
procesos durante el build.

Para mitigarlo se habilitó un archivo de swap de 2 GB, persistente a través
de reinicios:

```bash
fallocate -l 2G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile none swap sw 0 0' | tee -a /etc/fstab
free -h
```

Complementariamente se limitó el número de builds simultáneos con la variable
`COMPOSE_PARALLEL_LIMIT`, que controla el parallelismo interno del plugin de
Compose. El valor `2` equilibró bien el uso de CPU y memoria.

```bash
COMPOSE_PARALLEL_LIMIT=2 docker compose build
```

La salida muestra las once imágenes construidas en orden:

```
✔ Image subsonic-frontend            Built
✔ Image subsonic-auth:local          Built
✔ Image subsonic-event:local         Built
✔ Image subsonic-catalog:local       Built
✔ Image subsonic-commerce:local      Built
✔ Image subsonic-provider:local      Built
✔ Image subsonic-auth-seed:local     Built
✔ Image subsonic-catalog-seed:local  Built
✔ Image subsonic-event-seed:local    Built
✔ Image subsonic-commerce-seed:local Built
✔ Image subsonic-provider-seed:local Built
```

[Captura EC2-build]
*Figura: salida de `docker compose build` con paralelismo limitado.*

### Cambio necesario en el Compose

En la versión local del Compose el frontend publicaba `127.0.0.1:5173:80`,
lo que solo expone el puerto dentro de la máquina y no permite tráfico
desde internet. Para el despliegue en AWS se sustituyó por `80:80` sin
prefijo, de forma que Nginx escuche en todas las interfaces:

```yaml
frontend:
  build:
    context: ./frontend
    dockerfile: Dockerfile
  ports:
    - "80:80"
```

Los cinco microservicios y PostgreSQL mantienen el binding a `127.0.0.1`,
lo cual es correcto: el acceso externo a sus rutas se hace a través del
proxy Nginx sobre el puerto 80, tal como describe la sección
"Frontend y proxy inverso" de la memoria.

### Arranque del stack

Con las imágenes construidas, se elevó la pila completa en segundo plano y
se esperó al estado saludable de todos los servicios:

```bash
docker compose up -d --wait --wait-timeout 300
```

El estado final puede comprobarse con:

```bash
docker compose ps --format "table {{.Service}}\t{{.Status}}"
```

Deben aparecer en estado *healthy* las cinco bases PostgreSQL, las cinco APIs
(`auth`, `catalog`, `event`, `commerce`, `provider`), el frontend y, en
estado *exited (0)*, los cinco trabajos de seed.

[Captura EC2-ps]
*Figura: salida de `docker compose ps` en la instancia EC2.*

### Validación en remoto

El smoke test de siempre (`scripts/smoke.py`) se ejecuta dentro de un
contenedor `auth-seed` que ya incluye las dependencias HTTP y las variables
de entorno. Se apunta al frontend local de la instancia:

```bash
docker compose run --rm -T --no-deps auth-seed \
    python /app/scripts/smoke.py --url http://localhost
```

La salida debe ser idéntica a la local: 21 comprobaciones correctas y
`Overall result: PASS`.

[Captura EC2-smoke]
*Figura: salida del smoke test en la instancia EC2.*

### Prueba desde el navegador

Abriendo `http://56.228.39.22/` desde cualquier equipo con acceso a internet
se sirve la SPA de Subsonic Festival gestionada por Nginx sobre el puerto 80
de la instancia. El flujo completo (login, catálogo, eventos, tienda y
proveedores) funciona igual que en el despliegue local, con datos
persistidos en los volúmenes de PostgreSQL de la máquina remota.

[Captura EC2-navegador]
*Figura: la aplicación servida en `http://56.228.39.22/`.*

### Comandos de gestión habituales

Una vez desplegado, el mantenimiento rutinario se resuelve con estas cuatro
operaciones:

```bash
docker compose logs --tail=100 servicio        # ver logs recientes
docker compose restart servicio                # reiniciar un servicio
docker compose pull                            # actualizar imágenes base
docker compose down                            # apagar conservando datos
```

Los volúmenes `auth-data`, `catalog-data`, `event-data`, `commerce-data` y
`provider-data` sobreviven a `down` para no perder los datos de demostración.
Un `docker compose up -d` posterior reutiliza el contenido existente.

### Coste aproximado

Con una `t2.micro` dentro del free tier (750 horas/mes durante doce meses) y
una Elastic IP asociada a la instancia en marcha, el coste mensual es cero
para un proyecto académico con actividad limitada. La Elastic IP deja de ser
gratuita si se libera o se asocia a una instancia parada, pero no afecta al
caso de uso mientras la instancia esté activa.

---

## Puntos para el guion de presentación (opcional)

- Se decidió AWS por ser el entorno que el grupo conoce, pero la
  arquitectura es portable a cualquier host con Docker Compose.
- Se optó por una instancia de free tier (`t2.micro`) y se documentaron las
  limitaciones reales: memoria insuficiente para once builds simultáneos.
- La mitigación (swap + paralelismo limitado) muestra un criterio de
  resolución de problemas en producción, no un simple `up --build`.
- Solo se expone el puerto 80; las APIs siguen siendo internas.
- Se mantiene la separación entre entorno local de validación y entorno
  público de demostración sin duplicar código ni configuración.
