
Como indicamos anteriormente, SAPI-DK MP está escrito en PHP, por lo cual necesitamos un documento en tal formato con un include a core.php


```
<?php

	include('./library/core.php');

?>
```

En el file _core.php_ tenemos las líneas iniciales en el orden qué deben ser cargadas secuencialmente, estas son genius.php y credentials.php

En _genius.php_ encontraras los Links a la API de Mercado Pago y sus Funciones en PHP para poder ejecutar las consultas.  

En _credentials.php_ se cargará el Access Token y el user_id para la utilización de la herramienta, brindada por Mercado Pago en https://www.mercadopago.com/mla/account/credentials una vez que nosotros tengamos creada una aplicación base en https://applications.mercadopago.com/

_Una pista:_ El `user_id` son los ultimos numeros del Token

Si no utiliza `credentials.php` agregue luego del `include` los tags que requiera para autentificar o utilizar las Funciones. 

### Release directa
```
<?php

	include('./library/core.php');
	 $token = "";	
 $user_id = "";
?>
```

Continua con [¿Como lo hago funcionar?](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/%C2%BFComo-lo-hago-funcionar%3F)