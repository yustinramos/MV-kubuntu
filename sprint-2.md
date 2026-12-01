# Sprint 2: Servicios (`g01-consola` y `g01-grafica`)

[⬅ Volver a la portada](README.md)

## 1. Resumen del Sprint 2
En este sprint se configuraron y validaron los servicios y tareas de administración principalmente en la VM de consola (`g01-consola`, IP `10.0.2.4`) y en la VM gráfica (`g01-grafica`, IP `10.0.2.3`) donde lo indica la guía:
- Gestión de usuarios, grupo `proyecto` y permisos en `/srv/proyecto`.
- Configuración de `sudo` (usuario con y sin privilegios), grupo de administradores (`sudo` o `wheel`) y ejemplos de `chmod` y `chown`.
- Firewall (`ufw`) con SSH permitido, políticas de denegación y pruebas de `curl` en el puerto `8080` desde la VM gráfica.
- Generación de llave SSH en la VM gráfica, acceso sin contraseña a la consola y actualización del sistema.
- Automatización con un script gráfico (lanzador `.desktop` con ícono) y un script de consola con validaciones y código de salida.
- Administración y observación de procesos (`R`, `S`, `T` y `Z` con `zombi.py`).
- Instalación y verificación de Docker Engine (`hello-world`, grupo `docker` y almacenamiento en `/var/lib/docker`).

---

## 2. Comandos Utilizados por Punto

| Punto del Sprint 2 | Comandos principales | Para qué sirven |
| :--- | :--- | :--- |
| **1. Usuarios y grupo** | `id`, `getent group proyecto`, `ls -ld /srv/proyecto` | Verificar pertenencia a grupos, existencia del grupo `proyecto` y permisos de `/srv/proyecto` |
| **2. `sudo` y permisos** | `sudo`, `chmod`, `chown` | Probar `sudo` permitido/negado, identificar grupo administrador (`sudo`/`wheel`) y modificar permisos/propietario |
| **3. Firewall y puerto 8080** | `sudo ufw allow ssh`, `sudo ufw enable`, `sudo ufw status verbose`, `sudo ufw allow 8080/tcp`, `curl` | Permitir SSH, activar el firewall, comprobar bloqueo inicial del `8080` y verificar respuesta tras abrirlo |
| **4. Llave SSH y actualización** | `ssh-keygen -t ed25519`, `ssh-copy-id`, `ssh`, gestor de paquetes (`apt` / `dnf`) | Generar clave en la gráfica, copiarla a la consola, entrar sin contraseña y actualizar el sistema |
| **5. Script gráfico** | `chmod +x`, lanzador `.desktop` en `~/.local/share/applications/` | Dar ejecución al script en Bash y lanzarlo desde su ícono en el entorno gráfico |
| **6. Script de consola** | `./script_consola.sh <argumento>` | Ejecutar el script con validación de argumentos, mensajes claros y código de salida distinto de cero al fallar |
| **7. Procesos (`R`, `S`, `T`, `Z`)** | `ps`, `top`/`htop`, `pstree`, `pgrep`, `kill`, `pkill`, `nice`, `renice`, `/proc`, `ps -eo pid,stat,comm`, `python3 zombi.py` | Inspeccionar/controlar procesos, ajustar prioridades y observar estados `R`, `S`, `T` y `Z` |
| **8. Docker Engine** | `docker version`, `docker run hello-world`, `docker ps`, `docker info`, `df -h /var/lib/docker` | Verificar instalación de Docker, ejecución sin `sudo` tras reingreso, directorio raíz y espacio en disco |

---

## 3. Evidencias Gráficas (8 Puntos)

> En cada captura de terminal se muestran el *prompt* (`usuario@equipo`), la fecha del sistema (`date`) y la salida completa sin recortes.

### 3.1. Usuarios y grupo `proyecto` (`/srv/proyecto`)
- **Qué se hizo:** Se crearon los usuarios de los integrantes, el grupo `proyecto` y el directorio `/srv/proyecto` con lectura/escritura para el grupo y sin acceso para los demás, probando un acceso permitido y uno negado.
- **Comandos:** `id`, `getent group proyecto`, `ls -ld /srv/proyecto` y pruebas de acceso permitido/negado.
![Usuarios y grupo proyecto](img/s2-01-usuarios-grupo.png)
- **Explicación:** *(Escribe aquí una explicación breve de lo que muestra tu captura).*

