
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