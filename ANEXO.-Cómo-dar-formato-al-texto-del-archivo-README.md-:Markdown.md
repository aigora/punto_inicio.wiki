Markdown
--
Markdown es una sintaxis que nos permite dar formato a archivos de texto plano, como puede ser en nuestro caso el `README.md`. 
Se trata de una serie de convenciones para conseguir en estos archivos crear listas, texto en negrita, texto en cursiva, incluir imágenes o _links_ con total facilidad.
A continuación, se expondrá la forma de dar formato a elementos básicos que darán un resultado mucho más estético a nuestro texto.

### Negrita y cursiva
- Para poner un texto en cursiva se debe poner un guión bajo `_` a cada lado del texto a resaltar. 

Escribiendo `_ejemplo_` obtienes _ejemplo_
- Para resaltar un texto en negrita se deben poner dos asteriscos `**` a cada lado del texto a resaltar.

Escribiendo `**ejemplo**` obtienes **ejemplo**

### Encabezados y títulos
- Para cambiar el formato de una frase que queramos poner como título se debe poner al principio de línea tantas almohadillas como tenga el grado del título a realizar. Así, el primer título tendrá solo una, el primer subapartado tendrá dos y así sucesivamente.
Escribiendo `##### Título`  o  `### Título` se obtiene:
> ##### Título
> ### Título

### Listas 
- Para poder poner enumeraciones se utiliza el guión o el asterisco:
Escribiendo:
```
- Ítem 1
- Ítem 2
- Ítem 3
```
obtenemos
- Ítem 1
- Ítem 2
- Ítem 3

Si se quieren hacer enumeraciones jerárquicas debes emplear cuatro espacios adicionales respecto del margen:
Escribiendo:
```
* Lista1  
    * Lista2  
        * Lista3
```
obtenemos:
* Lista1
    * Lista2
        * Lista3

- En las listas numeradas, simplemente se debe poner el número con un punto seguido de un espacio y el texto. Escribiendo 
```
1. Ejemplo1  
2. Ejemplo2
``` 
se obtiene una lista ordenada:
1. Ejemplo1 
2. Ejemplo2

### Links
- Para poner un _link_ oculto, y que aparezca un texto resaltado donde poder acceder, se debe poner entre corchetes el texto y seguido, sin espacios, y entre paréntesis el _link_.

Escribiendo `[Ejemplo] (https://www.google.com/)` se obtiene [Ejemplo](https://www.google.com/).

Este es sólo un resumen de los puntos básicos que podríais necesitar. Para más información podéis consultar la guía que GitHub ofrece sobre MarkDown: [Guía Markdown](https://guides.github.com/features/mastering-markdown/#syntax)









 