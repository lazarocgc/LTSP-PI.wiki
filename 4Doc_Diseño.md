# 4.1. Diseño General

En el diseño, es evidente que el servidor está conectado a dos redes distintas. La red externa facilita el acceso a Internet, mientras que la red interna, también conocida como red de área local (LAN), alberga los dispositivos cliente que utilizarán los recursos del servidor.

# 4.2 Diseño Detallado


![Sin título](https://github.com/lazarocgc/LTSP-PI/assets/171928160/5a95aaca-96dc-493e-9af7-3bc8f0bd96b1)



* El servidor LTSP: este componente es responsable de almacenar imágenes y archivos para clientes ligeros. Tiene instalados los paquetes necesarios para el funcionamiento LTSP, así como Virtual Box para crear imágenes de sistemas operativos diferentes al del servidor. 
* El Cliente ligero: Es un dispositivo cliente que carece de disco duro, arranca desde una imagen proporcionada por el servidor a través de la red y guarda sus archivos en el mismo servidor. 
* El Cliente Pesado: Es un dispositivo cliente que posee su propio disco duro y utiliza servicios como DHCP y DNS, entre otros. 
* Otros clientes: pueden ser dispositivos como teléfonos VoIP o impresoras y, al igual que los clientes pesados, utilizan servicios selectos. 
* El Switch Gigabyte: Este dispositivo de interconexión se utiliza para conectar equipos en red, formando una red de área local (LAN), adhiriéndose al estándar Ethernet, específicamente IEEE 802.3. Es capaz de funcionar a velocidades de hasta 1000 Mbps. 
* Cable Categoría 5e: Es un cable de par trenzado, clasificado como Categoría 5, que se utiliza para implementación CDDI, según el estándar EIA/TIA 568B. Puede funcionar a velocidades de hasta 1000 Mbps.

<p align="center">
<a href="https://github.com/lazarocgc/LTSP-PI/wiki/3Doc_Estudio_Previo">Anterior</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/Doc_PI">Índice</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/5Doc_Implantaci%C3%B3n">Siguiente</a> 
</p>