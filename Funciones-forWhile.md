Esta funcione, están pensadas para crear Atajos.

En el `dataArray`, enumeraremos la cantidad de consultas a ejecutar en el orden que se desee. De esta forma, podremos optimizar consultas / resultados.

En el array declaramos, en ves de una acción básica como es Delete, GET, PUT o POST, la función `forWhile` donde podremos, ejecutar acciones básicas en un orden "cronologico" 

### Un ejemplo practico

A veces queda un pago "trabado", (comúnmente en Point), y si se ejecuta un POST da error ya que el dispositivo queda en BUSSY hasta terminar el cobro. Este estado **no vence** como en QR. Por tanto, podremos ejecuta un `dataArray` con l `forWhile` donde primero eliminaríamos o "liberaríamos" el dispositivo del pago que no ejecuto para luego mandar la solicitud. 

### ¿Como lo Ejecuto?

En el siguiente array, verán que se solicita el `delete` del Point tabletSuarez y a continuación el `post` a ese dispositivo. 

```
$dataArray = array(
"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
"developer" => array(  
    'log' => array( 
        "registro" => true, 
        "directorio" => "../" 
    ), 
), 

'forWhile' => array(

	0 => array(
		"delete" => array(
			'point' =>  "tabletSuarez"
		),
	),

	1 => array(
		"post" => array(
			'pointActive' => true,
			'data' => array(
				'device_name' => "tabletSuarez", // Nombre del Dispositivo
				'amount' => 123, // Valor a Cobrar
				'description' => 'Pago ', // Descripción
				'external_reference' => null, // REFERENCIA PARA IDENFICAR LA VENTA CUANDO IPN
				'cc_type' => 'debit_card' // tipo de tarjeta, puede ser también credit_card
			),
		),
	),
),
);
```

Según corresponda podes obtener la respuesta de cada consulta, en caso del `DELETE` seria `$response['forWhile'][0]['status']` o  en el `POST` es `$response['forWhile'][1]['post']['status']` para este ejemplo.

Este metodo, es combinable con cualquier función disponible en SAPIDK-MP, la única obligación es enumerar de 0 a la cantidad de consultas a gusto. 