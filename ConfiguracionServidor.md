Tras completar la instalación debemos seguir los siguientes pasos para poder configurar nuestro servidorLTSP:
## 1. Configurar la red
En este caso tenemos dos opciones:

### 1.1 DHCP externo
Instalamos el servicio dhcp: apt install isc-dhcp-server

Si dnsmasq esta instalado hay que deshabilitar su servicio dhcp: <br>
` ltsp dnsmasq --proxy-dhcp=0 --real-dhcp=0 `

<p align="center">
<a href="https://github.com/lazarocgc/LTSP-PI/wiki/InstalacionServidor">Anterior</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/Doc_PI">Índice</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/ConfiguracionCliente">Siguiente</a> 
</p>
