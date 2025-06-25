## 01.- Tablas de referencia propias de subfamilia

Por ejemplo la tabla de datos de referencia "Instructor" la tenemos asociada dentro de la pantalla comun para todos los departamentos pero claro, para cada uno hay que mostrar solo los Instructores asociades a esa subfamilia.

Actualmente como han duplicado todas las tablas para cada SUBFAMILIA pues les funciona ya que todas las tablas de referencia son iguales excepto el contenido de algunas como el caso de instructores. 

El problema es como mantener una única configuración pero que haya ciertas tablas de referencia o master sobre las que podamos ir a buscar su contenido particular a la subfamilia.

Una posible solución sería que añadamos algo en la configuración del nombre de la tabla de referencia para que añadamos un prefijo sobre la subfamilia en la que estemos trabajando....

Algo así "instructor_SANCEDU" , "instructor__SANCCOMER".....etc. En formsIO. podemos indicar que la tabla de referencia es instructor_{subfamily}

Si no solucionamos esto tendran que crear un nuevo FORM para cada datos de referencia que se diferencian.