
La mas antigua, comoda y practica herramienta que tiene Mercado Pago son los Links de Pago. Podremos crear los nuestros desde nuestro SDK si necesidad de tocar el Panel de Mercado Pago y asi como con POINT y QR recibir notificacion por IPN

### Crear uno nuevo Link

En el siguiente ejemplo verán como crear un Link de manera correcta, sencillo y listo para usar. 

```

	$data = array (

		'auto_return' => 'all', // Habilita la posibilidad de retornar success de back_urls de manera automatica con all o si fue aprovado con approved
		'back_urls' => array (
				'failure' => 'http://ejemplo.com.ar/f',
				'pending' => 'http://ejemplo.com.ar/p',
				'success' => 'http://ejemplo.com.ar/s',
		),

		'binary_mode' => true, // Dispone que el cobro sea success o failure unicamente
		'external_reference' => 'ref',
		'items' => array (
			0 => array (
					'id' => '', // identificador del articulo
					'currency_id' => 'ARS', // Podrán Obtener las Monedas invocando SAPIDK_MP\Action::Currencies(TOKEN);
					'title' => 'Articulo de Ejemplo',
					'picture_url' => '', // HTTP a foto
					'description' => '', // descripcion si corresponde
					'category_id' => 'services', // Podrán Obtener las categorías invocando SAPIDK_MP\Action::Categories(TOKEN);
					'quantity' => 1,
					'unit_price' => 150,
				),
		),

		'notification_url' => "http://ejemplo.com.ar/ipn",
		'payer' => array (
			'phone' => 
				array (
					'area_code' => '11',
					'number' => '1321321321',
				),
			'address' => 
				array (
					'zip_code' => '1655',
					'street_name' => 'Calle Falsa',
					'street_number' => '1234',
				),
			
			'identification' => 
				array (
					'number' => '123456789',
					'type' => 'DNI',
				),
			'email' => 'mail@gmail.com',
			'name' => 'Agustin',
			'surname' => 'Fernandez'
		),

	);


	SAPIDK_MP\Action::Link($data, TOKEN);

```