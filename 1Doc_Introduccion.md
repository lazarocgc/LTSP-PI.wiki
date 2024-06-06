## INTRODUCCIÓN

Actualmente, numerosos ordenadores personales antiguos se han vuelto obsoletos debido a capacidades de hardware insuficientes, lo que inhibe la instalación y ejecución de un sistema operativo moderno con una interfaz gráfica de usuario para el usuario. Sin embargo, estos dispositivos siguen funcionando adecuadamente; simplemente no son compatibles con los sistemas operativos actuales, que pueden carecer de controladores actualizados para hardware obsoleto.

A dichos dispositivos se les puede conceder una segunda oportunidad de utilidad mediante la ejecución remota de un sistema operativo completo, incluida la interfaz gráfica de usuario (GUI), desde un servidor terminal. Este proceso implica el establecimiento de un servidor, equipado con un servicio o conjunto de servicios instalado y configurado, que permite que una computadora personal se conecte remotamente a través de la red al servidor. Al hacerlo, el ordenador puede obtener un sistema operativo y funcionar en consecuencia.

Hay múltiples soluciones disponibles en el mercado y este proyecto tiene como objetivo eliminar la necesidad de que las computadoras personales que ejecutan el sistema operativo del servidor posean un disco duro, mejorando así el rendimiento. Esta capacidad se logrará a través del entorno de ejecución previo al arranque (PXE), un sistema que facilita el arranque y la instalación del sistema operativo en dispositivos a través de una red, independientemente de los dispositivos de almacenamiento de datos disponibles (como discos duros) o los sistemas operativos instalados.

El proyecto tiene como objetivo permitir a los clientes ejecutar sistemas operativos sin la necesidad de un disco duro a través de una red, permitiéndoles utilizar dispositivos de bajo rendimiento o bajo costo sin desperdiciarlos.

El proyecto LTSP (Thin Client) tiene como objetivo permitir la ejecución de Linux en dispositivos con recursos limitados mediante la utilización de un conjunto de aplicaciones de servidor que permiten la distribución del kernel de Linux y la ejecución de secuencias de script. Los clientes pueden acceder a las aplicaciones a través de una consola basada en texto o un servidor gráfico compartido utilizando el protocolo XDMCP. Cuando se configura para el arranque en red (carga desde la red), los clientes solicitan su propia dirección IP y la dirección IP del servidor LTSP a través de DHCP y cargan el kernel de Linux desde una imagen preconfigurada en el servidor a través del servicio Trivial File Transfer Protocol (TFTP). . Una vez que el cliente ha recuperado la información necesaria, monta el sistema de archivos raíz a través del servicio Network File System (NFS) e inicia Linux desde el sistema de archivos montado. El sistema X window permite la interacción gráfica entre el usuario y el cliente a través de la red, haciendo que la experiencia sea fluida y transparente.


El objetivo final de este proyecto es desarrollar un menú que permita a los clientes seleccionar e iniciar un sistema operativo remoto al iniciar su equipo, sin necesidad de un disco local. Una vez elegido el sistema operativo deseado, este se cargará e iniciará normalmente, como si estuviera instalado localmente, pero en realidad se cargará desde la red. Este enfoque innovador revolucionará la forma en que pensamos sobre los sistemas operativos y su distribución.
<p align="center">
 
<img width="600" height="550" src="https://github.com/lazarocgc/LTSP-PI/assets/171928160/c75cd7a2-5cd8-4552-b054-1411498c1b9f">
</p>
<p align="center">
<a href="https://github.com/lazarocgc/LTSP-PI/wiki/Doc_IP">Índice</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/2Doc_Objetivos_Requisitos">Siguiente</a>
</p>