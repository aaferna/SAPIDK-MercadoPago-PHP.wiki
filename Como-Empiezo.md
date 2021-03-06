
<p align="center">
<br>
  <strong>Como obtener SAPIDK Mercado Pago</strong>
</p>


## Desde Releases
Como indicamos anteriormente, SAPI-DK MP está escrito en PHP, por lo cual necesitamos un documento en tal formato. 
Luego de descargar SAPIDK MP de las Releases, podrá invocar el mismo de la siguiente forma

```
<?php

  include('./library/core.php');

?>
```

En el file _core.php_ tenemos el código necesario de este SDK para poder utilizarlo.


## Desde Composer

Recomendamos este metodo para tener el codigo mas ordenado. Puede descargar SAPIDK MP con el siguiente comando

```
composer require gusgeek/sapidk-mercadopago-php
```

Luego de la descarga, si respeta las carpetas que se crearon podra invocar SAPIDK MP de la siguiente forma

```
<?php 

	include('./vendor/autoload.php');
	$MP = new SAPIDK_MP\Action(); 

?>
```


## Requisitos

Necesitaremos el Access Token y el user_id para la utilización de la herramienta. Estas las podemos obtener, brindada por Mercado Pago, en https://www.mercadopago.com/mla/account/credentials una vez que nosotros tengamos creada una aplicación base en https://applications.mercadopago.com/ 

_Una pista:_ El `user_id` son los ultimos numeros del Token