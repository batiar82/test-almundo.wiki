### Extras
* > Dar alguna solución sobre qué pasa con una llamada cuando no
hay ningún empleado libre :

Cuando no quedan empleados libres el dispatcher tiene una estrategia de espera de un segundo antes de volver a pedirle a la base otro empleado. Se puede usar el método setWaitTime(int) del dispatcher para cambiar la cantidad de segundos que se debe esperar por un empleado libre.

* > Dar alguna solución sobre qué pasa con una llamada cuando
entran más de 10 llamadas concurrentes:

Cuando entran mas de 10 llamadas se puede cambiar el tamaño de la cola en el dispatcher, aunque siempre dependerá de que exista un empleado libre para atenderla.

* > Agregar los tests unitarios que se crean convenientes.

En src/test/java se encuentran los tests unitarios.
Se incluye un test de prueba para la cola de empleados y que verifica que los mismos salgan por rango, garantizando que si existe un operador libre, sea elegido por sobre los supervisores y los directores. Un daoTest para probar que la dao crea los empleados y devuelve un Operador primero. Un testThread para probar que las llamadas corren en threads.
* > Agregar documentación de código.

Las clases se encuentran documentadas y se pueden generar los javadoc correspondientes (en eclipse desde project -> generate javadoc)