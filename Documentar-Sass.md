# SassDoc

Sistema que permite generar de manera automática documentación en formato HTML de nuestros ficheros SCSS. Debemos tener muy presente que en un ámbito profesional, sobre todo si se trata de un gran proyecto donde trabajan muchas personas, tan importante es el momento de desarrollo como el de documentar nuestro trabajo.

## Instalación
Para trabajar con SassDoc necesitamos tener instalado:
* [Node.js](https://nodejs.org/es/download/)

Siguiendo las pautas de instalación, a su finalización entramos en nuestro cmd y comprobamos que están instalados todos los requisitos que necesitamos. Para ello lanzamos los siguientes comandos:

`node --version` devuelve v12.16.1

`npm --version`  devuelve 6.13.4

`npx --version`  devuelve 6.13.4


* SassDoc
Instalamos SassDoc con el siguiente comando:

`npm install sassdoc -g`

Nos aseguramos de que todo está correctamente con `sassdoc --version`  que actualmente devuelve 2.7.1

## Documentando nuestro código

En el archivo scss o sass documentaremos las variables, funciones, mixin… añadiendo `///` seguidas de las anotaciones.

Ejemplo:
        
            /// Definiendo colores
            /// @group color
            $red: #ff0000;

            /// @group color
            $amarillo: #d0f116;

            /// @group color
            $verde: #16d410;

            /// @group color
            $azul: #3925ee;
 
En el cmd nos situamos en el directorio donde se encuentra el archivo del proyecto, e indicaremos la ruta del archivo con `sassdoc nombrearchivo`, por ejemplo `sassdoc main.scss`

En la carpeta donde se encuentra el proyecto se habrá generado una nueva carpeta denominada sassdoc, donde encontraremos un documento HTML. Abrimos el archivo index.html y accedemos a la documentación generada del proyecto.

![](https://github.com/Vanesa-R/sass/blob/master/documentar_SassDoc.png)