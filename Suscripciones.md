
Muy similar a Hyper Link, con la diferencia de que elegiremos cuando se cobra, nos devolverá una URL (que se puede ver en el Panel de Mercado Pago), con el que podremos asociar nuestros clientes a el plan de suscripción que crearemos

```
$dataArray = array(
"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
	"post" => array(
		'preapproval_plan' =>  true,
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

Pueden ver IPN Manager desde: [IPN Manager en Git](https://github.com/cheprogramaodra/SAPIDK-MercadoPago-PHP/blob/master/library/ipn.php)


### Actualizar un Plan

Mediante la siguiente funcion uno puede realizar la actualizacion de un Plan. 

#### Esta funcion, esta fallando del lado de Mercado Pago, la documento para tenerla completa

```
$dataArray = array(
		"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
		"user_id" => "264334950",
			"put" => array(
				'preapproval_plan' => true,
				'id' => 'ebf5eb4563413692d2ffb60c0033c8',
				'data' => array (
				  'back_url' => 'https://www.suscripcion.noexiste/',
				  'reason' => 'reason',
				  // 'status' => 'active', 
				  'external_reference' => '1212',
				  'auto_recurring' => array (
						'frequency' => 30,
						'frequency_type' => 'days',
						'transaction_amount' => 10,
						'currency_id' => 'ARS',
					),
				),
			),
		);
``` 
Al momento de actualizar los datos, únicamente uno corrige el dato que crea correcto y no repostea toda la información.

### Consultar un Plan

Sabiendo el ID del plan, podremos consultar el mismo para retomar sus datos, esto se ejecuta de la siguiente forma:

```
$dataArray = array(
"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
	"get" => array( 
		'preapproval_plan' => true,
		'id' => "ebf5eb9222e7413692d2ffb60c0033c8" 
	),
);
```