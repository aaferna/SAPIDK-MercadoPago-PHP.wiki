
Como indicamos anteriormente, SAPI-DK MP está escrito en PHP, por lo cual necesitamos un documento en tal formato con un include a core.php


```
<?php

	include('./library/core.php');

?>
```

En el file _core.php_ tenemos el codigo necesario de este SDK para poder utilizarlo.

Necesitaremos el Access Token y el user_id para la utilización de la herramienta. Estas las podemos obtener, brindada por Mercado Pago, en https://www.mercadopago.com/mla/account/credentials una vez que nosotros tengamos creada una aplicación base en https://applications.mercadopago.com/ 

_Una pista:_ El `user_id` son los ultimos numeros del Token

Continua con [¿Como lo hago funcionar?](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/%C2%BFComo-lo-hago-funcionar%3F)