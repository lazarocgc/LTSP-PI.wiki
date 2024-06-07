# 6.1. Herramientas hardware
Es esencial tener en cuenta los distintos requisitos de hardware de los dispositivos, con especial atención al servidor y la conexión entre los clientes y el servidor. La conectividad de alta calidad es necesaria ya que los clientes no almacenan información localmente, sino que dependen completamente del servidor para el almacenamiento y la recuperación de datos.

## Conexión del servidor con los clientes
### Tipo de conexión

Necesitaremos un switch para conectar el servidor con los clientes, no es recomendable usar hub debido a que todos los paquetes enviados son vistos por toda la LAN, ralentizando el trafico innecesariamente. Sin embargo, un switch, administrado o no administrado, mantiene un registro de las direcciones MAC de todos los dispositivos conectados a él. Con esta información, un conmutador puede identificar qué sistema se encuentra en qué puerto. Entonces, cuando se recibe una trama, sabe exactamente a qué puerto enviarla, sin aumentar significativamente los tiempos de respuesta de la red. A diferencia de un hub, un switch de 10/100 Mbps asignará un total de 10/100 Mbps a cada uno de sus puertos. Entonces, independientemente de la cantidad de PC que transmitan, los usuarios siempre tendrán acceso a la cantidad máxima de ancho de banda.

### Velocidad de conexión

En un entorno donde todos los clientes y servidores están equipados con tarjetas Gigabit Ethernet y el switch tiene todos los puertos Gigabit, así como cables Ethernet con clasificación Gigabit y conectores RJ45, no debería haber problemas con el control del ancho de banda y el ancho de banda disponible debería ser suficiente para implementaciones LTSP pequeñas y medianas. Sin embargo, en configuraciones más grandes con muchos clientes, se recomienda utilizar equipos de 10 gigabits. 

* Es importante tener en cuenta que el uso de hardware heredado requiere una cuidadosa atención a ciertos detalles. Si bien un concentrador no es adecuado para LTSP, es necesario un conmutador que debe tener al menos un puerto gigabit para la conexión del servidor. 
* Los cables Ethernet y los conectores RJ45 deben tener capacidad para 100 Mbps, excepto la conexión del dispositivo gigabit al conmutador, que debe ser compatible con gigabit. 
* Todos los clientes pueden quedarse sin discos duros.

## Requerimientos para los equipos

### Servidor

* Memoria RAM: 2000MB + 300MB * "Nº Clientes ligeros" = XXXX MB

* Procesador: Core 2 Duo o Core 2 Quad (también funciona con CPUs más simples pero con menor rendimiento).

* Disco: Se recomienda 50 GB + 20 GB * cliente ligero y el uso de discos SSD

* Red: 2 tarjetas de red a Gigabit (mínimo).

### Cliente

* Memoria RAM: Depende de la distribución que elijamos, los requisitos son los de la propia distribución

* Procesador: Depende de la distribución

* Disco: No necesita de disco para funcionar

* Red: Tarjeta de red Fast Ethernet con soporte PXE, recomendable tarjeta Gigabit.

# 6.2. Herramientas software

Para instalar LTSP con éxito, es esencial utilizar un medio de instalación del sistema operativo en forma de archivo ".iso", diseñado específicamente para un entorno de "escritorio", en lugar de una instalación de "servidor". Todos los entornos de escritorio, incluidos MATE y GNOME, se prueban y admiten exhaustivamente. Además, cualquier distribución basada en paquetes ".deb" que utilice systemd debería funcionar correctamente, incluidos Ubuntu 16.04 y Debian Jessie y versiones posteriores. Es importante asegurarse de que estén instalados los siguientes paquetes:

* ltsp: contiene el código LTSP, es común tanto para servidores LTSP como para clientes LTSP.
* ltsp-binaries: contiene binarios iPXE y memtest.
* dnsmasq: proporciona TFTP y, opcionalmente (proxy), servicios DHCP y DNS. Las posibles alternativas son isc-dhcp-server y tftpd-hpa, pero solo dnsmasq puede hacer proxyDHCP, por lo que es el valor predeterminado recomendado.
* nfs-kernel-server: exporta la imagen del disco del cliente virtual a través de NFS.
* openssh-server: permite a los clientes autenticarse y acceder a / home a través de SSHFS.
* ethtool, net-tools: permiten deshabilitar el control de flujo de Ethernet, para mejorar la velocidad de la LAN cuando el servidor es gigabit y algunos clientes son 100 Mbps.
* epoptes : opcional; permite la supervisión y el control remoto del cliente; el comando gpasswd permite al administrador del sistema ejecutar epoptes.

