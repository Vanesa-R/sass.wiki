Sass permite dos sintaxis:

## SCSS
Los archivos creados con esta sintaxis utilizan la extensión `.scss`.
Es similar a CSS, manteniendo el uso de signos como las llaves y los punto y coma.

Ejemplo:
```scss
nav {
  ul {
    list-style: none;
  }

  li { 
    display: inline-block;
  }

  a {
    padding-right: 15px;
    text-decoration: none;
    color: #84CAE7;
  }
}
```
## SASS

Los archivos creados con esta sintaxis utilizan la extensión `.sass`. Desaparecen llaves y puntos y coma. Es muy importante tener adquirida la buena práctica de tabular de manera correcta todo nuestro código. Será esencial para el anidamiento de selectores.

```sass
nav
  ul
    list-style: none

  li 
    display: inline-block

  a
    padding-right: 15px
    text-decoration: none
    color: #84CAE7
```

Mi recomendación es que, utilices una u otra, instales en tu editor de código plugins que te faciliten su escritura, y te avisen cuando estás cometiendo un error (por ejemplo, si estás en una extensión `.sass` y utilizas un `;` te lo mostrará en rojo):

```sass
  a 
    padding-right: 15px;
    text-decoration: none;
    color: #84CAE7;
  
```