Bien, acá dependemos de cada proyecto, pero detallare las opciones que tenemos actualmente.

Todo se centra en funciones de Array, es necesario que las primeras dos lineas de este sean `accessToken` y `user_id` 
 
Posterior de este, tenemos tres operadores `get` `post` `delete` donde pueden ser array o determinantes de `true`
Un ejemplo es el de la consulta de un usuario, consultaremos *nuestro usuario* para ver que datos nos devuelve, todos los datos que devuelve SAPIDK estan preparados para ser trabajados por Array.

La forma de empezar a trabajar es de la siguiente manera:

```
$dataArray = array(

	"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
	"user_id" => "264334950",
		"get" => array( 
			'user' => true,
			'id' => "264334950" 
		),

);

print_r(sapidk_mp($dataArray));
```

La única función a utilizar es `sapidk_mp($dataArray);` según como tengamos armado nuestro array será la respuesta que reciba el mismo ya que en la estructura del mismo declararemos lo que queremos hacer. 
Recomiendo utilizar `$response = sapidk_mp($dataArray);` para tener bien ordenado el codigo, luego de ahí elegir si hacer un `print_r($response);` o si trabajar por respuesta en array. 
En cada ejemplo que está documentado desde aquí, vera directamente el array a utilizar en la función. 