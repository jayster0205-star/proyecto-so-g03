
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
-![](SPRINT1/imagenes/1.png.png)
- ![](SPRINT1/imagenes/2.png)
- ![](SPRINT1/imagenes/5.png)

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
- ![](SPRINT1/imagenes/6.png)
- ![](SPRINT1/imagenes/7.png)
- ![](SPRINT1/imagenes/8.1.png)

**Explicación:** Se verificaron las particiones y el funcionamiento de las herramientas.

## Punto 3. Red

**Qué hicimos:** Configuramos NAT y adaptador solo-anfitrión.

**Comandos utilizados:**
- date
- ip a
- ping

**Evidencias:**
- ![](SPRINT1/imagenes/9.png)
- ![](SPRINT1/imagenes/10.png)
- ![](SPRINT1/imagenes/11.png)

**Explicación:** Se comprobó la comunicación entre las dos máquinas virtuales.

## Punto 4. SSH

**Qué hicimos:** Conectamos desde Fedora hacia Ubuntu por SSH.

**Comando utilizado:**
- ssh usuario@IP_DE_UBUNTU

**Evidencia:**
- ![](SPRINT1/imagenes/12.png)

**Explicación:** Se comprobó el acceso remoto desde la máquina gráfica a la de consola.

## Punto 5. Instantáneas

**Qué hicimos:** Creamos una instantánea en cada máquina virtual.

**Nombre:** instalacion-limpia

**Evidencias:**
![](SPRINT1/imagenes/13.png)

**Explicación:** Se guardó el estado de cada máquina después de la instalación.

