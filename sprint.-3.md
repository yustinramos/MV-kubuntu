# Sprint 3: Cierre, Docker Hub y Kubernetes (`g01-consola` y `g01-grafica`)

[⬅ Volver a la portada](README.md)

## 1. Resumen del Sprint 3
En este sprint se completó el cierre técnico y de documentación del proyecto final:
- Construcción de una imagen propia a partir de la imagen base asignada al Grupo 01 (`ubuntu`), con `git`, `curl`, editor y compilador instalados mediante `apt`, usuario sin privilegios de administrador (`appuser`) y comentarios en cada instrucción del `Dockerfile`.
- Ejecución y administración del ciclo de vida del contenedor (`run`, `ps`, `exec`, `logs`, `stop`, `rm` e `inspect`).
- Etiquetado, publicación en Docker Hub (`marianamejia22/g01-so:v1`), prueba de `docker rmi` y `docker pull`, y redacción del `README` público de la imagen.
- Despliegue en Kubernetes con Minikube (`--driver=docker` como usuario normal, sin `sudo`), ajuste de almacenamiento moviendo el `data-root` de Docker a `/home/docker-data` tras detectar falta de espacio en `/var`, verificación dentro del pod (`git --version` y `whoami`), escalamiento a 4 réplicas y recreación automática al borrar un pod.
- Publicación del sitio web completo en GitHub Pages (`lang: es` en `_config.yml`), `Dockerfile` y YAML en el repositorio, y registro de `codigo_sprint3.txt`.

---

## 2. Comandos Utilizados por Punto

| Punto del Sprint 3 | Comandos principales | Para qué sirven |
| :--- | :--- | :--- |
| **1. `Dockerfile`** | `docker build -t marianamejia22/g01-so:v1 .`, `docker images` | Construir la imagen propia desde la base asignada y verificar su creación local |
| **2. Contenedor** | `docker run`, `docker ps`, `docker exec`, `docker logs`, `docker stop`, `docker rm`, `docker inspect` | Ejecutar el contenedor, inspeccionar procesos/logs/metadatos, entrar y detener/eliminar |
| **3. Docker Hub** | `docker tag`, `docker push`, `docker rmi`, `docker pull` | Publicar la imagen en el repositorio público de Docker Hub, borrarla localmente y volverla a descargar |
| **4. Kubernetes (Minikube)** | `minikube start --driver=docker`, `kubectl get nodes`, `kubectl apply -f ...`, `kubectl get pods -o wide`, `kubectl exec`, `kubectl scale`, `kubectl delete pod`, `kubectl get rs` | Levantar el clúster sin `sudo`, desplegar el `Deployment` de 2 réplicas con `sleep infinity`, validar dentro del pod, escalar a 4 réplicas y comprobar la recreación automática |
| **5. Código del sprint y sitio** | `echo "..." > ~/codigo_sprint3.txt`, `cat ~/codigo_sprint3.txt`, `date` | Guardar el código publicado por el docente en el home de las VMs y mostrarlo junto con la fecha en el video |

---
## 3. Contenedor: ejecución, ciclo de vida e inspección

| # | Comando | Descripción |
|---|---------|-------------|
| 1 | `docker run` | Crea e inicia un nuevo contenedor a partir de una imagen. Si la imagen no está descargada localmente, primero la obtiene desde el registro (como Docker Hub). Con opciones como `-it` permite ejecutar un contenedor interactivo con terminal. |
| 2 | `docker ps` | Lista los contenedores que están corriendo actualmente. Con `-a` (`docker ps -a`) muestra también los que ya se detuvieron o terminaron, junto con su ID, nombre, imagen, estado y puertos. |
| 3 | `docker exec` | Ejecuta un comando adicional dentro de un contenedor que ya está en ejecución (por ejemplo, abrir una terminal con `/bin/bash` o `/bin/sh`, o revisar un archivo o usuario dentro del contenedor). |
| 4 | `docker logs` | Muestra la salida estándar (`stdout`) y los mensajes de error (`stderr`) que ha generado un contenedor, útil para revisar qué ha impreso o qué ocurrió durante su ejecución. |
| 5 | `docker stop` | Detiene de forma ordenada uno o más contenedores activos: envía primero una señal de terminación (`SIGTERM`) para que cierren limpiamente y, si no responden tras un tiempo de espera, los fuerza con `SIGKILL`. |
| 6 | `docker rm` | Elimina uno o más contenedores detenidos para liberar espacio o limpiar pruebas anteriores. Si el contenedor sigue corriendo, hay que detenerlo antes o usar `-f`. |
| 7 | `docker inspect` | Muestra información detallada en formato JSON sobre la configuración y el estado de un contenedor (o imagen): red, dirección IP, puntos de montaje, usuario, variables de entorno y comandos. |

## 4. Evidencias Gráficas (Sprint 3)

> En cada captura de terminal se muestran el *prompt* (`usuario@equipo`), la fecha del sistema (`date`) y la salida completa sin recortes.

