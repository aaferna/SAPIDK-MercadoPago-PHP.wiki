
La opción de pago por QR resulta algo muy bueno para la interacción con el cliente y los pagos digitales, la experiencia resulta practica y segura.

### Crear uno nuevo

Uno puede crear QR's desde el panel de usuario de Mercado Libre, pero no se le puede indicar un `external_id`, lo que nos hace que el QR pueda interactuar con nuestra integración.

Ahora, si uno lo desea esto se logra de la siguiente forma:

```
$dataArray = array(
"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
	"post" => array(
		'qrNuevo' => true 
		'data' => array(
			'name' => "NombredeQR/Caja", 
			'fixed_amount' => false, 
			'external_id' => "idCaja", // ID por el cual va a identificarlo internamente, le recomendamos usar mt_rand(3,20000) 
		),
	),
);
```
Mas tarde, si uno se fija en el panel de Locales o Negocios les mostrara que los QR's creados quedaran pendientes para vincular a alguna sucursal.

![qr](https://raw.githubusercontent.com/gusgeek/SAPIDK-MercadoPago-PHP/1.0-deprecate/Ejemplos/Imagenes/qr1.png)

En la Actualización [v2.2.0](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/2.2.0), se agrega la posibilidad de obtener las [Tiendas](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/wiki/Tiendas) de este modo podremos capturar el ID, si agregamos `store_id` con el ID que obtengamos en el `data` de $dataArray se vincularía automáticamente. 

Para que esto este organizado, recomiendo que los QRs se edifiquen como "Cajas", ya que MP lo idéntica así y no como accesorios como lo es con Points


### Listando QR's
Obtenemos todos los QR's (Cajas, por sucursal o global) asociados a nuestra cuenta

```
$dataArray = array(

"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",

	"developer" => array( 
		'log' => array(
			"registro" => true,
			"directorio" => ""
		),
	),

	"get" => array(
		'qr' => array(
			"list" => true,
			"limit" => "12",
			"offset" => "0"
		),
	),

);
```


### Activando un QR
Enviar la solicitud de pago, es sencillo, primero tenemos que tener identificado cual QR necesitamos utilizar. luego de eso, indicar el monto y el nombre de el/los artículos.

```

$dataArray = array(

"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
	"post" => array(
		'qrPost' => true, 
		'data' => array (
		  // 'external_reference' => $referenciainterna,
		  // 'notification_url' => "",
		  'items' =>
			array (
			    0 =>
			    array (
			      'title' => "titulodelaventa",
			      'currency_id' => 'ARS',
			      'unit_price' => 123, 
			      'quantity' => 1,
			    ),
			),
		),

		'external_id' => "erfc3", // id del qr

	),
);
```

### Referencias

#### fixed_amount

`fixed_amount` está pensado para tener dos métodos de venta o de aplicación 100% distintos, si el valor queda en *__true__* logras que únicamente vos indiques que tiene que pagar el cliente en cualquier momento del escenario y me refiero a escenario ya que Mercado Pago, una vez que escaneas el QR, te menciona "Indícale al vendedor que ya escaneaste el QR", sea antes o después de ese mensaje, el QR esperara que vos ingreses el pago por *__POST__* y si es *__false__* el cliente o vos podrán ingresar el valor a cobrar, la diferencia es que si el cliente pone el precio no tendrás "external_reference", pero si lo mandas por la funcion si, por lo que de esa forma tendrá el retorno y el estado del pago. 

Ref: [issue #1](https://github.com/gusgeek/SAPIDK-MercadoPago/issues/1)