### Proxmox

Proxmox VE (Virtual Environment) es una plataforma de virtualización de código abierto que permite la gestión de máquinas virtuales y contenedores. A continuación, se detalla cómo Proxmox VE ofrece características similares y adicionales en comparación con VirtualBox:

Proxmox VE es una solución de virtualización que utilizaremos para crear servidores, imágenes y clientes. Incluye una serie de herramientas y características avanzadas que facilitan la administración y optimización de entornos virtuales. Estas herramientas permiten una interacción eficiente con el hardware y con los sistemas operativos invitados.

Algunas de las características más destacadas de Proxmox VE son:

* Soporte para KVM y LXC:
   - Proxmox VE permite la creación y gestión tanto de máquinas virtuales (utilizando KVM) como de contenedores (utilizando LXC), ofreciendo una gran flexibilidad en la elección de la tecnología de virtualización adecuada para cada caso.

* Interfaz Web Intuitiva:
   - Proxmox VE cuenta con una interfaz web poderosa y fácil de usar que permite la administración centralizada de todas las máquinas virtuales y contenedores desde cualquier dispositivo con acceso a la red.

* Gestión de Almacenamiento:
   - Soporte para una amplia variedad de sistemas de almacenamiento, incluyendo LVM, ZFS, Ceph, y más. Esto permite una gestión eficiente y flexible del almacenamiento.

* Alta Disponibilidad (HA):
   - Proxmox VE soporta configuraciones de alta disponibilidad, lo que asegura que las máquinas virtuales y contenedores continúen funcionando en caso de fallo del hardware.

* Migración en Vivo:
   - Permite la migración en vivo de máquinas virtuales de un nodo a otro sin interrupciones, lo que es crucial para el mantenimiento y la optimización de recursos.

* Backup y Restauración:
   - Proporciona herramientas integradas para realizar copias de seguridad y restaurar máquinas virtuales y contenedores, asegurando la integridad y disponibilidad de los datos.

* Redes Definidas por Software (SDN):
   - Ofrece opciones avanzadas de networking, incluyendo la posibilidad de crear redes virtuales y gestionar configuraciones de red complejas.

* Soporte para Dispositivos USB:
   - Similar a VirtualBox, Proxmox VE también soporta la integración de dispositivos USB dentro de las máquinas virtuales.

* Agrupación y Clonación de Máquinas:
   - Permite agrupar máquinas virtuales en clústeres para una mejor organización y gestión. Además, ofrece funciones de clonación para replicar rápidamente configuraciones de máquinas virtuales.

* Panel de Control Remoto:
    - Proxmox VE incluye un visor de consola basado en VNC y SPICE, permitiendo el control remoto de las máquinas virtuales desde cualquier dispositivo con acceso a la red.

* Compatibilidad con Hardware Diverso:
    - Ofrece soporte para una amplia variedad de hardware, asegurando la compatibilidad y optimización del rendimiento en distintos entornos.

Proxmox VE se destaca por ser una solución robusta y escalable para la virtualización en entornos empresariales, ofreciendo una gran variedad de herramientas y características avanzadas para la administración eficiente de recursos virtuales.

![](https://perfectmediaserver.com/images/tech-stack/proxmox-ui-8.png)

# 6.3. Personal

El personal para la realización del proyecto lo forman Lázaro Cardenete García-Creus y Gema Gómez Salmerón.

# 6.4. Presupuesto

No hay presupuesto para este proyecto ya que utilizamos herramientas de software de código abierto.

<p align="center">
<a href="https://github.com/lazarocgc/LTSP-PI/wiki/5Doc_Implantación">Anterior</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/Doc_PI">Índice</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/7Doc_Conclusiones">Siguiente</a> 
</p>