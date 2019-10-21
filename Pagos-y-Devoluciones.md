Mercado Pago permite realizar una consulta de la venta mas intensa a través de la API Payments, así como también la devolución total o parcial de la transacción realizada.

## Difrerencia entre Payment e IPN

Desde IPN inicialmente uno puede recibir la información acerca de un nuevo pago, donde llegamos a recibir hasta 4 Datos que en muchos de los casos (Como las suscripciones) puede ser mas que suficientes, estos datos son.

 * Tipo de Transacción _(recurring_payment, pos_payment, regular_payment)_
 * Medio de Pago (Tarjeta, Transferencia, Efectivo)
 * Pagador 
 * Comprador 

Sin embargo mediante Payment uno puede ver el total de la información de la transacción realizada ya que es como si estuviéramos consultando desde nuestro Panel de Mercado Pago, nos es util desde el lado de desarrollo porque nos responde cuanto nos queda de la venta, datos exactos son ``net_received_amount`` (Neto recibido) y ``installment_amount`` | ``total_paid_amount`` (Total de la Transacción).

también podremos consultar compras, por ejemplo que realizamos por medio de nuestra cuenta.


## ¿Como uso Payment?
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

Nos respondera un ``array`` escalable como cualquier otra consulta de este SDK, un ejemplo seria:
```
Array
(
    [acquirer] => 
    [acquirer_reconciliation] => Array
        (
        )

    [additional_info] => Array
        (
        )

    [authorization_code] => 585817
    [binary_mode] => 
    [call_for_authorize_id] => 
    [captured] => 1
    [card] => Array
        (
            [cardholder] => Array
                (
                    [identification] => Array
                        (
                            [number] => 68574850
                            [type] => DNI
                        )

                    [name] => MONICA P LINDA
                )

            [date_created] => 2019-09-17T10:59:04.000-04:00
            [date_last_updated] => 2019-09-17T11:15:05.000-04:00
            [expiration_month] => 1
            [expiration_year] => 2023
            [first_six_digits] => 585740
            [id] => 8758585462
            [last_four_digits] => 0000
        )

    [collector_id] => 285744950
    [counter_currency] => 
    [coupon_amount] => 0
    [currency_id] => ARS
    [date_approved] => 2019-09-17T11:20:04.000-04:00
    [date_created] => 2019-09-17T11:20:00.000-04:00
    [date_last_updated] => 2019-09-17T12:53:54.000-04:00
    [date_of_expiration] => 
    [deduction_schema] => 
    [description] => Reparando - Lite
    [differential_pricing_id] => 
    [external_reference] => 1488
    [fee_details] => Array
        (
            [0] => Array
                (
                    [amount] => 0.73
                    [fee_payer] => collector
                    [type] => mercadopago_fee
                )

        )

    [id] => 52765464117
    [installments] => 1
    [issuer_id] => 3
    [live_mode] => 1
    [marketplace_owner] => 
    [merchant_account_id] => 
    [merchant_number] => 
    [metadata] => Array
        (
            [preapproval_id] => 0f78ceaef8ec40bf88f2cfe28f2aa9f1
            [authorized_payment_id] => 3548126080
        )

    [money_release_date] => 2019-09-17T11:20:04.000-04:00
    [money_release_schema] => 
    [notification_url] => 
    [operation_type] => recurring_payment
    [order] => Array
        (
        )

    [payer] => Array
        (
            [email] => 
            [entity_type] => 
            [first_name] => 
            [id] => 485478589
            [identification] => Array
                (
                )

            [last_name] => 
            [operator_id] => 
            [phone] => Array
                (
                )

            [type] => registered
        )

    [payment_method_id] => master
    [payment_type_id] => credit_card
    [pos_id] => 
    [processing_mode] => aggregator
    [refunds] => Array
        (
            [0] => Array
                (
                    [amount] => 10
                    [date_created] => 2019-09-17T12:53:47.000-04:00
                    [id] => 429856457
                    [metadata] => Array
                        (
                        )

                    [payment_id] => 5274582117
                    [source] => Array
                        (
                            [id] => 264745850
                            [name] => Agustin Fernandez
                            [type] => collector
                        )

                    [status] => approved
                    [unique_sequence_number] => 989660854718794
                )

        )

    [shipping_amount] => 0
    [sponsor_id] => 
    [statement_descriptor] => MERCADOPAGO - TULOCAL
    [status] => refunded
    [status_detail] => refunded
    [store_id] => 
    [taxes_amount] => 0
    [transaction_amount] => 10
    [transaction_amount_refunded] => 10
    [transaction_details] => Array
        (
            [acquirer_reference] => 
            [external_resource_url] => 
            [financial_institution] => 
            [installment_amount] => 10
            [net_received_amount] => 9.27
            [overpaid_amount] => 0
            [payable_deferral_period] => 
            [payment_method_reference_id] => 989660785518776
            [total_paid_amount] => 10
        )

)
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
