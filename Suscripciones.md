
Muy similar a Hyper Link, con la diferencia de que elegiremos cuando se cobra, nos devolverá una URL (que se puede ver en el Panel de Mercado Pago), con el que podremos asociar nuestros clientes a el plan de suscripción que crearemos

```
<?php

include('./library/core.php');

	$dataArray = array (

		'reason' => 'reason',
		'back_url' => 'https://www.suscripcion.noexiste/',
		'external_reference' => 1212, // referencia interna
		'auto_recurring' => array(
			'frequency' => 30, // frecuencia de cobro
			'frequency_type' => "days", // se cobraria cada dia o mes segun frequency
			'transaction_amount' => 10, // monto a cobrar
			'currency_id' => "ARS", // moneda con la que se cobrar
			'debit_date' => 1, // que dia del mes se cobra

			),
	);

	$response = post($suscriptionscreate, $dataArray, $token);


?>
```

### ¿Como recibo y analizo el pago?
Luego de mucho experimentar, Mercado Pago cuando se suscribe un cliente, crea un `regular_payment` de $2 para verificar la tarjeta y automáticamente lo devuelve. Luego de ahí, uno lo puede manejar con con TAG `recurring_payment` para identificar y manejar los pagos que vengan cobros posteriores al regular_payment de prueba. 

Todo esto, lo pueden manejar con IPN Manager, luego en las condiciones de cada uno sabra como manipular los datos que recibe.

Pueden ver IPN Manager desde Aqui: [IPN Manager en Git](https://github.com/gusgeek/SAPIDK-MercadoPago/blob/master/Ejemplos/IPN%20Manager/ipnManager.php)