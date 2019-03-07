# Cómo usar Github Desktop
[Descargar Aquí](https://desktop.github.com/)
> si no habéis seguido la guía de cómo manejar github desde web, se recomienda que accedáis a ella desde [este link](https://github.com/aigora/punto_inicio/wiki/C%C3%B3mo-comenzar-con-el-trabajo-en-grupo-en-GitHub)

Una vez os hayáis descargado Github Desktop, abridlo y os váis a encontrar una Ventana de éste tipo.

![](https://github.com/aigora/punto_inicio/blob/master/images/Let's%20get%20started!.png)

Una vez habéis accedido allí, clickad sobre el recuadro rojo.
Ahora, debéis logearos usando vuestra cuenta de GitHub. Para ello, clickad en Sign In e introducid vuestro email (el institucional) y vuestra contraseña. Una vez os lo acepte, podéis ver un listado de los repositorios que os podéis clonar:

![](https://github.com/aigora/punto_inicio/blob/master/images/Let's%20Signed%20In.png)

Seleccionad el que queráis y os aparecerá una barra azul para clonarlo. Aceptad y se os abrirá una ventana para poder seleccionarlo desde un repositorio vuestro o desde Aigora. 

Seleccionar el que queráis, pero recordad que abajo podéis seleccionar la "ruta" de donde queréis guardarlo (por ejemplo C:\Users\MiNombre\Docs\Github) Allí tendréis alojada vuestra información local, así que tenedlo en cuenta.

``` En caso de que no os encuentre ningún repositorio podéis acceder a la pestaña de url y pegar allí la url de vuestro repo desde el navegador web ``` 

Una vez clonado, lo primero que tenéis que tener hacer es familiarizaros con el menú de Github Desktop. 

![](https://github.com/aigora/punto_inicio/blob/06444e1e874197ace238128ecf92265b45a504ed/images/Menu%20Desktop.png)

- Arriba a la izquierda en verde, tenéis la pestaña de repos. Desde aquí podéis seleccionar el repo en el que estéis trabajando, en caso de tener varios, y filtrarlos si hacéis click sobre ella.

- Debajo de esta pestaña tenéis dos con nombre **Changes** y **History**. Changes sirve para ver los cambios efectuados en el repositorio local desde Desktop desde la ventana principal de Desktop (en amarillo), y la seleccionáis, más abajo en rojo está la pestaña de commit (entraremos en detalle más adelante) 
Como véis, pone 0 changed files porque de momento no se ha cambiado nada en local, pero irá registrando los cambios para poder visualizarlos bien. 

- La otra pestaña es **History**. En ella váis a encontrar todos los commits efectuados en el repositorio. Esto os va a servir para ver la evolución del repo a lo largo del tiempo.
Cuando seleccionéis uno de estos commits, váis a poder ver los cambios efectuados en el repo desde la ventana principal de Desktop (en amarillo), lo que os va a dar la idea de la evolución de los mismos.

- Hay otra pestaña superior en la que pone : __Current branch master__. De momento vamos a pasar de esto.

- La última ventana es un botón que os va a servir para sincronizar vuestro contenido local con el contenido en la "nube" y viceversa. 
Cuando tengáis que traeros información nueva os pondrá cosas como __fetch__ o __pull__ y cuando tengáis que subir archivos pondrá __push__. Iremos viéndolo a lo largo del tutorial.

Perfecto, vamos ahora a realizar modificaciones sobre nuestro repositorio de manera local. Para ello vamos a la ventana 
**History** y elegimos el commit más reciente. En él encontraremos el archivo que queremos cambiar, pero si no, estará en un commit anterior 
> Recordad que los commits solo guardan CAMBIOS y si no habéis cambiado ese fichero en el commit más reciente, habrá un cambio en un commit anterior necesariamente

Ahora clickaremos en el archivo con click derecho y seleccionamos __show in explorer__ en Windows o __Find__  en Mac. 
Una vez nos lo encuentre, si es un archivo de texto, podemos abrirlo con el bloc de notas sin problema (Aunque es incómodo ahora lo abriremos de otra forma más adelante.
![](https://github.com/aigora/punto_inicio/blob/master/images/show_in_explorer.png)

Una vez abierto con el bloc de notas, hacemos algún cambio y le damos a guardar.
Hecho esto, volvamos a Github Desktop, ¡se ha producido un cambio en la pestaña **Change(1)**!

Ahora tenéis que darle un título a vuestro commit y le dáis a commit.
Una vez hecho esto, os aparecerá un nuevo commit en la pestaña **History** y en la barra superior de Desktop, un recuadro que pondrá: __Push Origin__ (Os aparecerá publish repo en caso de que no hayáis subido nada a vuestro repo aún).
Con ésto, váis a subir vuestro repositorio local a la nube (remoto). 

En cuanto se complete os podéis ir a vuestro repo en la web de GitHub para aseguraros que los cambios se han subido. 

Vamos a trabajar ahora con un archivo de C para ver cómo podéis programar desde Dev C++ y de lo único que debéis preocuparos es de ir actualizando vuestro repo local con vuestro remoto. 
Recordad que podéis recuperar cualquier archivo que borréis así que ved vuestro repositorio local como una zona de trabajo segura en la que muy raro es borrar totalmente algo de forma irreversible.

### Dev C++ y GitHub

- Abrimos Dev C++ y creamos un archivo de código fuente de C (source file)
- Ahora vamos a nuestro repositorio local, cuyo camino o "path" podemos obtener haciendo click en la pestaña de repositorios y seleccionando el nuestro con un click derecho eligiendo show in explorer.
> Por ejemplo el mío es C:/Usuarios/Miguel/Documentos/GitHub/Prueba1
Debemos guardar nuestro archivo en C en nuestro repositorio local desde Dev C++ -> File -> Save as -> Guardamos en el repo local.

Veremos que no sólo se ha generado un cambio en la pestaña **Changes** de Desktop, sino que frente a cualquier cambio guardado en Dev C++, el cambio se aplicará en Desktop (Recordad que si no se guarda aparece un icono [*] sobre el archivo de código fuente de Dev C++ y por tanto no se actualiza en Desktop)

Una vez se haya guardado el .c que queremos, repetimos lo que hemos hecho con el archivo de texto antes: 
Commit -> Push -> Verificar que se ha subido a la Web.

A partir de ahora, ésta será la forma en que modificaréis vuestro trabajo.c empleando Desktop.

