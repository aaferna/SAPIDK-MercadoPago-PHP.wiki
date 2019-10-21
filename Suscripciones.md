
Muy similar a Hyper Link, con la diferencia de que elegiremos cuando se cobra, nos devolverá una URL (que se puede ver en el Panel de Mercado Pago), con el que podremos asociar nuestros clientes a el plan de suscripción que crearemos

```
$dataArray = array(
"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
	"post" => array(
		'plan' =>  true,
		'data' => array (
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
		),
	),
);
```

### ¿Como recibo y analizo el pago?
Al momento de suscribir a un nuevo cliente, mediante el Link que generamos en la función anterior, Mercado Pago ejecuta un pago con el método `regular_payment` de $2 automatico, donde cobra y devuelve el mismo para verificar la tarjeta.
Esto, el IPN lo recibe como tal ya que nos sirve a nosotros para poder darle paso a nuestro sistema de que la suscripción fue correctamente realizada. 
De ser asi, nosotros tendriamos que recibir un pago con el Tag `approved` y luego el mismo con el Tag `refound`.

Es desde aqui, que uno lo puede manejar con con el metodo `recurring_payment` para identificar y manejar los pagos que vengan cobros posteriores al regular_payment de prueba. 

Si uno analiza la respuesta del IPN sabra que puede obtener el pagador de esta suscripcion, entendiendo que todos los pagos con tarjetas tiene que ser a nombre del titular de la tarjeta, cuando recibamos el IPN recibimos quien lo pago y el External References, Suficientes para poder manegar los pagos recurrentes desde nuestro sistema, quiero decir, identificar al cliente, la suscripción y el estado del pago. 

Pueden ver IPN Manager desde: [IPN Manager en Git](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/blob/master/library/ipn.php)

### Listar todos los Planes

Con este metodo, podremos listar todos los planes que tenemos creados tanto por Panel de Mercado Pago como por medio de SAPIDK.

Podemos realizarlo, de esta forma:

```
$dataArray = array(
"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
	"get" => array(
		'search' => array(
			"preapproval" => true,
			"limit" => "30",
			"offset" => "0"
		),
	),
);
```