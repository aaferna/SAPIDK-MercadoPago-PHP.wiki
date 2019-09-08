
La opción de pago por QR resulta algo muy bueno para la interacción con el cliente y los pagos digitales, la experiencia resulta practica y segura.

### Crear uno nuevo

Uno puede crear QR's desde el panel de usuario pero no se le puede ubicar `external_id`, lo que nos hace que el QR pueda interactuar con nuestra integracion. Mas tarde, si uno se fija en el panel de Locales o Negocios les mostrara que los QR's creados quedaran pendientes para vincular a alguna sucursal.

![qr](https://github.com/gusgeek/SAPIDK-MercadoPago/blob/master/Ejemplos/Imagenes/qr1.png?raw=true)

Para que esto este organizado, recomindo que los QRs se edifiquen como "Cajas", ya que MP lo idéntica así y no como accesorios como lo es con Points

Esto se logra de la siguiente forma

```
<?php

include('./library/core.php');

	$dataArray = array(
		'name' => $_REQUEST['nombreqr'], // Nombre del QR / Caja
		'fixed_amount' => false, // Elegir si el cliente puede modificar o poner el precio  
		'external_id' => $_REQUEST['external_id'], // ID por el cual va a identificarlo internamente, le recomendamos usar mt_rand(3,20000)
	);

	$response = post($qrlist, $array, $token);

?>
```

### Activando un QR
Enviamos la solicitud de pago al QR (Caja)

```
<?php

include('./library/core.php');

	$external_id = $_GET['external_id'];

	$dataArray = array (
		// 'external_reference' => "REFERENCIA PARA IDENFICAR LA VENTA CUANDO IPN",
		// 'notification_url' => "URL A IPN",
		'items' =>
			array (
					0 =>
					array (
						'title' => 'Pago Presencial',
						'currency_id' => 'ARS',
						'unit_price' => $_GET['unit_price'], // NO STRING Precio de la venta
						'quantity' => 1,
					),
			),
	);

	$url = $qrPost.$user_id."/".$external_id; // Condicionado por user_id y external_id

	$response = post($qrlist, $dataArray, $token);

?>
```

### Listando QR's
Obtenemos todos los QR's (Cajas, por sucursal o global) asociados a nuestra cuenta

```
<?php

include('./library/core.php');

	$response = responsesimple($qrlist, $token);

?>
```