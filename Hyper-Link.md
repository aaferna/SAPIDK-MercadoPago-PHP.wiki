
La mas antigua, comoda y practica herramienta que tiene Mercado Pago son los Links de Pago. Podremos crear los nuestros desde nuestro SDK si necesidad de tocar el Panel de Mercado Pago y asi como con POINT y QR recibir notificacion por IPN

### Crear uno nuevo Link

En el siguiente ejemplo verán como crear un Link de manera correcta, sencillo y listo para usar. 

```
$dataArray = array(

	"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
	"user_id" => "264334950",
	"post" => array(
		'link' => true, 
		'data' => array (
			'additional_info' => '',
			'auto_return' => '', // Habilita la posibilidad de retornar success de back_urls de manera automatica
			'back_urls' => array (
					'failure' => '',
					'pending' => '',
					'success' => '',
			),
			'binary_mode' => true, // Dispone que el cobro sea success o failure unicamente
			'external_reference' => '',
			'items' => array (
				0 => array (
						'id' => '',
						'currency_id' => 'ARS',
						'title' => 'prueba2',
						'picture_url' => '',
						'description' => '',
						'category_id' => 'services',
						'quantity' => 1,
						'unit_price' => 150,
					),
			),
			'notification_url' => NULL,
			'payer' => array (
				'phone' => 
					array (
						'area_code' => '',
						'number' => '',
					),
				'address' => 
					array (
						'zip_code' => '',
						'street_name' => '',
						'street_number' => NULL,
					),
				
				'identification' => 
					array (
						'number' => '',
						'type' => '',
					),
				'email' => 'mail@gmail.com',
				'name' => 'Agustin',
				'surname' => 'fernandez'
			),
		),
	),
);
```


### Links con Vencimientos

Con esta función, podremos darle una vida util a el Link. En el ejemplo de abajo esta estipulado que expire a los 30 Minutos, pero si modificamos la linea `expiration_date_to` en ves de poner "+ 30 minutes", modificar por la cantidad de tiempo que estipule necesario el vencimiento *en minutos*

Nosotros podemos ejecutar esto agregando el siguiente Array a nuestro dataArray

```
// Fuera del array
	$datetime = new DateTime(date("Y-m-d H:i:s.uP"));

// Dentro del Array
	'expires' => true,
	'expiration_date_from' => date("Y-m-d\TH:i:s") . substr((string)microtime(), 1, 4).date('P'),
	'expiration_date_to' =>  date("Y-m-d\TH:i:s", +strtotime("+30 minutes")) . substr((string)microtime(), 1, 4).date('P'),
```

### Mercado Envios

Mediante Links podemos crear envios usando Mercado Envios. Nosotros enviamos los datos del "paquete" mediante API y el Cliente carga los datos de envio en la pasarela de pagos de Mercado Pago, este calcula el costo de envio y se cobra todo en un mismo pago.

Al recibir el pago queda habilitado el Voucher de envio del Correo en el panel de Mercado Pago listo para pegar en  el paquete y enviarlo por correo.

Nosotros podemos ejecutar esto agregando el siguiente Array a nuestro dataArray

```
"shipments" => array(
	"mode" => "me2",
	"dimensions" => "10x10x10,1500",
	"receiver_address" => array(
		"zip_code" => "1655",
		"street_name" => "12 de Mayo",
		"street_number" => "2468",
		"floor" => null,
		"apartment" => null

	)
),
```