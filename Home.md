Welcome to the Operating-Systems-UNAL-20191 wiki!

La exposición que le correspondió a mi equipo fue sobre el sistema operativo Fedora!


# Fedora

##  Historia

El nombre de Fedora deriva de Fedora Linux, un proyecto voluntario que proporcionó software adicional para la distribución de Red Hat Linux, y del característico sombrero de fedora utilizado en el logotipo "Shadowman" de Red Hat. Warren Togami comenzó Fedora Linux en 2002 como un proyecto de licenciatura en la Universidad de Hawaii, con la intención de proporcionar un repositorio único para paquetes de software de terceros bien probados, de modo que el software no Red Hat fuera más fácil de encontrar, desarrollar y usar. La clave de Fedora Linux y Red Hat Linux fue que el desarrollo del repositorio de Fedora sería en colaboración con la comunidad global de voluntarios. Fedora Linux fue finalmente absorbido por el Proyecto Fedora, llevando consigo este enfoque de colaboración.

Fedora Linux fue lanzado en 2003, cuando Red Hat Linux fue descontinuado. Red Hat Enterprise Linux iba a ser la única distribución Linux con soporte oficial de Red Hat, mientras que Fedora iba a ser una distribución comunitaria. Red Hat Enterprise Linux ramifica sus versiones a partir de versiones de Fedora.

Antes de Fedora 7, Fedora se llamaba Fedora Core por el nombre de uno de los dos principales repositorios de software - Core y Extras. Fedora Core contenía todos los paquetes base requeridos por el sistema operativo, así como otros paquetes que se distribuían junto con el CD/DVD de instalación, y que sólo los desarrolladores de Red Hat podían mantener. Fedora Extras, el repositorio secundario que se había incluido desde Fedora Core 3, se mantenía en la comunidad y no se distribuía junto con los CD/DVD de instalación. Con la liberación de Fedora 7, se eliminó la distinción entre Fedora Core y Fedora Extras.

Desde el lanzamiento de Fedora 21, como un esfuerzo para modularizar la distribución de Fedora y hacer el desarrollo más ágil, tres versiones diferentes están disponibles: Workstation, centrada en el ordenador personal, Server y Atomic para servidores, siendo Atomic la versión destinada al cloud computing.

Fedora es una marca comercial de Red Hat, Inc. La solicitud de marca registrada de Red Hat para el nombre "Fedora" fue impugnada por la Universidad de Cornell y la Biblioteca de la Universidad de Virginia, creadores del software de gestión de repositorios digitales no relacionado con Fedora Commons. Se resolvió el problema y las partes llegaron a un acuerdo de coexistencia en el que se establecía que el proyecto Cornell-UVA podía utilizar el nombre cuando se asociaba claramente con software de código abierto para sistemas de repositorio de objetos digitales y que Red Hat podía utilizar el nombre cuando se asociaba claramente con sistemas operativos informáticos de código abierto.

Fedora es un verdadero innovador. Fue la primera distribución importante en utilizar Wayland como protocolo de servidor de pantalla predeterminado. También fue el primero en usar systemd como sistema de inicio predeterminado.

## Requisitos para la instalación

* Procesador de al menos 1GHz (preferiblemente 2 GHz)
* 2 GB de memoria RAM
* 15 GB de memoria en disco
* Una unidad extraible y booteable (USB o DVD)

## Proceso de instalación (vBox)

