# 7.1.- Grado de consecución de objetivos



| Objetivo  | Grado de consecución |
|  :---: | :---: |
| Instalación y configuración de un servidor de terminales <br> que permita abrir sesiones remotas desde un terminal a través de la red	  | Terminado, creado el servidor con el software necesario para permitir <br> abrir sesiones remotas desde un terminal a través de la red  |
| Minimizar un 80% las actuaciones <br> de mantenimiento o configuración | Terminado, solo se debe realizar <br> mantenimiento al servidor y no a los clientes |
| Uso de software libre para ahorrar costes | Terminado, utilizado software Linux |
| Estudio e implementación de una solución <br> mediante software libre para ahorrar costes	 | Terminado, utilizado la solución LTSP |
| Posibilidad de que equipos con un hardware mínimo <br> puedan abrir sesiones remotas | Terminado, equipos con un mínimo de procesador Pentium Pro o superior, <br> tarjeta de red de 100 MB/s y RAM entre 512 MB a 2 GB dependiendo <br> del sistema elegido en el menu de iPXE |
|Abrir una sesión remota y elegir una distribución <br> Linux de entre varias posibilidades	| Terminado, se puede abrir sesiones <br> en diferentes distribuciones de Linux|

## 7.2.- Problemas encontrados
### 7.2.1. Arranque cliente ligero
Al principio de la práctica tras tener configurado los clientes y el servidor para tener conexión entre sí, el cliente ligero cada vez que se iniciaba se le borraba de forma automática la configuración de red que tenía puesta desde un principio. <br>
<image src="https://github.com/lazarocgc/LTSP-PI/assets/171928160/8b83b189-53b5-4983-94d6-0f71d1362914" width="666" height="412px"> 
### Posibles soluciones
Configurar un script para que al arrancar tenga de manera automática la configuración de red.
Para ello tras buscar información encontramos que podemos hacerlo mediante un script que se tiene que crear en el servidor el cual se guarda en la ruta:
`/etc/dnsmasq.conf` </br>
Dentro usamosla siguiente configuración:<br>
<image src="https://github.com/lazarocgc/LTSP-PI/assets/171928160/c32451a9-a526-4922-a528-a20540783866" width="auto" height="auto"> </br></br>

Con esta configuración lo que hará el cliente será adaptar la configuración que tiene con la anteriormente configurada arriba, para estar dentro de la misma red y pueda conectarse con el servidor. Además también configura el cliente para que pueda arrancar a través de la red (PXE boot) usando LTSP (Linux Terminal Server Project). De igual forma, dependiendo de su arquitectura (BIOS o UEFI), se les proporcionará el archivo de arranque adecuado (iPXE para BIOS y EFI para UEFI) desde el servidor TFTP.
### Configuración adoptada
Intentamos buscar soluciones alternativas pero la más práctica y la que más nos gustó fue la anteriormente explicada.


### 7.2.2. Montaje fallido: operación no permitida.
Tras tener los clientes operativos y el servidor configurado en red nos pasó que a la hora de terminar de configurar iPXE no nos permitía montar la iso que queríamos usar para LTSP. Era a la hora de ejecutar el comando `sudo mount -o loop ubuntu-22.04.4-live-server-amd64.iso /mnt`.

### Posibles soluciones
* Solución 1:Lo primero fue asegurarse de que la imagen ISO no está dañada. Para ello verificamos la suma de de la ISO mediante el siguiente comando:
`sha256sum /home/user/downloads/ubuntu-22.04.4-live-server-amd64.iso` <br>
Tras comprobarlo vimos que estaba bien y que la descarga no estaba corrupta.

* Solución 2: Después intentamos cambiar la ruta de montaje de la iso con una ubicación diferente a la anteriormente usada: `sudo mount -o loop ubuntu-22.04.4-live-server-amd64.iso /media/opd/"`. <br>
Pero de igual forma nos seguía dando error.

