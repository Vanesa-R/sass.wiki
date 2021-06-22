En la página oficial encontramos una pestaña dedicada a la [instalación](https://sass-lang.com/install) del preprocesador. Hay varias formas de utilizar Sass: desde una aplicación (como Koala) o desde la línea de comandos.

En mi caso, elegí la línea de comandos. En este caso encontramos distintas opciones para su instalación. He probado tanto Chocolatey como Node.js. Puesto que más adelante utilizaré Node.js para documentar, voy a centrar mi explicación en este entorno.

Nescesitamos tener instalado:

* Node.js

Siguiendo las pautas de instalación, a su finalización entramos en nuestro cmd y comprobamos que están instalados todos los requisitos que necesitamos. Para ello lanzamos los siguientes comandos:

`node --version`  Devuelve v14.17.1

`npm --version`  Devuelve 6.14.13

`npx --version`  Devuelve 6.14.13


* Instalamos Sass con el siguiente comando:

`npm install -g sass`

Nos aseguramos de que todo está correctamente instalado con `sass --version` que actualmente devuelve 1.35.1