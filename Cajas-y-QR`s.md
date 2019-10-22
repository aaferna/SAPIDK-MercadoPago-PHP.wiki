Cajas, hace referencia a la unificacion de cobros por lo que literalmente resulta ser una "Caja por Tienda". La opción de pago por QR, es en realidad "Cajas". Es desde aqui, donde podremos acentuar los pagos de POINT y QR esa manera tendremos dividido y controlados los cobros por cada una de ellas, siendo tambien un filtro de busqueda.

### Crear una nueva Caja / QR

Al Crear una nueva Caja, se le tiene que indicar una Tienda de referencia a la que va a estar vinculado. Por ahora es algo omitible, pero lo correcto es asignárselo de entrada. Para esto, pueden ver la sección de [Tiendas en la Wiki](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/wiki/Tiendas) para más información. 

Para que esto este organizado, recomiendo que los QRs se edifiquen como "Caja X" donde X puede ser el Nombre que le quieran indicar o un número, ya que MP lo idéntica así y no como accesorios como lo es con Points. 

Al crear una caja, se creara un QR cual sera vinculado, (o no, como mencione anteriormente), a una tienda; Esto se logra de la siguiente forma:

```
$dataArray = array(
"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
	"post" => array(
		'qrNuevo' => true, 
		'data' => array(
			'name' => "NombredeQR/Caja", 
			'fixed_amount' => false, 
			'store_id' => "idstore", // omitible si no lo tienen, solo borrar la linea 
			'external_id' => "idCaja", // ID por el cual va a identificarlo internamente, le recomendamos usar mt_rand(3,20000) 
		),
	),
);
```
Mas tarde, si uno se fija en el panel de Locales o Negocios les mostrara que las Cajas creadas quedaran pendientes para vincular a alguna sucursal, si es que no se especifico `store_id`

![qr](https://raw.githubusercontent.com/gusgeek/SAPIDK-MercadoPago-PHP/1.0-deprecate/Ejemplos/Imagenes/qr1.png)




### Listando QR's
Obtenemos todos los QR's (Cajas, por sucursal o global) asociados a nuestra cuenta

```
$dataArray = array(
"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
	"get" => array(
		'search' => array(
			"qr" => true,
			"limit" => "30",
			"offset" => "0"
		),
	),
);
```


### Activando un QR
Enviar la solicitud de pago, es sencillo, primero tenemos que tener identificado cual QR necesitamos utilizar. luego de eso, indicar el monto y el nombre de el/los artículos.

***Por defecto, la orden del QR expira a los 10 minutos de ser creada o automáticamente al ser cerrada.***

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
### Eliminar una Orden de Pago
Mediante el siguiente, se puede anular un cobro a un QR. El mismo ***no respondera ningun valor***

```
$dataArray = array(
"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
	"delete" => array(
		'qr' =>  "6007"
	),
);
```
### Referencias

#### fixed_amount

`fixed_amount` está pensado para tener dos métodos de venta o de aplicación 100% distintos, si el valor queda en *__true__* logras que únicamente vos indiques que tiene que pagar el cliente en cualquier momento del escenario y me refiero a escenario ya que Mercado Pago, una vez que escaneas el QR, te menciona "Indícale al vendedor que ya escaneaste el QR", sea antes o después de ese mensaje, el QR esperara que vos ingreses el pago por *__POST__* y si es *__false__* el cliente o vos podrán ingresar el valor a cobrar, la diferencia es que si el cliente pone el precio no tendrás "external_reference", pero si lo mandas por la funcion si, por lo que de esa forma tendrá el retorno y el estado del pago. 

Ref: [issue #1](https://github.com/gusgeek/SAPIDK-MercadoPago/issues/1)