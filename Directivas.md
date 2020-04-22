# Directivas
### @import
Podemos (y es además una buena práctica) dividir el código en diversos archivos .scss, por ejemplo uno con las variables utilizadas en nuestro código, los mixin, etcétera.
Para ello lo guardamos como `nombrearchivo.scss` y  lo importamos a nuestro archivo principal con
`@import _nombrearchivo;`


### @mixin
Nos ayudan a reutilizar código. Ejemplo de código CSS:
```css
        .parrafo1 {
            font-size: 14px;
            color: #84CAE7;
            margin-left: 10px;
            }     
        .parrafo2 {
            font-size: 14px;
            color: #84CAE7;
            margin-left: 10px;     
        }
```

Todo este código podemos simplificarlo utilizando @mixin:
```scss
        @mixin parrafo {
            font-size: 14px;
            color: #84CAE7;
            margin-left: 10px;
        }     
        .parrafo1 {
            @include parrafo;  
        }
        .parrafo2 {
            @include parrafo;  
        }
```
Pueden utilizarse mixin anidados:
```scss
        @mixin centrar {
            margin: 20px auto;
        }
        @mixin formato { 
            width: 80%;
            @include centrar;
        }
```

Además, podemos utilizar parámetros:
```scss
        @mixin parrafo ($fsize){
            font-size: $fsize;
            color: #84CAE7;
            margin-left: 10px;
        }      
        .parrafo1 {
            @include parrafo (14px);  
        }
        .parrafo2 {
            @include parrafo (12px);  
        }
```

Son muy útiles para códigos que se hacen más extensos debido a sus propiedades (esto es, cuando queremos asegurarnos que nuestro diseño es interpretado en todos los navegadores). Ejemplo:
```scss
        @mixin radius {
            border-radius: 0.5em;
            -webkit-border-radius: 0.5em;
            -moz-border-radius: 0.5em;
        }
```

### @extend
Extender selectores a partir de otros selectores que ya están definidos. Por ejemplo, si tenemos varias secciones similares («alerta», «error», «aceptar») podemos reutilizar el código creado para el primer selector («alerta») para los demás, añadiendo las propiedades necesarias que sean exclusivas en este caso modificando el color de fondo:
```scss
        $alert: #ff0000;
        $warning: rgb(208, 241, 22);
        $accepted: #16d410;
        
        .alerta {
            padding: 2em;
            margin: 2em;
            text-transform: uppercase;
            text-align: center;
            color: #fff;
            background: $alert;
            @include
        }
        .error {
            @extend .alerta;
            background: $warning;
        }
        .aceptar {
            @extend .alerta;
            background: $accepted;
        }
```

### @at-root
Su utilización hace que todas las reglas que contenga se generen en la raíz de la hoja de estilos en lugar de anidarse en sus selectores. Se usan frecuentemente para anidaciones avanzadas.

Ejemplo:
```scss
        .error {
            color: white;
            @at-root #{&}.a{ 
                text-decoration: none;
            }
        }
```

### @error / @warn / @debug
Muestran mensajes informativos y valores de variables, funciones… durante el proceso de compilación del CSS. Se utilizan sobre todo para depurar el código y saber dónde están los errores.
