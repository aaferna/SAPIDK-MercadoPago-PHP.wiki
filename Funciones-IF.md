Estas funciones, están pensadas para ser ATAJOS. Actualmente solo funciona en POIN Post.


## Con Point
### ¿Como funcionan?
En el array, nosotros declaramos DOS acciones (Delete y POST) donde podremos, según la devolución el DELETE ejecutar el POST. Un ejemplo practico, es que veces queda el pago "trabado", (comúnmente en Point), y si se ejecuta un POST da error ya que el dispositivo queda en BUSSY hasta terminar el cobro. Este estado **no vence** como en QR.

### ¿Como lo Ejecuto?

En el siguiente array, verán que se solicita el `delete` del Point tabletSuarez y a continuación el `post` a ese dispositivo. 

```
$dataArray = array(
	"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
	"user_id" => "264334950",

	'if' => array(

		"delete" => array(
			'point' =>  "tabletSuarez",
		),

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
);
```

Según corresponda puede devolver $response['delete']['status'] o $response['post']['status']. Siempre que se ejecute el DELETE de un POINT aunque no este en BUSSY, la respuesta dará OK. La cuestión es estar atengo a la respuesta del POST que puede ser OPEN o 400 donde OPEN esta correcto y esperando la transacción.