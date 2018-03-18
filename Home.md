**Para Usar:**
* Instanciar una o varias llamadas con un id y una duracion:
```
Call call=new Call(i,Duration.ofSeconds(duration));
```
* Instanciar un dispatcher:
```
Dispatcher dispatcher=new Dispatcher();
```
o sino:
```
Dispatcher dispatcher=new Dispatcher(int cantOperadores, int cantSupervisores, int cantidadDirectores);
```
Por defecto se crean 10 empleados manejados por la dao MemoryEmployeeDaoImpl

* Llamar a dispatchCall(call) para que la llamada sea asignada a un empleado libre por el dispatcher:
```
dispatcher.dispatchCall(call);
```
Por consola se puede ver el procesamiento de las llamadas logueadas. Loguear con DEBUG en log4j.properties para mas detalle.

* Una vez finalizado el procesado de llamadas terminar el dispatcher con shutdown:
```
dispatcher.shutdown();
```
