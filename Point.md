
Para poder usar Mercado Pago Point es obligatorio que nos activen la posibilidad de sincronizar los dispositivos donde lo usaremos con MercadoPago, para esto hay que comunicarse con soporte mediante Ayuda.

Una vez que los dispositivos los nombremos y los sincronicemos mediante Configuración de la App de Mercado Pago, solo queda enlistarlos.

### Listar Point's
Obtenemos los Points sincronizados con nuestra cuenta

```
<?php

include('./library/core.php');

	$response = responsesimple($devicesPoint, $token);

?>
```
### Activando un Point

Tanto como los QR's se activan mediante la función POST con un Array, lo primero es tener reconocido a que dispositivo vamos a realizarle la solicitud de pago. Una vez que este identificado, y ejecutemos la función, se iniciara la App de MercadoPago lista para pasar la tarjeta.

```
<?php

include('./library/core.php');

	$int = (int)$_GET['amount']; // convierte valor string a numeric

	$dataArray = array(
		'device_name' => $_GET['device_name'], // Nombre del Dispositivo
		'amount' => $int, // Valor a Cobrar
		'description' => 'Pago Presencial', // Descripcion
		'external_reference' => $_GET['nvi'], // REFERENCIA PARA IDENFICAR LA VENTA CUANDO IPN
		'cc_type' => 'debit_card' // tipo de tarjeta, puede ser tambien credit_card
	);


	$response = post($pointActive, $dataArray, $token);


?>
```
### Desactivar pago en Point

Algo molesto de trabajar con SDK y Point es que el pago no se vence si es que no fue efectuado si quiera visto, como si pasa con QR. El dispositivo queda en estado BUSSY y nos toca cancelar la orden de pago.

```
<?php

include('./library/core.php');

	$response = deletePoint($pointDelete, $_REQUEST['device_name'], $token);

?>
```