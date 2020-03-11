# Variables
Elementos típicos de lenguajes de programación en los que guardamos valores para utilizarlos posteriormente. Los tipos de datos que podemos guardar en una variable son: números, cadenas, colores, booleanos, null, listas (colección de valores) y mapas (colección de valores a los que accedemos por clave).

Escritura:
`$name: Vanesa;`

Valores por defecto:
Podemos utilizar valores definidos previamente.

`$pink:#cc6699; `
`$color-border:$pink; `
`$pink: #ffffff !default;`

Además, podemos realizar operaciones con estos valores definidos. 
En el siguiente ejemplo estamos dividiendo el width por dos:

        $width: 80%; 
        
        main {
            width: $width / 2;
        }
Ejemplo de lista:

`$sizes: (30px, 50px, 80px);`

Ejemplo de mapa

`$breakpoint ("small": 576px, "medium": 768px, "large": 992);`


# Comentarios
`//` para comentarios de una línea y comentarios que no queremos que se incluyan en el fichero .css compilado.

`/* comentario */` para comentarios de más de una línea. Este tipo de comentarios se incluirán salvo en compilados comprimidos.

`/*! comentario */ `para comentarios de más de una línea. Este tipo de comentarios se incluirán en todos los compilados.

ℹ️ `///` para [documentar](https://github.com/Vanesa-R/sass/wiki/Documentar-Sass) nuestro código.


# Interpolación
Herramienta que nos permite insertar expresiones cuyo resultado, al ser evaluadas, formará parte del código CSS final.

Escritura:` #{expresión}`

Ejemplos de interpolación:

        $name: Vanesa;
        Página web desarrollada por #{$name}
        $fsize: font-size;
        #{$fsize}: 12px;
