# Introducción
¡La finalidad de este manual es mostrar como instalar LTSP. Se a continuación mostrará como configurar el servidor, clientes y demás elementos necesarios para ello.

Para ello primero instalamos Ubuntu 20.04 LTS en nuestro servidor.

Para instalar LTSP vamos a seguir los siguientes pasos:

## 1.Añadir el repositorio


1.1 Para acceder a la consola como root, ejecutamos: `sudo -i`

1.2 Añadimos el repositorio: `add-apt-repository ppa:ltsp`

1.3 Actualizamos los repositorios: `apt update`

## 2. Instalar los paquetes en el servidor
2.1 Instalamos los paquetes mediante el siguiente comando: <br>
`apt install --install-recommends ltsp ltsp-binaries ipxe dnsmasq nfs-kernel-server openssh-server squashfs-tools ethtool net-tools epoptes`

2.2 Añadimos al usuario al grupo: `gpasswd -a user epoptes`

<p align="center">
<a href="https://github.com/lazarocgc/LTSP-PI/wiki/Doc_PI">Índice</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/ConfiguracionServidor">Siguiente</a> 
</p>
