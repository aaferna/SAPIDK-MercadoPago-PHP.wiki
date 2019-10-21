Mercado Pago permite realizar una consulta de la venta mas intensa a través de la API Payments, así como también la devolución total o parcial de la transacción realizada y listar los movimientos de una cuenta.

Tengamos en cuenta que desde IPN, inicialmente, uno puede recibir la información acerca de un nuevo pago donde llegamos a recibir hasta 4 Datos que en muchos de los casos (Como las suscripciones) puede ser mas que suficientes, estos datos son:

 * Tipo de Transacción _(recurring_payment, pos_payment, regular_payment)_
 * Medio de Pago (Tarjeta, Transferencia, Efectivo)
 * Pagador 
 * Comprador 

Sin embargo mediante Payment uno puede ver el total de la información de la transacción realizada ya que es como si estuviéramos consultando desde nuestro Panel de Mercado Pago. 

Quiero aclarar esto, ya que nos es util desde el lado de desarrollo porque nos responde cuanto nos queda de la venta, datos exactos son ``net_received_amount`` (Neto recibido) y ``installment_amount`` | ``total_paid_amount`` (Total de la Transacción), no por menos importante.

También podremos consultar compras, por ejemplo que realizamos por medio de nuestra cuenta.


## Consultar un movimiento
Por medio de este, vamos a consultar un pago puntual. Teniendo el ID de la transacción es suficiente.

```
$dataArray = array(

"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
	"get" => array(
		'payment' => true,
		'id' => '5313377580'
	),

);
```

## Listar movimientos
Utilizando la función search de SAPIDK podremos listar todos los movimientos que tengamos realizados en un nuestra cuenta. Sean compras o ventas como Depositos. Esto lo podremos realizar de la siguiente forma:

```
$dataArray = array(
"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
	"get" => array(
		'search' => array(
			"payment" => true,
			"limit" => "30",
			"offset" => "0"
		),
	),
);
```
## Devoluciones

Las devoluciones funcionan de una forma sencilla, mediante una función POST la ejecutamos siempre que tengamos el ID de la Transacción, ya que sera a esa ID a la que le ejecutamos la Devolución.

Esta se ejecuta de la siguiente Forma

```
$dataArray = array(

"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",

	"post" => array(
		'refunds' => true,
		'data' = array ( 
			"payment_id" => "5318681098",
		),
	),
);
```

Dándonos la siguiente Respuesta:

```
Array
(
    [id] => 468072699
    [payment_id] => 5943814791
    [amount] => 35
    [metadata] => Array
        (
        )

    [source] => Array
        (
            [id] => 297284950
            [name] => Agustin Fernandez
            [type] => collector
        )

    [date_created] => 2019-09-24T09:41:15.665-04:00
    [unique_sequence_number] => 
    [status] => approved
)
```

En esa respuesta ya sabemos que el pago 5236314791 fue devuelto porque el status dio ``approved``