Primero se deberá descargar el archivo ISO que contiene la imagen de la distribución. Esto puede hacerse en [la página oficial del proyecto](https://getfedora.org/).

![Página de descarga](captures/getfedora.png)

Se crea una maquina virtual en Virtual Box, capaz de soportar el sistema, y se asocia con el ISO que hemos descargado. Al iniciar la maquina podremos ver una pantalla como la siguiente:

![](captures/install-fedora-30-11.png)

Elegimos la primera opción. Esto nos llevará al escritorio. En el menú de actividades podremos seleccionar "Instalar Fedora en este disco duro". Daremos nuestra confirmación en una pantalla como la siguiente:

![](captures/install-fedora-30-12.png)

Podremos escoger el idioma con el que se desarrollará la instalación y se configurará el sistema:

![](captures/install-fedora-30-13.png)

Seremos recibidos por la siguiente ventana, en la que podemos comprobar la fecha y hora, idioma para el layout del teclado y el destino en disco de la instalación. Tendremos que especificar este último aspecto de manera explicita antes de continuar.

![](captures/install-fedora-30-14.png)

En la siguiente ventana podemos seleccionar la forma en la que las particiones del sistemas serán ubicadas. Al ser una instalación para Virtual Box, podemos seleccionar la opción de "Configuración Automatica".

![](captures/install-fedora-30-15.png)

De esta manera se puede ver que se ha activado la opción para iniciar la instalación ahora que se ha seleccionado el destino:

![](captures/install-fedora-30-16.png)

El instalador empezará a realizar su tarea, lo que se verá de la siguiente manera:

![](captures/install-fedora-30-17.png)

Al finalizar la instalación podemos proceder a crear nuestro usuario en el computador. El mismo le dará el nombre al directorio /home/ y no podrá ser cambiado

![](captures/install-fedora-30-18.png)

Luego podremos seleccionar nuestra contaseña.

![](captures/install-fedora-30-19.png)

Y así finaliza la instalación del SO en una maquina virtual:

![](captures/install-fedora-30-20.png)

## Fortalezas

La actualización del kernel de Fedora es más frecuente (2 veces al año), por lo que usted obtiene la última tecnología con la que trabajar. El entorno de escritorio Fedora GNOME es súper fácil de navegar y cada vez se mantiene una nueva versión de fedora con una versión de gnome, GNOME está desarrollado como parte del Proyecto GNU, por lo que puede resultar atractivo para aquellos que quieran llamar al sistema operativo Linux GNU/Linux.. 
Los lanzamientos recientes de Fedora son sólidos.
La mayoría de las nuevas características aterrizan allí primero, y luego se abren camino hacia otras distribuciones. 
Desarrollado, en parte, y respaldado por las grandes corporaciones (Red Hat)
Es la voluntad de la comunidad de asumir riesgos en nuevas funciones, fallar rápidamente si es necesario y seguir adelante. 
Es decir, un software mínimamente parcheado, esto quiere decir que no tiene montones de parches que cambien completamente cómo se configuran o comportan las cosas.

Es un desarrollador impulsado por lo que me refiero a los desarrolladores de GNOME, los desarrolladores de systemd, los desarrolladores del núcleo, los <insertar muchas partes importantes de la pila>, son más propensos a ser usuarios de Fedora y contribuyentes que otras distribuciones. Esto hace que a menudo sea el primero en desplegar nueva tecnología (para bien y para mal) y también tiende a tener un tiempo de respuesta rápido en arreglos importantes.
Grandes repositorios. Los repositorios oficiales de Fedora son grandes, con más paquetes proporcionados por Coprs y en menor medida por openSUSE Build Service (OBS). Sus repositorios, si se incluyen los no oficiales, creo que están entre Debian y openSUSE en tamaño.
Herramientas gráficas bastante buenas para la gestión de paquetes y la instalación de sistemas. La mayoría de los usuarios probablemente no tendrán que usar la línea de comandos si no lo desean.
DNF, su gestor de paquetes por defecto, tiene una sintaxis de línea de comandos bastante intuitiva. DNF es un front-end para el gestor de paquetes RPM, lo que hace es resolver dependencias, gestionar repositorios y esencialmente automatizar cosas para usted.

## Debilidades 


- ppa en todas partes, ni un rpm para instalar. La mayoría de los dispositivos pequeños tienen un ppa, pero no todos tienen rpms.
- Puede que tengas que compilar cosas de la fuente más a menudo
- Viniendo de una instalación de Ubuntu odiarás las opciones de administración de repositorios que te ofrece yum.
- Añadir o quitar un repo desconocido es pan comido en Ubuntu gracias a la aplicación de fuentes de software, aquí no hay tanta suerte.
- Dependencia de repos de terceros como la fusión de rpm para obtener incluso el software básico ( Skype, flash, etc.)
- Las fuentes parecen más feas
- Algunas aplicaciones / applets / indicadores que están escritos para los paneles de Unity tienen dificultades para ajustarse a gnome 3
- El DNF es bastante lento. La instalación de paquetes, junto con la eliminación y actualización de los mismos tiende a llevar un tiempo.
- Los modelos de liberación fija no son atractivos para todos. Especialmente porque las nuevas versiones se hacen cada 6 meses, lo que es bastante frecuente para las actualizaciones de distribución. Durante una parte bastante larga (un par de horas más o menos) del proceso de actualización Fedora es inutilizable.
- SELinux puede hacer que el chrootin' en Fedora (es decir, arrancar otra distribución, montar los sistemas de ficheros y hacer chroot en Fedora) para hacer mantenimiento o recuperar sea una molestia, ya que o bien tienes que deshabilitar SELinux o hacer una tediosa reetiqueta del sistema de ficheros al arrancar cuando intentes arrancar Fedora de nuevo.

## Historial de versiones

![](https://i.imgur.com/NAaFthy.png)


## Estructura

* Ultima versión de Fedora: 30
* Versión de kernel: 5
* Version del gestor de paquetes: 3.32

Ultima version de Red hat antes de Dividirse:

![](https://i.imgur.com/N7Fl4Fo.png)

## Gestor de paquetes

DNF o dandified yum es el gestor de paquetes de Fedora. Se caracteriza por ser un gestor que usa el formato RPM, en contraste con el formato dpkg usado por Debian y sus derivados como Ubuntu. La última versión estable de DNF a la fecha es la 4.0.9.1. Ha sido el gestor de packetes por defecto en Fedora desde la versión 22 de la distribución, reeplazando a yum.

DNF tiene las capacidades usuales de un gestor de paquetes, tales como instalación, remoción y actualización de software, en forma de paquetes en el formato RPM. También permite la configuaración de actualizaciones automáticas, las actualizaciones conjuntas en varias maquinas, permite instalar o remover soporte para diferentes lenguajes (naturales) y expone una API para el lenguaje de programación Python.