### Solución adoptada
Tras varios problemas por el camino, tuvimos que rehacer el servidor entero, ya que de un día para otro dejo de funcionar y ni si quiera encendía. Tras intentar varias soluciones tuvimos que rehacer el servidor de 0 y esta vez usamos un Ubuntu cliente el cual configuramos y convertimos en servidor. A la hora de intentar montar esta vez la imagen ya no nos dio problemas.

### 7.2.3. Problemas de dependencias con el servicio NFS.
Tras intentar configurar el servicio NFS el cual necesitaremos ya que hace que un cliente pueda acceder a archivos compartidos en una red y gracias a esto poder ejecutar LTSP, usaremos y compartiremos ciertos recursos y configuraciones entre el servidor y los clientes con NFS. Nuestro problema fue que no podíamos hacer uso del servicio ya que al instalarse no descargó o no tenía todas las librerías y dependencias que necesitaba. El error:
```
The job identifier is 489 and the job result is dependency.
Jun 05 13:52:16 us-gema systemd[1]: nfs-server.service: Job nfs-server.service/start failed with result 'dependency'.
Jun 05 13:52:16 us-gema systemd[1]: nfs-mountd.service: Job nfs-mountd.service/start failed with result 'dependency'.
Jun 05 13:52:16 us-gema sudo[841]: pam_unix(sudo:session): session closed for user root
```

### Posibles soluciones
Lo primero verificar el estado de los servicios que nos dan error. Lo haremos mediante los comandos: <br>
`sudo systemctl status nfs-server` `sudo systemctl status nfs-mountd`

Tras esto también comprobamos las dependencias de cada servicio con el siguiente comando : <br>
`sudo systemctl show -p Wants nfs-server`
`sudo systemctl show -p Wants nfs-mountd`

También usamos el comando `sudo journalctl -xe` para ver de forma más detallada. Las opciones que tenemos como por ejemplo el "-x" añade contexto adicional a los mensajes de registro y el "-e" salta directamente al final del registro para ver los mensajes más reciente.

### Solución adoptada
Tras revisar y cambiar diferentes ficheros e incluso reinstalando de 0 los servicios, conseguimos que funcionase, pero esta vez fue en la máquina nueva que tuvimos que usar ya que nuestro primer servidor murió. Ahi ya si que hicimos que funcionase y tuviera las dependencias y todo actualizado. Hicimos uso de los siguientes comandos para instalarlo y posteriormente instalarlo.
```
sudo apt update
sudo apt install nfs-kernel-server
```
### 7.2.4. Error crítico de Servidor.
Hemos tenido uno de los peores errores que nos hemos podido encontrar. Un día cuando estabamos configurando el Servidor al reiniciarse dejó de funcionar sin razón alguna. Dejó de iniciarse y no podíamos ni acceder a la shell, ni ejecutar nada. Quedó totalmente fuera de servicio y tuvimos que reinstalar todo de cero.

# boot config for BIOS systems
dhcp-match=set:bios-x86,option:client-arch,0
dhcp-boot=tag:bios-x86,firmware/ipxe.pxe

# boot config for UEFI systems
dhcp-match=set:efi-x86_64,option:client-arch,7
dhcp-match=set:efi-x86_64,option:client-arch,9
dhcp-boot=tag:efi-x86_64,firmware/ipxe.efi`



## 7.3 Mejoras futuras

### 7.3.1- Optimizar de NFS
https://ltsp.org/man/ltsp-nfs/

### 7.3.2- Ver archivos log clientes
https://ltsp.org/advanced/netconsole/

### 7.3.3- Cifrado
https://ltsp.org/advanced/coding/




<p align="center">
<a href="https://github.com/lazarocgc/LTSP-PI/wiki/6Doc_Recursos">Anterior</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/Doc_PI">Índice</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/8Doc_Referecia_Bibliografia">Siguiente</a> 
</p>