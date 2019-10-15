
Como indicamos anteriormente, SAPI-DK MP está escrito en PHP, por lo cual necesitamos un documento en tal formato con un include a core.php


```
<?php

	include('./library/core.php');

?>
```

En el file _core.php_ tenemos el codigo necesario de este SDK para poder utilizarlo.

Necesitaremos el Access Token y el user_id para la utilización de la herramienta. Estas las podemos obtener, brindada por Mercado Pago, en https://www.mercadopago.com/mla/account/credentials una vez que nosotros tengamos creada una aplicación base en https://applications.mercadopago.com/ 

_Una pista:_ El `user_id` son los ultimos numeros del Token


La forma de empezar a trabajar es de la siguiente manera:

```
$dataArray = array(

	"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
	"user_id" => "264344950",
		"get" => array( 
			'user' => true,
			'id' => "264334950" 
		),

);

print_r(sapidk_mp($dataArray));
```


Continua con [¿Como lo hago funcionar?](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/%C2%BFComo-lo-hago-funcionar%3F)