### 3.2. `sudo`, grupo de administradores, `chmod` y `chown`
- **Qué se hizo:** Se verificó el grupo de administradores (`sudo` o `wheel`), se probó un usuario con `sudo` y otro sin `sudo` (intento negado), y se aplicaron ejemplos de `chmod` y `chown`.
- **Comandos:** Pruebas de `sudo` (permitido y negado), `chmod` y `chown`.
![Sudo y permisos](img/s2-02-sudo-permisos.png)
- **Explicación:** *(Escribe aquí una explicación breve de lo que muestra tu captura).*

### 3.3. Firewall y prueba de puerto `8080` con `curl`
- **Qué se hizo:** Se activó el firewall permitiendo SSH y negando lo demás, se levantó un servidor en el puerto `8080` de la consola, se comprobó que `curl` desde la VM gráfica falla antes de abrir el puerto, se abrió `8080` y se comprobó que `curl` responde.
- **Comandos:** `sudo ufw status verbose`, `sudo ufw allow 8080/tcp` y pruebas con `curl`.
![Firewall y puerto 8080](img/s2-03-firewall-8080.png)
- **Explicación:** *(Escribe aquí una explicación breve de lo que muestra tu captura).*

### 3.4. Llave SSH sin contraseña y actualización del sistema
- **Qué se hizo:** Se generó el par de llaves en la VM gráfica, se copió la clave pública a la VM de consola, se inició sesión sin contraseña y se actualizó el sistema.
- **Comandos:** `ssh-keygen -t ed25519`, `ssh-copy-id`, `ssh` y comando de actualización del sistema.
![Llave SSH y actualización](img/s2-04-llave-actualizacion.png)
- **Explicación:** *(Escribe aquí una explicación breve de lo que muestra tu captura).*

### 3.5. Script gráfico (`.desktop`)
- **Qué se hizo:** Se escribió un script en Bash con función, `if`, ciclo y comentarios, y se ejecutó desde un lanzador `.desktop` con ícono.
- **Comandos / Archivos:** Script en el repositorio y lanzador en `~/.local/share/applications/miscript.desktop`.
![Script gráfico desde lanzador](img/s2-05-script-grafico.png)
- **Explicación:** *(Escribe aquí una explicación breve de lo que muestra tu captura).*

### 3.6. Script de consola
- **Qué se hizo:** Se creó un script en Bash con un argumento, validaciones, mensajes claros y código de salida distinto de cero ante fallos, probando un caso exitoso y otro con error.
- **Comandos / Archivos:** Script en el repositorio y ejecuciones de prueba (caso válido y caso con fallo).
![Script de consola válido y con fallo](img/s2-06-script-consola.png)
- **Explicación:** *(Escribe aquí una explicación breve de lo que muestra tu captura).*

### 3.7. Procesos (`R`, `S`, `T` y `Z` con `zombi.py`)
- **Qué se hizo:** Se utilizaron herramientas de procesos (`ps`, `top`/`htop`, `pstree`, `pgrep`, `kill`, `pkill`, `nice`, `renice`, lectura de `/proc`) y se verificaron procesos en estados `R`, `S`, `T` y `Z` ejecutando `zombi.py`.
- **Comandos:** `ps`, `top`/`htop`, `pstree`, `pgrep`, `kill`, `pkill`, `nice`, `renice`, `/proc`, `python3 zombi.py` y `ps -eo pid,stat,comm`.
![Procesos y estado zombi](img/s2-07-procesos-zombi.png)
- **Explicación:** *(Escribe aquí una explicación breve de lo que muestra tu captura).*

### 3.8. Docker Engine
- **Qué se hizo:** Se instaló Docker Engine según la guía oficial de la distribución, se agregó el usuario al grupo `docker` (explicando su equivalencia a privilegios de administrador en el anfitrión), se cerró y reabrió sesión para usar `docker ps` sin `sudo`, se habilitó el servicio, se corrió `hello-world` y se revisó la ubicación de datos de Docker.
- **Comandos:** `docker version`, `docker run hello-world`, `docker ps`, `docker info` (`Docker Root Dir`) y `df -h /var/lib/docker`.
![Docker Engine y hello-world](img/s2-08-docker-engine.png)
- **Explicación:** *(Escribe aquí una explicación breve de lo que muestra tu captura).*

---

## 4. Video de Sustentación (Máximo 4 Minutos)
> En el video se muestra `codigo_sprint2.txt` con `cat` y `date` en el *home* del usuario principal de las dos VMs, y cada integrante aparece con su rostro diciendo su nombre y qué hizo en los primeros 10 segundos.

[Ver video del Sprint 2 en YouTube](https://www.youtube.com/watch?v=ID_DEL_VIDEO)
