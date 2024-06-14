Tras completar la instalación debemos seguir los siguientes pasos para poder configurar nuestro servidorLTSP:
## 1. Configurar la red
El entorno de ejecución previo al arranque (PXE) se refiere a un protocolo utilizado para iniciar sistemas operativos a través de una red. Esta metodología permite la instalación de una distribución GNU/Linux preferida en un dispositivo portátil, servidor o computadora de escritorio a través de la red.

Antes de continuar, es recomendable configurar el servidor de arranque PXE con una dirección IP estática. Para configurar una dirección IP estática en Ubuntu Server 22.04 LTS, comenzaremos accediendo al archivo de configuración de netplan. utilizando un editor de texto, específicamente nano, para facilitar este proceso, con una dual NIC, una para la conexión a internet y otra para la red interna.

`sudo nano /ect/netplan/red.yaml`

![netplan](https://github.com/lazarocgc/LTSP-PI/assets/171928160/9d181178-084a-4dc4-9f65-3c73f81ef9c1)

Para aplicar los cambios, ejecutamos:

`sudo netplan apply`

## Crear la estructura de directorios
La estructura de directorios tendrá la siguiente forma:

*/pxeboot*

Y como subdirectorios

* */config/* , donde guardaremos los archivos de arranque.
* */firmware/*, donde guardaremos los firmware.
* */images/*, donde guardaremos las imágenes que pueden listarse en el menú.
En el directorio */pxeboot/images/* copiaremos el contenido de cada imagen ISO en un subdirectorio por cada distribución. Esto lo veremos más adelante.

Para crear todos los directorios requeridos en un solo comando, ejecutamos:

`sudo mkdir -pv /pxeboot/{config,firmware,images}`

## Descargar el código fuente de iPXE y compilación en Ubuntu 22.04

Estos pasos los haremos en nuestra carpeta de `\home\$USER`, lo último será moverlo todo a los directorios creados en el paso anterior.

En primer lugar, actualizamos los repositorios e instalamos los siguientes paquetes:

`sudo apt update && sudo apt install build-essential liblzma-dev isolinux git -y`

Clonamos el repositorio de iPXE en GitHub en el servidor:

`git clone https://github.com/ipxe/ipxe.git`

Accedemos a la carpeta ipxe/src:

`cd ipxe/src`

Para configurar iPXE como arranque automático, hemos de crear el script correspondiente y relacionarlo con los firmwares de BIOS y UEFI cuando ya esté todo compilado.

Creamos el script de arranque para iPXE *bootconfig.ipxe* y lo abrimos con un editor como *nano* :

`nano bootconfig.ipxe`

Copiando el siguiente contenido:
```
#!ipxe <br>
dhcp <br>
chain tftp://192.168.67.1/config/boot.ipxe
```

Recordemos que la IP es la que hemos configurado como IP estática del servidor.

Para compilar los firmwares de iPXE tanto para BIOS como para UEFI y relacionadrlo con el menú de arranque, ejecutamos el siguiente comando:

`make bin/ipxe.pxe bin/undionly.kpxe bin/undionly.kkpxe bin/undionly.kkkpxe bin-x86_64-efi/ipxe.efi EMBED=bootconfig.ipxe`

## Copiando los firmwares ya compilados

Una vez que los firmwares de iPXE estén compilados, los copiamos en */pxeboot/firmware* en el servidor de arranque para que los equipos donde deseemos instalar los sistemas operativos puedan acceder vía TFTP.

`sudo cp -v bin/{ipxe.pxe,undionly.kpxe,undionly.kkpxe,undionly.kkkpxe} bin-x86_64-efi/ipxe.efi /pxeboot/firmware/`

Los archivos *ipxe.pxe, undionly.kpxe, undionly.kkpxe, and undionly.kkkpxe* son para arranques BIOS, mientras que *ipxe.efi* es para arranques UEFI.

## Instalar y configurar DHCP y TFTP

Para que PXE arranque, necesitaremos un servidor DHCP y TFTP ejecutándose. En este caso, usaremos *dnsmasq*.

`sudo apt install dnsmasq -y`

Crearemos un nuevo archivo de configuración para dnsmasq. Renombramos el original `/etc/dnsmasq.conf` a `/etc/dnsmasq.conf.backup` de la siguiente manera:

`sudo mv -v /etc/dnsmasq.conf /etc/dnsmasq.conf.backup`

Creamos un archivo vacío:

`sudo nano /etc/dnsmasq.conf`

Y añadimos el siguiente contenido:
```
interface=enp0s3
bind-interfaces
domain=glampinghub.local
dhcp-range=192.168.1.181,192.168.1.190,255.255.255.0,12h
dhcp-option=option:router,192.168.1.1
dhcp-option=option:dns-server,1.1.1.1
dhcp-option=option:dns-server,8.8.8.8
enable-tftp
tftp-root=/pxeboot

# boot config for BIOS systems
dhcp-match=set:bios-x86,option:client-arch,0
dhcp-boot=tag:bios-x86,firmware/ipxe.pxe

# boot config for UEFI systems
dhcp-match=set:efi-x86_64,option:client-arch,7
dhcp-match=set:efi-x86_64,option:client-arch,9
dhcp-boot=tag:efi-x86_64,firmware/ipxe.efi`
```
Para que los cambios tengan efecto, reiniciamos el servidor de dnsmasq:

`sudo systemctl restart dnsmasq`

Para comprobar que el servicio está ejecutándose, podemos comprobarlo de la siguiente manera:

`sudo systemctl status dnsmasq`

## Instalando y configurando el servidor NFS

Ubuntu 22.04 usa *casper* para arrancar la instalación modo "live". *Casper* soporta arranque PXE solo a través del protocolo NFS. Por ello, para arrancar Ubuntu Desktop 22.04 a través de PXE, necesitaremos un servidor *NFS* que sea accesible por toda la red local.

Para instalar NFS en el servidor, ejecutamos:

`sudo apt install nfs-kernel-server`

Abrimos el archivo de configuración de *NFS* `/etc/exports` de la siguiente manera:

`sudo nano /etc/exports`

Y añadimos la siguiente línea al final:

`/pxeboot           *(ro,sync,no_wdelay,insecure_locks,no_root_squash,insecure,no_subtree_check)`

Para efectuar los cambios y compartir la nueva configuración para que sea visible hay que ejecutar:

`sudo exportfs -av`

Obteniendo el siguiente resultado por pantalla:

```
root@ub22:$ sudo exportfs -av
*:/pxeboot
```

## Configurando iPXE

⚠️ La imagen ISO que descargaremos será de servidor, convirtiéndola en una versión de escritorio a través del autoinstalador de cloud-init como veremos en el último paso.
Descargamos la imagen de Ubuntu Server 22.04 en nuestro directorio de `/home/$USER`.

`cd` <br>
`wget https://releases.ubuntu.com/jammy/ubuntu-22.04.4-live-server-amd64.iso`

Una vez descargado, montamos la imagen en el directorio `/mnt`:

`sudo mount -o loop ubuntu-22.04.4-live-server-amd64.iso /mnt`

Creamos un directorio dedicado a Ubuntu 22.04 en `/pxeboot/images/`:

`sudo mkdir -pv /pxeboot/images/ubuntu-22.04`

Para copiar los contenidos de la ISO, ejecutamos rsync de la siguiente manera:

`sudo rsync -avz /mnt/ /pxeboot/images/ubuntu-22.04`

Desmontamos la imagen de Ubuntu 22.04 LTS de '/mnt':

`sudo umount /mnt`

Creamos el archivo de configuración `/pxeboot/config/boot.ipxe`:

`sudo nano /pxeboot/config/boot.ipxe`

Y añadimos lo siguiente en el caso de que tengamos dos, por ejemplo Ubuntu 22.04 y Lubuntu 18.04, tendríamos un archivo similar a esto repitiendo los procesos de descarga, creación y montaje descritos arriba (cada uno por sistema operativo):

```
#!ipxe

set server_ip  192.168.67.1
set root_path  /pxeboot

menu Select an OS to boot
item ubuntu-22.04         Install Ubuntu 22.04 LTS
item lubuntu-18.04         Install Lubuntu 18.04 LTS
choose --default exit --timeout 10000 option && goto ${option}

:ubuntu-22.04
set os_root ubuntu-22.04
kernel tftp://${server_ip}/images/${os_root}/casper/vmlinuz
initrd tftp://${server_ip}/images/${os_root}/casper/initrd
imgargs vmlinuz initrd=initrd boot=casper netboot=nfs ip=dhcp nfsroot=${server_ip}:${root_path}/images/${os_root} ds=nocloud;s=/cdrom/noclou>
boot

:lubuntu-18.04
set os_root lubuntu-18.04
kernel tftp://${server_ip}/images/${os_root}/casper/vmlinuz
initrd tftp://${server_ip}/images/${os_root}/casper/initrd
imgargs vmlinuz initrd=initrd boot=casper maybe-ubiquity netboot=nfs ip=dhcp nfsroot=${server_ip}:${root_path}/images/${os_root} ds=nocloud;>
boot
```
La especificación de parámetros de ds=nocloud;s=/cdrom/noclcloud/ sirve para detectar la configuración de inicio de nube, que posteriormente inicia un proceso de instalación automática. Esto puede resultar beneficioso en situaciones en las que ciertos dispositivos son propensos a elegir continuamente el arranque basado en red incluso después de la instalación, lo que podría generar un bucle infinito de instalaciones. Si este parámetro está presente y el sistema ya se ha instalado y reiniciado, es posible que aparezca un mensaje solicitando aprobación para continuar con otra instalación. En esta etapa, el usuario tendrá la opción de seleccionar "Sí" o "No".

## Autoinstall con cloud-init

Como introducción a este tema, [cloud-init](https://cloud-init.io/) es un proyecto de Canonical, empresa responsable de Ubuntu, para hacer esas plantillas automatizadas. Es multiplataforma, por lo que funciona también con distribuciones como Fedora o Arch Linux.

`cd /pxeboot/images`

Accedemos, en este caso, a la imagen creada de Ubuntu 20.04:

`cd ubuntu-20.04`

y creamos la carpeta `nocloud` dentro de ella:

`sudo mkdir nocloud && cd nocloud`

Creando dos archivos nuevos:

`sudo touch meta-data`

meta-data se quedará así vacío, quedando el que nos interesa:

`sudo nano user-data.yaml`

En este archivo yaml, copiaremos el contenido de este gist de GitHub donde podemos observar algunas personalizaciones

```
#cloud-config
autoinstall:
  version: 1  
  keyboard:
    layout:   es
    variant:  winkeys
  # The language used by default is English, so we don't need any locale value. The GNOME language pack is not required in this case
  # locale:     es_ES.UTF-8
  refresh-installer:
    update:   no
    channel:  "stable/ubuntu-$REL"
  apt:
    preserve_sources_list: false
    primary:
    - arches: [amd64, i386]
      uri: http://es.archive.ubuntu.com/ubuntu
    - arches: [default]
      uri: http://ports.ubuntu.com/ubuntu-ports
      geoip: true
  interactive-sections:
    - storage
  ssh:
    allow-pw: false
    # These public keys will be included in /root/.ssh/authorized_keys
    authorized-keys: [
    # Change the line below with your public key or keys
      ssh-ed25519 AAAAC3Nz....qk,
      ssh-ed25519 AAAAC3Nz....aC
    ]
    # A safety feature is to avoid the old digial signatures such as DSA or less than 4096-bit RSA
    genkeytypes: [ecdsa, ed25519]
    install-server: true
  packages:
    - ubuntu-desktop
    - gnome-software
    - net-tools
    - gparted
    - flameshot
    - gnome-tweaks
    - ubuntu-restricted-extras
    # In case we need to install and set the spanish language, we should install this package
    # - language-pack-gnome-es
  package_update: true
  package_upgrade: true
  user-data:
    timezone: Europe/Madrid
    hostname: ubuntufocal
    users:
      - name: administrator
        gecos: Administrador
        # The command to hash the password is: openssl passwd -6 -stdin <<< [plain_text_password]
        # This password is: admin
        passwd: $6$iDcq/4/.hhGuXplM$FKM570AyqgKm7hTGLTJemDgomoPVRrFwMxOAIr/7eB6rakH6FettIZIaXb/epk2IT5LtZYynO1Y14HvjtMMGy0
        groups: sudo
        sudo: ['ALL=(ALL) NOPASSWD:ALL']        
        lock_passwd: false
        shell: /bin/bash
        ssh-authorized-keys:
          - ssh-ed25519 AAAAC3Nz....qk [e-mail publick-key]
      - name: user
        gecos: Ubuntu User
        # This password is: user
        passwd: $6$Ehc/g3v/Px9YRt3U$iTXuZYgyniNDVs6OSpnJ3PuGuZDeJpromK.eZUrhpQBbxuZKm.kD00U5Ukxhi8VmDQcXilLEl9acyzJvBf.Qf/
        groups: sudo
        lock_passwd: false        
        shell: /bin/bash  
  late-commands:
    # Enabling the Ubuntu plymouth
    - >-
      curtin in-target --
      sed -i /etc/default/grub -e
      's/GRUB_CMDLINE_LINUX_DEFAULT=".*/GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"/'
    # Removing the version upgrader  
    - >-
      curtin in-target --
      sed -i /etc/update-manager/release-upgrades -e
      's/Prompt=.*/Prompt=never/'
    - curtin in-target -- update-grub
    - curtin in-target --target=/target -- apt update
    - curtin in-target --target=/target -- apt upgrade -y
```

## Arranque de Ubuntu 22.04
Hecho todo lo anterior, arranca cualquier equipo con la opción por red y este detectará el servidor de arranque PXE presente en la red local.

<p align="center">
<a href="https://github.com/lazarocgc/LTSP-PI/wiki/InstalacionServidor">Anterior</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/Doc_PI">Índice</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/ConfiguracionCliente">Siguiente</a> 
</p>
