Nos van a permitir desarrollar CSS de manera más óptima, organizada y reutilizable.

### @if / @else
Ejemplos:
```scss
        @mixin condicion ($color){
            background: ($color);
            @if $color == white {
                color: black;
            } @else if $color == black {
                color: white;
            } @else {
                color: grey;
        }
    
        .seccion {
            @include condicion (white) 
        }
```
```scss
        $light-theme: false;
        $dark-theme: true;
        
        nav  { 
            @if light-theme == true {
                background-color: white;
                color: black;
            } @else if $dark-theme {
                background-color: black;
                color: white;
            } @else { 
                background-color: #aaa;
                color: grey;
            }
        }
```

### @while
Ejemplo:
```scss
        $row: 1;   
        $color-list: #ff0000, #16d410, #d0f116, #3925ee;

        @while $row < 5 { 
        td:nth-child(#{$row}){
            color: #ccc;
        }
        $row: $row +1;
        }
```

### @for
Ejemplo:
```scss
        $row: 1;
        $color-list: #ff0000, #16d410, #d0f116, #3925ee;

        @for $i from 1 through 4 {
            td:nth-child(#{$row}){
                color: #ccc;
            }
        }
```

### @each
Utilizado para recorrer listas y mapas. Ejemplo:
```scss
        $user-list: Laura, María, Rosa;

        @each $u in $user-list { 
            .profile.#{$u} }
            background: image-url("img/#{$u}.png") no repeat;
            }
        }
```

### Funciones
Ejemplo:
```scss
        @function width-col($cols, $total){ 
            @return porcentaje($col/$total);
        }
            
        .aside {
            width: width-col(2, 10); 
        }
```
        