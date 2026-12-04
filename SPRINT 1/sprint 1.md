
# Sprint 1 - Montaje
## Grupo 03

## Punto 1. Máquina virtual gráfica

**Qué hicimos:** Instalamos Fedora Workstation con particionado manual.

**Comandos utilizados:**
- date
- lsblk
- df -h
- cat /etc/fstab

**Evidencias:**
- Captura del particionado manual.
- Captura de los comandos.
- Captura de los dos navegadores y los dos editores.

**Explicación:** Se verificó la instalación y la distribución de las particiones.

## Punto 2. Máquina virtual de consola

**Qué hicimos:** Instalamos Ubuntu Server con particionado manual.

**Comandos utilizados:**
- date
- lsblk
- df -h
- cat /etc/fstab
- make --version
- rsync --version
- curl --version
- git --version
- wget --version

**Evidencias:**
- Captura del particionado manual.
- Captura de los comandos.
- Captura de las herramientas instaladas.

**Explicación:** Se verificaron las particiones y el funcionamiento de las herramientas.

## Punto 3. Red

**Qué hicimos:** Configuramos NAT y adaptador solo-anfitrión.

**Comandos utilizados:**
- date
- ip a
- ping

**Evidencias:**
- Captura de ip a en Fedora.
- Captura de ip a en Ubuntu.
- Captura de ping en ambos sentidos.

**Explicación:** Se comprobó la comunicación entre las dos máquinas virtuales.

## Punto 4. SSH

**Qué hicimos:** Conectamos desde Fedora hacia Ubuntu por SSH.

**Comando utilizado:**
- ssh usuario@IP_DE_UBUNTU

**Evidencia:**
- Captura de la sesión SSH abierta.

**Explicación:** Se comprobó el acceso remoto desde la máquina gráfica a la de consola.

## Punto 5. Instantáneas

**Qué hicimos:** Creamos una instantánea en cada máquina virtual.

**Nombre:** instalacion-limpia

**Evidencias:**
- Captura de Fedora.
- Captura de Ubuntu.

**Explicación:** Se guardó el estado de cada máquina después de la instalación.

