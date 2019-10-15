
Para poder usar Mercado Pago Point es obligatorio que nos activen la posibilidad de sincronizar los dispositivos donde lo usaremos con MercadoPago, para esto hay que comunicarse con soporte mediante Ayuda.

Una vez que los dispositivos los nombremos y los sincronicemos mediante Configuración de la App de Mercado Pago, solo queda enlistarlos.

### Listar Point's
Obtenemos los Points sincronizados con nuestra cuenta

```
$dataArray = array(

		"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
	        "user_id" => "264334950",
			"get" => array(
				'point' => true

			),

		);
```
### Activando un Point

Tanto como los QR's se activan mediante la función POST con un Array, lo primero es tener reconocido a que dispositivo vamos a realizarle la solicitud de pago. Una vez que este identificado, y ejecutemos la función, se iniciara la App de MercadoPago lista para pasar la tarjeta.

```
$dataArray = array(

"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
"post" => array(
	'pointActive' =>  true,
	'data' => array(
		'device_name' => 'tabletSuarez', // Nombre del Dispositivo
		'amount' => 123, // Valor a Cobrar
		'description' => 'Pago Presencial', // Descripcion
		'external_reference' => '1235', // REFERENCIA PARA IDENFICAR LA VENTA CUANDO IPN
		'cc_type' => 'debit_card' // tipo de tarjeta, puede ser tambien credit_card
	),
),
);
```
### Desactivar pago en Point

Algo molesto de trabajar con SDK y Point es que el pago no se vence si es que no fue efectuado si quiera visto, como si pasa con QR. El dispositivo queda en estado BUSSY y nos toca cancelar la orden de pago.

```
$dataArray = array(

"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
	"delete" => array(
		'point' =>  "tabletSuarez"
	),
);
```