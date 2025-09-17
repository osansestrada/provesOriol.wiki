# Introducción

IMPORTANT: gestion de datos tiene dos funcionalidades extra actualmente:

* Funcionalitat BORRAR DATOS. Borra datos de un path dado.

<img width="695" height="619" alt="image" src="https://github.com/user-attachments/assets/c5c7f5f8-7424-439a-90d9-93e37b9b71b7" />



* Funcionalitat COMPARADOR DATOS: compara datos y los muestra en la comparación.

<img width="664" height="869" alt="image" src="https://github.com/user-attachments/assets/38bd86d1-87a4-4e71-98ab-ecfaeb4e331b" />

Esto provoca que se visualice la comparación de la siguiente manera:

<img width="1419" height="581" alt="image" src="https://github.com/user-attachments/assets/567ac8f3-a145-4e54-a1c5-dd36023afce6" />




# Modelado DATA extensión

Tenemos el Data.output el data.inpunt el data.config i el data.local.

# Funcionamiento extensión.


# Integraciones con terceros

# API que expone a terceros

# Caso de uso Desplegables (referencia, masterData, otros objectos de catálogo)

Desde la perspectiva de quien està diseñando un FORMULARIO y quiere un desplegable:
 
Como acceder a datos del tipo DatosReferencia con KeyValue y guardar almenos la key.
Como acceder a datos del tipo DatosReferemco que tengan más de un atriuto value, tienen varios y quiere quedarse con esos valores en el formulario.
Como acceder a datos de tipo Master (barem) que no siguen el patron KeyValue y que estan anidados
Como resolver el caso de datos que estan en DatosReferencia anidados, es decir que el valor de uno filtra el valor de otro campo.
Como resolver el caso del que en un formulario necesito escoger un código por ejemplo de familias, subfamilias etc, en que lo que tenemos allí és una lista de instancias y queremos escoger una de ellas y quedarnos con su functionalID.
Desde la perspectiva de crear el catálogo de Intancias de datos de referencia:
 
Cómo definimos las pantallas de formIO que permiten guardar los key/value y permitimos que la key sea a veces un numero o un string al igual que el value. Son tablas de valores y deberíamos tener un botón en la tabla que nos permita cargar un CSV con los valores a crear o actualizar en base a la key.
Cómo definimos las pantallas de formIO que permiten las estructuras en que no sólo tenemos key/value sinó otros campos que complementan el dato principal. Por ejemplo la tabla de países ISO.
Cómo definimos las pantallas de formIO que permiten las estructuras Barem en que no tenemo key....yo aquí crearia una Key y lo asemejaría al caso anterior.
Para este segundo caso, creo que lo que mejor se adapta es que simplemente tengamos un botón para cargar un CSV con los datos y siempre tener una key que nos sirva para saber si eso que estoy cargando es un nuevo registro o uno que hay que machacar.
 
Otra forma sería que en un paso anterior creo la estructura, el esquema del dato con formIO y luego eso genera un CSV que me lo puedo descargar para cargar la tabla de referencia bajo esa estructura definida y por lo tanto la carga por CSV no se hace si no se sigue la estructura definida.
 
En el pliego se habla de estar integrados con los datos de referencia de la PTD. Ellos tendran datos de referencia creados y si usamos su aplicación lo que deberíamos hacer nostros desde aquí és que nos creen un dato de referencia y su ruta hacia la PTD para que nosotros podamos actualitzarnos con la PTD a la que te puedes suscribir a cambios en los datos de referencia. Pero este camino no debería parar los primeros puntos ya que necesitamos poder desde FORMS resolver como definimos un desplegable contra un dato de refetrencia, una tabla maestra y un objeto cualquiera del catálogo.