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


![image](https://github.com/lazarocgc/LTSP-PI/assets/171928160/7d459d47-6db3-4e68-a013-f4aa9f9a46ac)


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
X-Windows proporciona una interfaz gráfica de usuario (GUI) para el sistema operativo Linux, similar a Windows de Microsoft. Ofrece una variedad de características, incluyendo administración de ventanas, funcionalidad de botones y menús, y capacidades gráficas que hacen de Linux una plataforma viable para aplicaciones de ingeniería y diseño. 

X-Windows se compone de dos elementos principales: el servidor X, que es responsable de mostrar visualmente los elementos en la pantalla independientemente del sistema operativo, y el administrador de ventanas, que gestiona la apariencia, creación y ubicación de las ventanas en la pantalla. Esta arquitectura cliente-servidor permite a X-Windows distribuir recursos de procesamiento de acuerdo con el paradigma de computación cliente-servidor, donde el servidor proporciona acceso al teclado, el mouse y la pantalla, mientras que las aplicaciones toman estos recursos para interactuar con los usuarios.

## Ventajas:
* Una de las ventajas clave de X-Windows es su total independencia entre el sistema operativo y el entorno gráfico.
* El sistema gráfico es más veloz

## Desventajas:
* El entorno gráfico experimenta un rendimiento más lento en comparación con otros sistemas gráficos que integran procesamiento de gráficos en el núcleo.
* Se hace un gasto innecesario de recursos, aun sin usar ninguna aplicación, y es más propensa a fallos del sistema debidos a errores en el apartado gráfico

![image](https://github.com/lazarocgc/LTSP-PI/assets/171928160/641209c2-913d-4829-bffd-726772c17690)

Las soluciones actuales mencionadas anteriormente tienen un inconveniente común, ya que requieren un sistema operativo instalado localmente para acceder a sesiones remotas en otra computadora. Por tanto, estas soluciones no son viables para un PC con especificaciones limitadas, ya que no son compatibles con los sistemas operativos modernos y, aunque lo fueran, serían demasiado lentas.

## 3.2.5 Thinstation

Thinstation es una implementación de sistema operativo Linux liviana y de código abierto que puede ejecutarse en hardware de PC estándar x86 de 32 bits. Puede arrancar directamente desde la red a través de PXE o Etherboot desde un servidor TFTP, o desde dispositivos locales como discos duros, unidades flash, unidades USB y CD/DVD. El requisito mínimo de hardware es una CPU de clase Pentium y la cantidad de RAM requerida depende del uso previsto, y suele oscilar entre 32 y 128 MB. Thinstation se diferencia del Linux Terminal Server Project (LTSP) en que es independiente del Network File System (NFS), aunque el soporte NFS también está disponible y admite servidores que no son Linux, como Microsoft Windows y Citrix, mientras que LTSP está integrado. con varias distribuciones de Linux.

## Ventajas:

* No necesita de sistema operativo instalado en disco duro local.
* Bajo costo en equipos, un cliente cuesta alrededor de 100€.
* Soporta servidores no Linux tales como Microsoft Windows y Citrix
* Facilidad de mantenimiento
* Bajo costo de energía
* Estabilidad y seguridad
* Es gratuita.

## Desventajas:

* Punto critico, si el servidor falla, falla todo.
* Solución valida únicamente para usuarios con pocas necesidades de procesamiento (p.ej. ofimática y navegación web)
* Para escalar hay que a ̃nadir servidores (o virtualizar)
* Limitaciones para audio y vídeo sincronizado
* Sobrecarga de la red

![image](https://github.com/lazarocgc/LTSP-PI/assets/171928160/29cbe8c7-2cc5-4976-86d8-59f5640d579f)

## 3.2.6 Linux Terminal Server Project (LTSP)
Son un conjunto de aplicaciones de servidor que brindan la capacidad de ejecutar Linux en computadoras de bajo rendimiento o bajo costo, lo que permite reutilizar equipos obsoletos que ya no son adecuados para su uso con sistemas operativos modernos debido a sus altos requisitos de sistema.

## Ventajas:

* No necesita de sistema operativo instalado en disco duro local.
* Bajo costo en equipos, un cliente cuesta alrededor de 100€.
* Bajo costo de energía
* La facilidad de mantenimiento es una ventaja notable de la computación en la nube, ya que los clientes experimentan menos fallas debido a los requisitos reducidos de hardware. Además, la instalación de nuevas aplicaciones se simplifica enormemente, ya que se pueden implementar fácilmente en el servidor, eliminando la necesidad de múltiples instalaciones de hardware.
* La facilidad de reemplazo de hardware es una ventaja significativa de la computación en la nube, ya que los clientes no contienen ninguna configuración o instalación de software, lo que simplifica el proceso de actualización o reemplazo de componentes de hardware.
* La implementación del LTSP es sencilla e implica instalar un servidor GNU/Linux y configurar los paquetes necesarios. El siguiente paso es conectar los clientes a la red y hacer que arranquen desde la red utilizando el protocolo PXE.
* La implementación del LTSP no se limita a ejecutar computadoras sin discos. Puede configurar una red que permita que computadoras sin discos, computadoras con discos y computadoras con Windows se conecten a través de Samba. Un servidor puede manejar todas estas funciones.
* Estabilidad y seguridad
* Es gratuita

## Desventajas:

* Punto crítico de fallo: si el servidor deja de funcionar, se pierde todo el acceso del cliente.
* El tiempo de inactividad del servidor afecta el acceso al sistema operativo y a los datos del usuario.
* Coste del servidor: Implicaciones financieras del mantenimiento del servidor.
* Mayor vulnerabilidad del sistema: un fallo del servidor podría comprometer los datos del usuario, lo que requeriría medidas de seguridad proactivas.
* Sobrecarga de la red: La red debe tener una arquitectura que admita el tráfico procedente de terminales ligeras.
* Uso exclusivo del cliente Linux: la compatibilidad está limitada a clientes basados ​​en Linux.
* Fallos heredados: Cualquier mal funcionamiento del servidor podría provocar que todos los clientes fallen.

![image](https://www.xarcom.net/blog/wp-content/uploads/2009/08/ltsp_bg.jpg)

<p align="center">
<a href="https://github.com/lazarocgc/LTSP-PI/wiki/1Doc_Introduccion">Anterior</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/Doc_PI">Índice</a> | <a href="https://github.com/lazarocgc/LTSP-PI/wiki/3Doc_Estudio_Previo">Siguiente</a> 
</p>