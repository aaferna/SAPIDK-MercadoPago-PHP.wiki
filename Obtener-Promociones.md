Actualmente disponible para Argentina. Mediante una API especifica podremos obtener todas las promociones vigentes para las transacciones de Mercado Pago.

Podemos Invocar esta función mediante la Siguiente Clase

```

    SAPIDK_MP\Action::CardProm();

```

Brindando un resultado como el siguiente

```
    Array
    (
        [0] => Array
            (
                [id] => 469106c4572977ea376d7b479115addf
                [issuer] => Array
                    (
                        [id] => 2035
                        [name] => Banco de Chaco
                    )

                [max_installments] => 6
                [marketplace] => NONE
                [payment_methods] => Array
                    (
                        [0] => Array
                            (
                                [id] => master
                                [name] => Mastercard
                                [secure_thumbnail] => https://http2.mlstatic.com/storage/logos-api-admin/d00c37e0-5797-11e8-9a2d-4b2bd7b1bf77-l@2x.png
                                [thumbnail] => https://http2.mlstatic.com/storage/logos-api-admin/d00c37e0-5797-11e8-9a2d-4b2bd7b1bf77-l@2x.png
                            )

                    )

                [legals] => Promoción de hasta 6 cuotas sin interés: COSTO FINANCIERO TOTAL NOMINAL ANUAL (CFTNA) 0,00%. TASA NOMINAL ANUAL 0,00%. TASA EFECTIVA MENSUAL 0,0%. Cartera de consumo: Promoción válida en Argentina, desde el 01/11/2020 al 30/11/2020, ambas fechas inclusive, para compras realizadas a través de Mercado Libre y Mercado Pago con Tarjeta de Crédito Mastercard, emitidas en la Argentina
                [interest_deduction_by_collector] => 
                [all_total_financial_cost] => Array
                    (
                    )

                [start_date] => 2020-11-01T00:00:00.000-03:00
                [expiration_date] => 2020-11-30T23:59:58.999-03:00
                [total_financial_cost] => 
            )
    )

```