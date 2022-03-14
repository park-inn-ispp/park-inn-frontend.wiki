# Definición de Proceso de Gestión del Código Fuente 

## 1. Gestión de Ramas: Tipos y como interactúan entre sí 

* **Ramas principales:**
  * **Master**: Será la rama con las **versiones más estables del proyecto**, que serán puestas en producción.

     >  **Nomenclatura**: “_master_” 
  * **Develop**: Será la rama que **se utilizará durante el desarrollo**. Todos los diferentes incrementos probados y verificados de cada rama “**feature**”, se integrarán con “develop”. Si se detectan bugs en esta rama como resultado de integrar dichos incrementos, podrán ser arreglados directamente desde esta rama. También se podrán añadir a esta rama de manera directa, pequeños aspectos de configuración. En caso de presentar errores no triviales de una funcionalidad concreta, que requieran una gran cantidad de modificación de código, se deberán arreglar en la rama de “feature” correspondiente, y posteriormente integrar dicha solución con la rama “develop”.

     >  **Nomenclatura**: “_develop_”
* **Ramas de feature:** Crearemos una rama de feature por cada funcionalidad o grupo de funcionalidades, en función de la magnitud de las mismas. Cada rama de feature se creará a partir de la última versión disponible de “develop”. Una vez se ha terminado la tarea de una rama “feature”, se comprobará que el incremento desarrollado funciona correctamente y se integrarán los cambios con la rama “develop”. 
   > **Nomenclatura**: "feature/'número asignado de la tarea en github'-'palabras clave que representen la funcionalidad'"

   > **Nota:** En una misma rama de feature, se pueden realizar commits asociados a diferentes tareas en GitHub, que tengan relación con la tarea             o funcionalidad mayor que conforma la propia rama.

* **Ramas de hotfix:** Cuando se detecta un **bug en producción (master)** se podrá crear una rama “hotfix” a partir de dicha versión de master. En esta rama se solucionarán los bugs detectados, y una vez solventados, se procederá a integrar esta nueva versión con master y con develop. Este tipo de ramas se podrán crear cuando sea necesaria una rápida corrección de errores del sistema en producción, o en situaciones en las que sea necesario trabajar de manera más directa con la rama master, por ejemplo, para tratar bugs relacionados con el despliegue remoto del producto.
  > **Nomenclatura**: "hotfix/VX.Y.Z" donde “X.Y.Z” es el nombre de la versión de master sobre la que queremos arreglar bugs.


* **Ramas de equipo**: Se tratan de ramas de creación opcional, que pertenezcan a los diferentes equipos que colaboran en el proyecto. Podrán ser utilizadas para que cada grupo mantenga su propia versión estable del producto desarrollado. Se podrán usar para las defensas de los entregables, a modo de copia de seguridad por si hubiera algún problema en la rama master. La nomenclatura de estas ramas es libre, siempre y cuando se deje claro en su nombre el equipo al que pertenecen.

## 2. Política de versionado
La política de versionado que seguiremos en el proyecto será de tipo semántico, de manera que **cada versión de la rama master**, se etiquetará siguiendo la estructura **X.Y.Z**, donde:
* **X denota la versión mayor**, modificada cada vez que se rompe la compatibilidad con versiones anteriores de la API o que se inicia un nuevo Sprint.
* **Y denota la versión menor**, es decir, cambios menores o adición de funcionalidades que de ninguna manera rompen la compatibilidad con la API.
* **Z denota la versión de patch**, referente a todo lo relacionado con parches que pretenden dar solución a bugs y corregir comportamientos inesperados o incorrectos sin añadir nuevas funcionalidades. 

## 3. Permisos de los usuarios y política de mergeado
Ambos grupos trabajarán sobre un único repositorio. Cada vez que se quieran integrar cambios o realizar merge de cada rama de “feature” a “develop”, los desarrolladores deberán solicitar una “pull request” mediante GitHub, que serán revisadas y aceptadas por una persona diferente a la que ha desarrollado el incremento correspondiente. Las revisiones de las pull requests se realizarán de la siguiente forma:

* **Equipo de backend:**
    * XX revisa a YY
    * XX revisa a YY
    * XX revisa a YY
    * XX revisa a YY
    * XX revisa a YY

* **Equipo de frontend:**
    * XX revisa a YY
    * XX revisa a YY
    * XX revisa a YY
    * XX revisa a YY
    * XX revisa a YY

Con motivo de que surjan los mínimos conflictos posibles en cada pull request , los desarrolladores deberán realizar merge de la última versión de develop en su rama de feature antes, arreglar los conflictos, subir los cambios y finalmente solicitar la pull request hacia develop. 

Si a pesar de todo, una pull request origina conflictos, son los revisores los encargados de solucionarlos para su correcta integración con la rama develop. 

Si se detectan bugs en la rama develop debido a la integración de varias funcionalidades, se podrán solventar directamente desde esta misma rama por la persona que los haya detectado. También podrán ser añadidos de manera directa sobre develop, pequeñas cuestiones de configuración, como por ejemplo, modificar el archivo readme.  Si se tratan de bugs mayores y específicos de una funcionalidad concreta, lo deberán solucionar los miembros que desarrollaron dicho incremento desde la rama de “feature” correspondiente, y posteriormente solicitar una pull request hacia develop.
 
Para mergear la rama “develop” en “master”, se deberán solicitar pull requests, que deben ser aceptadas por 2 desarrolladores, uno que pertenezca al grupo 1, y otro que pertenezca el grupo 2.

Con respecto a las ramas “hotfix”, cualquier miembro del equipo podrá crearlas e integrarlas con develop y master, pues se trata de un error en producción, y su resolución debe ser lo más rápida posible, sin necesidad de solicitar pull requests revisadas por pares.


_Nota:_ Cambios triviales como la modificación del Readme, podrán ser realizados en cualquier rama por cualquier miembro del equipo.

## 4. Plantilla de mensaje de Commit
La **plantilla** que se seguirá será la siguiente:

```
“#(Código Issue de GitHub)”:  Descripción de muy alto nivel (No más de 50 caracteres, sin punto final y en modo imperativo o participio)
Línea en blanco
Descripción opcional del trabajo realizado en dicho commit (qué y porqué). (Se intentará no superar los 72 caracteres)
```
Por **ejemplo**:
```
“#22”: Formulario de registro creado

Se ha creado un formulario en el front-end del sistema para que los usuarios puedan registrarse e iniciar sesión en la web 
```
## 5. Gitignore
En el apartado de “Git ignore” se añadirán aquellos archivos que no necesitamos compartir con el resto del equipo en el repositorio remoto, o que no sufran ningún cambio durante el proyecto. En concreto:

* **local_setting.py**, pues se trata de una configuración local propia de cada desarrollador.
* **authentication/files/temp_export.xlsx**, pues es un fichero temporal.
* **decide/.env**, pues es un archivo con variables de entorno y credenciales.
 

