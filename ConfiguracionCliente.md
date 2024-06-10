Los clientes no necesitan configuración, solo tenemos que establecer en la BIOS el arranque por red.

Para esto accedemos a la BIOS e indicamos en el boot que arranque mediante la tarjeta de red mediante el comando autoboot.

![autoboot](https://github.com/lazarocgc/LTSP-PI/assets/171928160/0fe4be7d-c436-4bf6-b2ea-1cdfee8e4127)

Ahora al reiniciar el equipo nos aparecerá el menú de LTSP para que seleccionemos la imagen.

![boot](https://github.com/lazarocgc/LTSP-PI/assets/171928160/9dc93c61-4b07-41a7-ae03-6a73cab07057)

El cliente coge la imagen mediante el protocolo PXE: El firmware del cliente trata de encontrar un servicio de redirección PXE en la red para recabar información sobre los servidores de arranque PXE disponibles. Tras analizar la respuesta, el firmware solicitará al servidor de arranque apropiado el file path de un network bootstrap program (NBP), lo descargará en la memoria RAM del computador mediante TFTP, probablemente lo verificará, y finalmente lo ejecutará. Si se utiliza un único NBP para todos los clientes PXE se puede especificar mediante BOOTP sin necesidad de un proxy DHCP, pero aún será necesario un servidor TFTP.

<p align="center">
<a href="https://github.com/lazarocgc/LTSP-PI/wiki/ConfiguracionServidor">Anterior</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/Doc_PI">Índice</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/OperatoriaCliente">Siguiente</a> 
</p>
