
La mas antigua, comoda y practica herramienta que tiene Mercado Pago son los Links de Pago. Podremos crear los nuestros desde nuestro SDK si necesidad de tocar el Panel de Mercado Pago y asi como con POINT y QR recibir notificacion por IPN

### Crear uno nuevo Link

En este ejemplo, estamos creando un Link con vencimiento a 30 Minutos, si uno lo desea puede evitar esta condicion eliminando las lineas expires, expiration_date_from y expiration_date_to.

```
<?php

include('./library/core.php');

$datetime = new DateTime(date("Y-m-d H:i:s.uP"));

$dataArray = array (

	'binary_mode' => true, // El pago sera approved o rejected no in_progress

	// vence a loas 30 minutos
		'expires' => true,
		'expiration_date_from' => date("Y-m-d\TH:i:s") . substr((string)microtime(), 1, 4).date('P'),
		'expiration_date_to' =>  date("Y-m-d\TH:i:s", +strtotime("+30 minutes")) . substr((string)microtime(), 1, 4).date('P'),
	// vence a loas 30 minutos

	'items' =>  array (
			0 =>
				array (
					'id' => 202030, // ID Articulo
					'title' => "Peras", // Titulo del articulo, (siempre son peras...)
					'category_id' => "services", // Usando la funcion de Categorias podremos saber cuales son compatibles aquí
					'quantity' => 1, // cantidad
					'currency_id' => "ARS", // moneda en la que se cobra ARS, USD, MEX
					'unit_price' => 12 // Precio del articulo, (si uno vende cantidad y pone el total, MP lo multiplicara)
				),
			),
	'payer' =>
		array (
					'name' => "test ", // nombre del pagador
					'surname' => 'user', // apellido del pagador
					'email' => "test@user.com" // email del pagador
				),
);

	$response = post($link, $dataArray, $token);


?>
```


### Variables de Array

Dejo aqui, un Roadmap listo para usar de todas las variables que podemos incluir en nuestro "dataArray"
```
$dataArray = array (

	'additional_info' => '',
	'auto_return' => '',
	'back_urls' => 

		array (
			'failure' => '',
			'pending' => '',
			'success' => '',
		),

	'binary_mode' => true,
	'expiration_date_from' => NULL,
	'expiration_date_to' => NULL,
	'expires' => false,
	'external_reference' => '',
	'items' => 
		array (
			0 => 
			array (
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
	'payer' => 
		array (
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
			'email' => 'mail@gmail.com',
			'identification' => 
				array (
					'number' => '',
					'type' => '',
				),
		'name' => 'Agustin',
		'surname' => 'fernandez'
		),
		'shipments' => 
			array (
				'receiver_address' => 
					array (
						'floor' => '',
						'zip_code' => '',
						'street_name' => '',
						'apartment' => '',
						'street_number' => NULL,
					),
			),
);
```

### Links con Vencimientos

Le podemos dar una vida util a cada link, esto resulta util si queremos tener controlado el canal de cobro.
Se realiza de la siguiente manera:

```
$datetime = new DateTime(date("Y-m-d H:i:s.uP"));

$dataArray = array (

'binary_mode' => true,
// vence a loas 30 minutos
'expires' => true,
'expiration_date_from' => date("Y-m-d\TH:i:s") . substr((string)microtime(), 1, 4).date('P'),
'expiration_date_to' =>  date("Y-m-d\TH:i:s", +strtotime("+30 minutes")) . substr((string)microtime(), 1, 4).date('P'),
'items' =>  array (
		0 =>
			array (
				'id' => 202030,
				'title' => 30,
				'category_id' => "services",
				'quantity' => 1,
				'currency_id' => "ARS",
				'unit_price' => 12
			),
    ),
'payer' =>
	array (
	      'name' => "test ",
	      'surname' => 'user',
	      'email' => "test@user.com"
	    ),
);
```

### Mercado Envios

Mediante Hyper Links podemos gestionar envios mediante Mercado Envios. Nosotros enviamos los datos del "paquete" mediante API y el Cliente carga los datos de envio en la pasarela de pagos de Mercado Pago. Mediante este, se calcula el costo de envio y se cobra todo en un mismo pago.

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