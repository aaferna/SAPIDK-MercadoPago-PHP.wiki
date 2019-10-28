En esta pagina verán como fue avanzando cada versión Release y a que tener cuenta de como trabaja el proyecto, si sufrió una modificación o si se perdió / re-nombro / elimino / cambio una función.


## Versiones
### [v2.4.1](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/2.4.1)
+ Fix
  - Se corrige la toma de datos de la función `sapidk_mp` en IPN a la nueva metodologia de respuestas
  - Se el faltante de la variable `reason` para la detección de suscripciones.

### [v2.4.0](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/2.4.0)
#### ATENCION: Esta version cambia el metodo en que se devuelve las llamadas a beneficio de un mejor manejo de las respuestas.

+ Novedades
  - Función forWhile
	Las consultas forWhile están pensadas para los casos donde requerimos multiples consultas, en ves de ejecutar varias veces `sapidk_mp` con una sola vez y bien declarado en el `dataArray` sera suficiente. Mas info en [Wiki](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/wiki/Funciones-forWhile).

  - Consultas Arraigadas: Ahora la respuesta que se retorne de la función, sera segun lo que se halla ejecutado. En el siguiente ejemplo ejecutamos un GET. Mas info en [Wiki](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/wiki/Manipulaci%C3%B3n-de-Respuestas)

```
	Array
		(
		    [get] => Array
		        (
		            [paging] => Array
		                (
		                    [limit] => 10
		                    [offset] => 0
		                    [total] => 1
		                )
		            [results] => Array
		                (
		                    [0] => Array
		                        (
		                        ....
		                        )
		                )
		        )
		)
```


### [v2.3.0](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/2.3.0)
+ Nueva Función
  - Ahora se puede actualizar y consultar planes de suscripción

***La actualización de suscripción falla del lado de mercado pago, esta documentada en la Wiki pero advierto de tal motivo***
### [v2.2.2](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/2.2.2)
+ Correcciones
	- Se corrige API de donde se obtiene Tiendas
	- Se mejora la consulta de Tiendas ya que generaba un problema junto con la consulta de usuario

+ Novedades
	- Se agrega la posiblidad de consultar una Tienda mediante su ID, por medio de la API de Mercado Libre o Mercado Pago
	- Ahora se puede crear y eliminar Tiendas desde SAPIDK
	- Ahora se puede Eliminar una orden de pago al QR indicado

### [v2.2.1](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/2.2.1)
+ Novedad
  - Ahora se pude listar todos los movimientos de Compras - Ventas de la cuenta propietaria mas info en [wiki](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/wiki/Compras,-Ventas-y-Devoluciones)

+ Correcciones
  - Se corrigen algunas funciones internas de core.php


***Algunos dataArray que realicen listados se han optimizado, asi que recomiendo que antes de actualizar a esta version, revisen  las consultas de Tiendas, QR y Clientes que soliciten listado de la misma***

### [v2.2.0](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/2.2.0)
+ Nuevas Funciones
  - Ahora se puede consultar las Tiendas que esten asociadas a nuestra cuenta
  - Ahora se puede "Paginar" resultados desde el dataArray con [QR](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/wiki/QR), [Clientes](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/wiki/Clientes) y [Tiendas](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/wiki/Tiendas)

+ Correcciones y Mejoras
  - Se corrigen algunas funciones internas de core.php
 

***Algunos dataArray se han optimizado, asi que recomiendo que antes de actualizar a esta version, cotejen las consultas de Point, QR y Clientes***

### [v.2.1.0](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/2.1.0)
+ Nueva Función
  - Ahora se puede registrar la consulta que se realice en un archivo TXT, en modo developer, para tener registro de la consulta y poder desarrollar mas eficientemente. Mas información, en la [wiki](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/wiki/Dev-Mode)


### [v2.0.3](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/2.0.3)
+ Corrección menor en la consulta de Usuario

### [v2.0.2](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/2.0.2)
+ Corrección Menor en Función Delete
+ Ahora se puede borrar Clientes

### [v2.0.1](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/2.0.1)
+ Corrección menor en IPN Manager

### [v2.0.0](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/2.0.0)
La nueva SDK esta pensada para ser mas optima y sencilla

+ Ahora es una única función 
+ Las consultas son a través de un ARRAY 
+ Ahora se puede Crear - Listar y Buscar Clientes

<hr>

### [v1.2.2](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/1.2.2)
+ Se agrega la documentación para esta version 1.x.x

__Esta version se descontinuara para dar paso a la version 2.x.x donde se trabajara de una manera distinta__

### [v1.2.1](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/1.2.1)
+ Ahora se puede obtener respuestas __*400*__ si la consulta falla o le falta algún dato

### [v1.2.0](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/1.2.0)
+ Ahora se puede obtener información adicional de Mercado Pago/Libre acerca de un Usuario mas info en [Wiki](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/wiki/Usuarios)
+ Ahora en los ejemplos General 1.0 esta Pago y Devoluciones, y Usuarios

### [v1.1.0](https://github.com/gusgeek/SAPIDK-MercadoPago/releases/tag/1.1.0)
+ Ahora es posible realizar la consulta de un pago y realizar devoluciones del valor total, más información, en la [Wiki](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/Pagos-y-Devoluciones)

### [v1.0.2](https://github.com/gusgeek/SAPIDK-MercadoPago/releases/tag/1.0.2)
+ Re-diseño de los Ejemplos: mas claros y funcionales, recomiendo ejecutar "General 1.0" en un servidor PHP para poder ejecutar todas las pruebas correctamente. Para verlos ingrese [aquí](https://github.com/gusgeek/SAPIDK-MercadoPago/tree/master/Ejemplos/General%201.0)

### [v1.0.1](https://github.com/gusgeek/SAPIDK-MercadoPago/releases/tag/1.0.1)
+ Desde IPN Manager podremos identificar y manejar los escenarios de Suscripciones o `recurrent_payment`
+ Mas Informacion en [Wiki > Suscripciones](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/Suscripciones#como-recibo-y-analizo-el-pago)

### [v1.0](https://github.com/gusgeek/SAPIDK-MercadoPago/releases/tag/1.0)

Versión Inicial del Proyecto
En esta version podrán conocer a SAPI-DK MP 

Actualmente solo se puede 

+ Listar, Crear y Cobrar QR`s
+ Listar y Cobrar Points
+ Crear Links de Pago
+ Crear Links de Suscripciones
+ Dispone de IPN Manager un IPN declarado hecho y derecho