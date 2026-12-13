# Proyecto Final · Sistemas Operativos (750001C)

**Universidad del Valle** · Tecnología en Desarrollo de Software · Semestre 3-2026  
**Docente:** Mg. José Alexander Castañeda Muñoz  
**Grupo:** Grupo 01  
**Repositorio:** [yustinramos/MV-kubuntu](https://github.com/yustinramos/MV-kubuntu)

---

## 1. Descripción del Proyecto

Este sitio documenta el diseño, instalación, administración y despliegue de una infraestructura virtualizada compuesta por dos máquinas virtuales en **VirtualBox**: una estación cliente con entorno gráfico (**Kubuntu**, `g01-grafica`) y un servidor administrado en modo consola (**Debian 13**, `g01-consola`). A lo largo de tres sprints se implementaron particionado manual, conectividad en red, seguridad mediante llaves SSH y firewall, automatización con scripts, gestión de procesos y despliegue de contenedores con Docker y Kubernetes.

### Integrantes del Grupo 01

| Integrante | Usuario de GitHub | Rol / Aporte Principal |
| --- | --- | --- |
| Yustin Ramos | `@yustinramos` | Administración del repositorio, montaje de máquinas virtuales y configuración de red |
| Mariana Mejía | `@mejiamariana-desig` | Configuración de Kubuntu (`g01-grafica`) y Debian 13 (`g01-consola`), particionado manual, SSH y firewall |
| Yeraldin Rivera | `@riverayeraldin44-source` | Scripts de automatización, gestión de procesos, contenedores con Docker y despliegue en Kubernetes |

---

## 2. Documentación por Sprints

- [Sprint 1: Montaje, Particionado y Red](sprint-1.md) — Instalación de Kubuntu (`g01-grafica`) y Debian 13 (`g01-consola`), particionado manual, red, acceso SSH e instantáneas.
- [Sprint 2: Servicios, Llaves SSH y Firewall](sprint-2.md) — Configuración de OpenSSH, autenticación sin contraseña con llaves criptográficas y reglas UFW.
- [Sprint 3: Scripts, Procesos, Docker y Kubernetes](sprint-3.md) — Scripts `.sh` y `.desktop`, simulación de proceso zombi, imagen en Docker Hub y clúster en Minikube.

---

## 3. Distribuciones Utilizadas y Ficha Técnica

### 3.1. Máquina Cliente (`g01-grafica`) · Kubuntu

| Característica | Especificación |
| --- | --- |
| **Distribución y versión** | Kubuntu 26.10 (*Stonking Stingray*) |
| **Arquitectura** | `amd64` (`x86_64`) |
| **Entorno de escritorio** | KDE Plasma (modo gráfico) |
| **Rol en el proyecto** | Estación cliente para administración remota por SSH, pruebas de red y entorno gráfico |
| **Almacenamiento** | Disco virtual dinámico (`VDI`) con sistema de archivos `ext4` |

### 3.2. Máquina Servidor (`g01-consola`) · Debian 13

| Característica | Especificación |
| --- | --- |
| **Distribución y versión** | Debian GNU/Linux 13 (*Trixie*) · NETINST |
| **Arquitectura** | `amd64` (`x86_64`) |
| **Modo de arranque** | Consola pura (`multi-user.target`, sin entorno gráfico) |
| **Rol en el proyecto** | Servidor de servicios SSH, firewall UFW, ejecución de procesos y contenedores |
| **Disco y particionado (`/dev/sda` · 26.8 GB)** | `/` (`12.0 GB`, `ext4`), `/var` (`4.0 GB`, `ext4`), `swap` (`2.0 GB`), `/home` (`8.8 GB`, `ext4`) |

---

## 4. Cuadro Comparativo del Instalador

| Criterio | Instalador de Kubuntu (Calamares) | Instalador de Debian 13 (NETINST Modo Texto) |
| --- | --- | --- |
| **Interfaz de usuario** | Gráfica, asistida con ratón y ventanas visuales | Basada en menús numerados en consola (sin interfaz gráfica) |
| **Consumo de recursos durante instalación** | Mayor uso de memoria RAM por cargar el entorno Live KDE | Mínimo consumo de RAM y CPU; ideal para servidores |
| **Particionado de disco** | Visual mediante barras gráficas y asistentes automáticos | Manual y granular por sectores/tamaños exactos y puntos de montaje |
| **Selección de paquetes (`tasksel`)** | Instala suite completa de escritorio y aplicaciones ofimáticas | Permite elegir únicamente utilidades estándar del sistema y servidor SSH |
| **Dependencia de red** | Instala el sistema base desde la imagen ISO local sin conexión obligatoria | Descarga los paquetes actualizados directamente desde réplicas (`deb.debian.org`) |
| **Perfil recomendado** | Usuarios finales, estaciones de trabajo y entornos de escritorio | Servidores de producción, infraestructura cloud y administración remota |

---

## 5. Conclusiones por Integrante

### Yustin Ramos (`@yustinramos`)
> *A lo largo de este proceso aprendí a coordinar mejor el trabajo en equipo y a presentar los avances de manera clara y ordenada ante los demás. Durante la organización del material tuvimos inconvenientes al ubicar y subir algunos archivos en el lugar correcto, lo cual resolvimos revisando con detenimiento cada carpeta y verificando el orden antes de publicar. Si tuviera la oportunidad de repetirlo, establecería desde el inicio una organización más rigurosa de los documentos para trabajar con mayor fluidez.*

### Mariana Mejía (`@mejiamariana-desig`)
> *Durante el desarrollo de este proyecto aprendí a preparar los entornos de trabajo con mayor atención al detalle y a verificar que cada parte cumpliera con lo solicitado. En el camino se presentaron dificultades para lograr que las conexiones y las restricciones funcionaran como esperábamos sin afectar el acceso necesario, situación que logramos superar mediante pruebas constantes y ajustes ordenados. En una próxima experiencia, documentaría cada paso desde el comienzo para facilitar la revisión y evitar repeticiones.*

### Yeraldin Rivera (`@riverayeraldin44-source`)
> *Con la realización de estas etapas aprendí a estructurar mejor las tareas repetitivas y a comprender con mayor claridad el funcionamiento general del sistema durante su ejecución. En algunos momentos nos enfrentamos a fallos o resultados distintos a los previstos, los cuales solucionamos analizando el problema con paciencia y aplicando los cambios pertinentes hasta obtener el comportamiento adecuado. Si volviera a hacerlo, planificaría con mayor antelación las pruebas de cada etapa para trabajar con más tranquilidad en los cierres.*

---

## 6. Contenedor: ejecución, ciclo de vida e inspección

| # | Comando | Descripción |
|---|---------|-------------|
| 1 | `docker run` | Crea e inicia un nuevo contenedor a partir de una imagen. Si la imagen no está descargada localmente, primero la obtiene desde el registro (como Docker Hub). Con opciones como `-it` permite ejecutar un contenedor interactivo con terminal. |
| 2 | `docker ps` | Lista los contenedores que están corriendo actualmente. Con `-a` (`docker ps -a`) muestra también los que ya se detuvieron o terminaron, junto con su ID, nombre, imagen, estado y puertos. |
| 3 | `docker exec` | Ejecuta un comando adicional dentro de un contenedor que ya está en ejecución (por ejemplo, abrir una terminal con `/bin/bash` o `/bin/sh`, o revisar un archivo o usuario dentro del contenedor). |
| 4 | `docker logs` | Muestra la salida estándar (`stdout`) y los mensajes de error (`stderr`) que ha generado un contenedor, útil para revisar qué ha impreso o qué ocurrió durante su ejecución. |
| 5 | `docker stop` | Detiene de forma ordenada uno o más contenedores activos: envía primero una señal de terminación (`SIGTERM`) para que cierren limpiamente y, si no responden tras un tiempo de espera, los fuerza con `SIGKILL`. |
| 6 | `docker rm` | Elimina uno o más contenedores detenidos para liberar espacio o limpiar pruebas anteriores. Si el contenedor sigue corriendo, hay que detenerlo antes o usar `-f`. |
| 7 | `docker inspect` | Muestra información detallada en formato JSON sobre la configuración y el estado de un contenedor (o imagen): red, dirección IP, puntos de montaje, usuario, variables de entorno y comandos. |

---

## 7. Declaración de Uso de Inteligencia Artificial (IA)

Para el desarrollo y documentación de este proyecto se utilizaron herramientas de Inteligencia Artificial generativa como apoyo técnico y de redacción, bajo supervisión y verificación directa de los integrantes del grupo:

- **Herramienta utilizada:** Google Gemini.
- **Propósito de uso:** Apoyo en la estructuración de las páginas en formato Markdown, verificación de sintaxis para GitHub Pages, resolución de dudas durante el particionado manual de Debian 13 y revisión de comandos de administración en Linux.
- **Validación humana:** Todos los comandos, configuraciones de red, reglas de firewall, scripts, capturas de pantalla y videos de sustentación fueron ejecutados, comprobados y documentados directamente por los integrantes del Grupo 01 en sus propias máquinas virtuales.
