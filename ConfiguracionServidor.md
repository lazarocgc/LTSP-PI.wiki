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

## Descar el código fuente de iPXE y compilación en Ubuntu 22.04







<p align="center">
<a href="https://github.com/lazarocgc/LTSP-PI/wiki/InstalacionServidor">Anterior</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/Doc_PI">Índice</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/ConfiguracionCliente">Siguiente</a> 
</p>
