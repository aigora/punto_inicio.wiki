Primero lo que debéis, recordar es que en el repositorio tiene que haber:
* Un único archivo `.c` . Este archivo se ha tenido que ir actualizando vía GitHub Desktop, ya que puede ser motivo de evaluación los _commits_ realizados. No solo la cantidad y calidad de los mismos, sino también la participación activa de todos los componentes del grupo. 
* Un archivo `README.md`con la propuesta inicial del trabajo.
* Librerías externas utilizadas en caso de los trabajos con ARDUINO.
* Un archivo `.gitignore` y un `LICENSE`, archivos que se incluyen por defecto cuando se creó el repositorio con GitHub ClassRoom.

Además, debéis incluir una **Wiki** donde expliquéis los resultados que habéis obtenido, el código que habéis utilizado y el porqué, así como otros puntos interesantes de vuestro trabajo. **¿Qué es una Wiki?¿Dónde encuentro la Wiki de mi repositorio?**

* Una Wiki es una página de Internet donde múltiples usuarios pueden editar el contenido de la misma de manera rápida y sencilla.
* Puedes acceder a la Wiki de cualquier repositorio desde las pestañas superiores de la página.

![](https://github.com/aigora/punto_inicio/blob/master/images/Lugar_Wiki.png)

¿Qué tenéis que exponer en la Wiki de vuestro repositorio?
--
Igual que el informe de otros trabajos se debe presentar en formato PDF o con una presentación estilo PowerPoint, en el trabajo de Informática deberéis exponer lo que habéis desarrollado en la Wiki, de la misma forma que nosotros os ponemos las páginas explicativas. Por ello deberá contener,
* Explicación del contenido del trabajo y sus objetivos iniciales, así como una comparación con el resultado final.
* Explicación sobre las funciones implementadas, sus prototipos y el porqué de la segmentación. Se podrán poner de manera ilustrativa comentarios del código como veremos más adelante.
* Explicación de los ficheros utilizados, su utilidad, y el acceso a los datos que contienen.
* Funcionalidades implementadas, apoyándoos en imágenes de la salida por consola y una breve explicación de las mismas.
* Todo lo que se os ocurra para poder vender vuestro trabajo lo mejor posible (Ejemplo: Vídeo de una traza de ejecución)

Subir contenido a la Wiki y dar formato al texto
--
* La Wiki debe editarse siempre desde la Web porque no es un archivo portable. 
* Sigue los criterios para dar formato _MarkDown_. Podéis ver un resumen de los aspectos fundamentales del estilo en esta página de la Wiki del _Punto_inicio_ : [Markdown](https://github.com/aigora/punto_inicio/wiki/ANEXO:-C%C3%B3mo-dar-formato-al-texto-del-archivo-README.md.-Markdown)
A continuación expondremos los puntos extra básicos que podéis necesitar para la Wiki de vuestro trabajo.
### Incluir imágenes
Para poder poner imágenes en vuestra Wiki debéis en primer lugar subir las fotos a una carpeta llamada _Images_ que crearéis en el repositorio. Después simplemente se hace referencia a la ubicación del archivo en GitHub con su _link_ y el siguiente formato:
````
![](https://github.com/aigora/punto_inicio/blob/master/images/Ejemplo_Wiki.png)
````
Y el resultado es,

 ![](https://github.com/aigora/punto_inicio/blob/master/images/Ejemplo_Wiki.png)

El _link_ que debéis introducir es el que se obtiene al pinchar sobre la imagen de la carpeta _Images_ en GitHub. Es decir,

![](https://github.com/aigora/punto_inicio/blob/master/images/Link_Imagen.png)

### Incluir fragmentos de código 
Es importante que si incluis fragmentos del código para explicarlo o exponerlo quede diferenciado del resto del texto. Para ello,
* Si vais a introducir una linea de código dentro del texto, por ejemplo,

"A la función `void Perfil(cliente)` se le pasa como argumento una estructura que contiene los datos del cliente para mostrarlos por pantalla"

Debéis poner la línea de código entre comillas invertidas (o acentos graves) y conseguiréis un resultado como el de la oración anterior:
````
`void Perfil(cliente)`
````
Si en vez de una línea dentro del código queréis poner un bloque de código, el formato es el siguiente:
* Debéis poner tres

