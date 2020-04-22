Necesitamos compilar nuestros archivos a CSS para relacionar la hoja de estilos en el archivo HTML.

# Cómo compilar Sass

Puedes comenzar a compilar utilizando la línea de comandos. Ejemplo: `sass style.scss:style.css`


En mi caso, realizo la compilación con **Gulp,** una herramienta de automatización de tareas. De esta manera, y escribiendo solo un par de palabras en la consola, se realizan una serie de tareas que compilan, minifican y/o renombran el código, generan la documentación, optimizan las imágenes, etc. Su utilización mejora nuestro flujo de trabajo, aunque necesitamos tiempo para crear el archivo de Gulp _(Gulpfile)_ con todas las funcionalidades que necesitamos. 



# Tipos de compilación:

* Simple:
`sass main.scss:main.css`

* Múltiple:
`sass main.scss:main.css main2.scss:main2.css`

* Expandida:
`sass --style=expanded main.scss:mains.css`

Esta es la compilación por defecto. El código CSS resultante será igual que en los tipos anteriores. Lo interesante es que tenemos la opción de indicar cómo queremos que sea nuestra compilación, y esto nos lleva al siguiente tipo.

* Comprimida:
`sass --style=compressed main.scss:main.css`

El resultado será un archivo CSS comprimido, donde se han suprimido espacios y saltos de línea innecesarios.
Recuerda que los comentarios realizados con `/* comentario */` no se incluirán cuando generamos este tipo de compilado. 
