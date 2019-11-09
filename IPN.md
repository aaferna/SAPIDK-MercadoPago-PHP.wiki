IPN o Instant Pay Notification es la herramienta que utilizaremos para que Mercado Pago o Nosotros verifiquemos un pago realizado por y mediante Mercado Pago. 
En esta oportunidad recibimos el numero de la venta por __*$_REQUEST*__

```
$dataArray = array(

"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
	"get" => array( 
		'ipn' => true,
		'id' => "264344950" 
	),

);
```

Esto, nos responde lo siguiente


```
Array
(
    [collection] => Array
        (
            [id] => 5157151402
            [site_id] => MLA
            [date_created] => 2019-09-04T10:36:36.000-04:00
            [date_approved] => 2019-09-04T10:36:38.000-04:00
            [money_release_date] => 2019-09-04T10:36:38.000-04:00
            [last_modified] => 2019-09-04T10:36:53.000-04:00
            [payer] => Array
                (
                    [id] => 147688640
                    [first_name] => Cobro recibido
                    [last_name] => en persona
                    [phone] => Array
                        (
                            [area_code] =>
                            [number] => 00000
                            [extension] =>
                        )

                    [identification] => Array
                        (
                            ...
                        )

                    [email] => ventapresencial@mercadopago.com
                    [nickname] => VENTASPRESENCIAL
                )

            [order_id] => Venta presencial
            [external_reference] => Venta presencial
            [merchant_order_id] =>
            [reason] => Venta presencial
            [currency_id] => ARS
            [transaction_amount] => 2300
            [net_received_amount] => 2133.25
            [total_paid_amount] => 2300
            [shipping_cost] => 0
            [coupon_amount] => 0
            [coupon_fee] => 0
            [finance_fee] => 0
            [discount_fee] => 0
            [coupon_id] =>
            [status] => approved
            [status_detail] => accredited
            [installments] => 1
            [issuer_id] => 688
            [installment_amount] => 2300
            [deferred_period] =>
            [payment_type] => credit_card
            [payment_method_id] => cabal
            [marketplace] => NONE
            [operation_type] => pos_payment
            [transaction_order_id] =>
            [statement_descriptor] => WWW.MERCADOPAGO.COM
            [cardholder] => Array
                (
                ...
                )

            [authorization_code] => 825136
            [marketplace_fee] => 0
            [last_four_digits] => 2589
            [deduction_schema] =>
            [refunds] => Array
                (
                )

            [amount_refunded] => 0
            [last_modified_by_admin] =>
            [api_version] => 2
            [concept_id] =>
            [concept_amount] => 0
            [collector] => Array
                (
                ...
                )

        )

)
```

Las respuestas de las funciones se puede trabajar por niveles, inicialmente agarramos  `$response` donde tendremos la respuesta de la consulta (en este caso) para ir filtrando en el array. De esta venta, nos interesa saber si fue paga o no, entonces lo que haremos es buscar _status_ donde sabremos si el resultado fue approved.


```
<?php

  echo $response['collection']['status'];

?>
```

La forma de obtener el dato, es poner entre corchetes el nivel del array y así llegar hasta lo que nos interesa obtener.  

El ejemplo de IPN, es el más sencillo, pero pueden aparecer distintos escenarios en el que será necesario manejar alguna que otra variable, aca los invito a que miren [IPN Manager](https://github.com/cheprogramaodra/SAPIDK-MercadoPago-PHP/blob/master/library/ipn.php) para que vean los tres escenarios posibles _(recurring_payment, pos_payment, regular_payment)_ y sus variables.

## Escenarios de Cobro

### regular_payment
Este escenario se presenta en los pagos realizados con QR, Compras de Mercado Libre y Links de Pago

### pos_payment
Se recibe cuando un pago se ejecuta mendiante Point

### recurring_payment
Cuando se ejecuta un cobro de Suscripcion, este es el item que recibiremos para notificarnos tal motivo

## Metodo de Pago

Utilizando la Identificacion `payment_type` y `payment_method_id` sabremos si un pago fue en Efectivo, Dinero en cuenta o Transferencia o con Tarjeta de Credito / Debito
