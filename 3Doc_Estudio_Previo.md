# 3.1 Estado actual

En la actualidad existen numerosas soluciones, distintas herramientas y servicios disponibles, principalmente basados ​​en software libre, que permiten sesiones remotas en el servidor. Entre estos podemos destacar SSH, RDP, VNC, X Windows, Thinstation y LTSP.

# 3.2 Estudio de soluciones existentes
## 3.2.1 SSH

es un protocolo de administración remota que permite a los usuarios administrar y modificar sus servidores remotos a través de Internet a mediante un mecanismo de autenticación.

### Ventajas:

* Se puede instalar tanto en un cliente con o sin interfaz gráfica
* Es gratuita
* Es un protocolo seguro en el que la información esta cifrada
* Tiene muchas funciones

### Desventajas:

* Necesita de sistema operativo instalado en disco duro local
* Solo permite consola de texto
* Velocidad

## 3.2.2 Remote Desktop Protocol (RDP)
Este es un protocolo propietario desarrollado por Microsoft, que facilita la comunicación y sincronización entre un terminal cliente (visualizando la información procesada recibida del servidor) y un servidor Windows (recibiendo datos ingresados ​​por el usuario desde el terminal a través de un mouse o teclado).

El funcionamiento de este protocolo se puede describir de la siguiente manera: la información gráfica generada por el servidor se convierte a un formato RDP propietario y se transmite a través de la red al terminal del cliente. Luego, el terminal interpreta la información contenida dentro del paquete de protocolo para reconstruir la imagen que se mostrará en la pantalla del terminal del cliente.

### Ventajas:
* La principal ventaja de la conexión a escritorio remoto es la capacidad de acceder al escritorio de una computadora desde otra máquina. Esta característica facilita la transferencia de archivos o documentos de una PC a otra. 
* Seguridad
* Movilidad

### Desventajas:
* El servicio de escritorio remoto requiere suficiente energía para administrar todas las conexiones de manera efectiva, ya que se monitorean varias computadoras a través de un RDS centralizado. Por lo tanto, el RDS debe poseer la capacidad adecuada para soportar la carga funcional de múltiples sistemas informáticos.
* No es gratuito
* El servicio de escritorio remoto es una fuente importante de riesgo de inactividad del sistema. Si el servicio de escritorio remoto falla, todo el sistema corre el riesgo de colapsar.
* El rendimiento de todo el sistema también depende de la calidad de la conexión de red.

![image](https://github.com/lazarocgc/LTSP-PI/assets/171928160/c0b7a978-49ef-4563-b89f-b863ba981617)

## 3.2.3 UltraVNC

Este software, desarrollado y distribuido bajo licencia GPLv2, combina un visor (cliente) y un servidor (PC de control remoto) para establecer y gestionar conexiones remotas. Aprovecha los principios de la informática de red virtual (VNC) y el protocolo framebuffer remoto (RFB) para permitir una transferencia de archivos sencilla, mensajería basada en texto y varios métodos de autenticación, incluida la contraseña DES de 8 bits y MS Logon I y II.
### Ventajas:

* Es de código abierto y totalmente gratis
* Tiene numerosas opciones

 ### Desventajas:

* Solo sirve para sistemas Windows
* La interfaz de usuario del software está desactualizada y carece de claridad.
* Antes de establecer una conexión remota con el sistema de destino mediante UltraVNC, se deben realizar varios ajustes.
* Necesita disco duro

![image](https://github.com/lazarocgc/LTSP-PI/assets/171928160/55af921d-af3c-4254-8f08-452b84b6421e)

## 3.2.4. X Windows

