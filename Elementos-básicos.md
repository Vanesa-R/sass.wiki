# Variables
Elementos típicos de lenguajes de programación en los que guardamos valores para utilizarlos posteriormente. Los tipos de datos que podemos guardar en una variable son: números, cadenas de texto, colores, booleanos, null, listas y mapas.

**Escritura:**
```scss 
$name:Vanesa;
```

Podemos utilizar **valores definidos previamente**:
```scss 
$pink: #cc6699; 

$color-border: $pink; 

$pink: #ffffff !default;
```



Además, podemos realizar **operaciones** con estos valores definidos. 
En el siguiente ejemplo estamos dividiendo el width entre dos:
```scss
$width: 80%;

main {
   width: $width / 2;
}
```
Ejemplo de lista:

```scss
$sizes: (30px, 50px, 80px);
```

Ejemplo de mapa:

```scss 
$breakpoint: ("small": 576px, "medium": 768px, "large": 992px);
```


# Comentarios
`//` para comentarios de una línea y comentarios que no queremos que se incluyan en el fichero .css compilado.

`/* comentario */` para comentarios de más de una línea. Este tipo de comentarios se incluirán salvo en compilados comprimidos.

`/*! comentario */ `para comentarios de más de una línea. Este tipo de comentarios se incluirán en todos los compilados.

ℹ️ `///` para [documentar](https://github.com/Vanesa-R/sass/wiki/Documentar-Sass) nuestro código.


# Interpolación
Nos permite insertar expresiones cuyo resultado, al ser evaluadas, formarán parte del código CSS final.

**Escritura:**
```scss 
#{expresión}
```

Ejemplos de interpolación:
```scss
$name: Vanesa;
Página web desarrollada por #{$name}
$fsize: font-size;
#{$fsize}: 12px;
```