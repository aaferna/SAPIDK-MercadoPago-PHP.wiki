Te comento que estoy armando de a poco la informacion de ese SDK. Porfavor, tenme paciencia. Si encuentras algo fuera de lugar o quieres ayudarme con algo. 

### Tal vez te interese ver [¿Como Empiezo?](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/%C2%BFComo-Empiezo%3F)

## Indice
+ [¿Como Empiezo?](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/%C2%BFComo-Empiezo%3F)
+ [¿Como lo hago funcionar?](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/%C2%BFComo-lo-hago-funcionar%3F)
+ Medios de Pago
  - [Hyper Link](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/Hyper-Link)
  - [Point](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/Point)
  - [QR](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/QR)
  - [Suscripciones](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/Suscripciones)
+ [Instant Pay Notification](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/IPN)

## Obtenelo

Puedes descargar este paquete mediante Composer con esta linea
`composer require gusgeek/sapidk-mercadopago:dev-master` o simplemente descargarlo de las [Releases](https://github.com/gusgeek/SAPIDK-MercadoPago/releases/latest)

Si bien, el método de integración es distinto, el código es el mismo.  

En ambos casos, recomiendo que si no utiliza `credentials.php` agregue luego del `include` los tags que requiera para autentificar o utilizar las Funciones. 

### Release directa
```
<?php

	include('./library/core.php');
	// $token = "";	
	// $user_id = "";
?>
```
### Composer:

```
<?php

	include('./vendor/autoload.php');
	// $token = "";	
	// $user_id = "";		
?>
```


## Aclaraciones

1. En los Ejemplos [Creando un nuevo Link](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/Hyper-Link#crear-uno-nuevo-link) y [Activando un QR](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/QR#activando-un-qr), el array items puede tener mas de un elemento, solo quedaría buclearlo de alguna forma según cada proyecto. Además, si se agrega un valor en quantity mayor a 1, MercadoPago multiplicara el valor de unit_price por quantity.

2. Cada uno puede manejar el core.php de la forma que mejor le convenga, con que solo este el include de genius.php y declarado $token y $user_id sera suficiente el uso de este SDK

3. Comprendo la diferencia entre el SDK original y este proyecto, pero en pocos Kb tenemos resueltas 4 herramienta de pago por ahora. Agradeceria criticas constructivas y la colaboracion en el debug o lo que fuere.