### 3.1. `Dockerfile` y construcción de imagen
- **Qué se hizo:** Se redactó el `Dockerfile` con comentarios en cada instrucción partiendo de la imagen base asignada, instalando `git`, `curl`, editor y compilador con `apt`, y creando el usuario sin privilegios de administrador (`appuser`).
- **Comandos / Archivos:** `Dockerfile` en el repositorio, `docker build` y `docker images`.
![Dockerfile y construcción de imagen 3-01-1](img/s3-01-1dockerfile-build.png)
![Dockerfile y construcción de imagen 3-01-2](img/s3-01-2dockerfile-build.png)
![Dockerfile y construcción de imagen 3-01-3](img/s3-01-2dockerfile-build.png)
![Dockerfile y construcción de imagen 3-01-4](img/s3-01-2dockerfile-build.png)


### 3.2. Ciclo de vida del contenedor
- **Qué se hizo:** Se ejecutó un contenedor y se demostraron los comandos `run`, `ps`, `exec`, `logs`, `stop`, `rm` e `inspect` con su explicación breve.
- **Comandos:** `docker run`, `docker ps`, `docker exec`, `docker logs`, `docker stop`, `docker rm` y `docker inspect`.
![Ciclo de vida del contenedor 3-02-1](img/s3-02-1contenedor-ciclo.png)
![Ciclo de vida del contenedor 3-02-2](img/s3-02-2contenedor-ciclo.png)
![Ciclo de vida del contenedor 3-02-3](img/s3-02-3contenedor-ciclo.png)

### 3.3. Publicación, `pull` y `README` en Docker Hub
- **Qué se hizo:** Se etiquetó y subió la imagen a Docker Hub (`marianamejia22/g01-so:v1`), se eliminó la imagen local y se descargó con `docker pull`, verificando la URL pública y el `README` con el nombre del grupo, distribución base, herramientas y comando `docker run`.
- **Comandos / Evidencia:** `docker push`, `docker rmi`, `docker pull`, captura de la URL pública y `README` en Docker Hub.
![Push, pull y README en Docker Hub 3-03-1](img/s3-03-1docker-hub.png)
![Push, pull y README en Docker Hub 3-03-2](img/s3-03-2docker-hub.png)
## [URL del Docker hub](https://hub.docker.com/r/marianamejia22/g01-so)

### 3.4. Kubernetes en `g01-consola`: nodo, `Deployment` (2 réplicas) y verificación en el pod
- **Qué se hizo:** Se arrancó Minikube con `--driver=docker` desde el usuario normal (sin `sudo`), se aplicó el YAML con 2 réplicas y `command: ["sleep", "infinity"]` (tras liberar `/var` y mover Docker a `/home/docker-data`), y se verificó dentro de un pod una herramienta instalada (`git --version`) y el usuario no-root (`whoami`).
- **Comandos / Archivos:** YAML en el repositorio, `minikube start --driver=docker`, `kubectl get nodes`, `kubectl apply`, `kubectl get pods -o wide`, `kubectl exec` (`git --version`, `whoami`).
![Minikube, Deployment de 2 réplicas y verificación dentro del pod 3-04-1](img/s3-04-1k8s-deploy-exec.png)
![Minikube, Deployment de 2 réplicas y verificación dentro del pod 3-04-2](img/s3-04-2k8s-deploy-exec.png)
![Minikube, Deployment de 2 réplicas y verificación dentro del pod 3-04-3](img/s3-04-3k8s-deploy-exec.png)
![Minikube, Deployment de 2 réplicas y verificación dentro del pod 3-04-4](img/s3-04-4k8s-deploy-exec.png)
![Minikube, Deployment de 2 réplicas y verificación dentro del pod 3-04-5](img/s3-04-5k8s-deploy-exec.png)
![Minikube, Deployment de 2 réplicas y verificación dentro del pod 3-04-6](img/s3-04-6k8s-deploy-exec.png)

### 3.5. Escalamiento a 4 réplicas y recreación automática de pod
- **Qué se hizo:** Se escaló el `Deployment` a 4 réplicas, se borró un pod y se verificó con `get pods` (antes y después) cómo se recrea automáticamente, explicando quién lo recrea (el **ReplicaSet** gestionado por el **Deployment** para mantener las réplicas deseadas).
- **Comandos:** `kubectl scale deployment ... --replicas=4`, `kubectl get pods`, `kubectl delete pod ...`, `kubectl get pods` y `kubectl get rs`.
![Escalamiento a 4 réplicas y recreación de pod 3-05-1](img/s3-05-1k8s-escalar-borrar.png)
![Escalamiento a 4 réplicas y recreación de pod 3-05-2](img/s3-05-2k8s-escalar-borrar.png)


---

## 5. Video de Sustentación del Sprint 3 (Máximo 5 Minutos)
> En el video se muestra `codigo_sprint3.txt` con `cat` y `date` en el *home* del usuario principal, y cada integrante aparece con su rostro diciendo su nombre y qué hizo en los primeros 10 segundos.

[Ver video del Sprint 3 en YouTube](https://youtu.be/TU_ENLACE_DEL_SPRINT_3)
