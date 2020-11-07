Mediante esta funcion, podremos obtener los medios de pago vigentes que nos permitira realizar transacciones en la plataforma.

Usando la siguiente clase

````

    SAPIDK_MP\Action::MethodTypes(TOKEN);

````

Obtendremos el siguiente resultado

````

    Array
    (
        [0] => Array
            (
                [id] => visa
                [name] => Visa
                [payment_type_id] => credit_card
                [status] => active
                [secure_thumbnail] => https://www.mercadopago.com/org-img/MP3/API/logos/visa.gif
                [thumbnail] => http://img.mlstatic.com/org-img/MP3/API/logos/visa.gif
                [deferred_capture] => supported
                [settings] => Array
                    (
                        [0] => Array
                            (
                                [card_number] => Array
                                    (
                                        [validation] => standard
                                        [length] => 16
                                    )

                                [bin] => Array
                                    (
                                        [pattern] => ^4
                                        [installments_pattern] => ^4
                                        [exclusion_pattern] => ^(423270|456936|493764|492115|406663|485089|480724|480460|480459|478601|487221|486665|486547|485947|478017|477169|474531|469874|457664|457308|455890|452133|452132|450811|450799|444268|441046|437999|421541|400930|421541|400930|483049|480860|480857|480852|480461|478018|492598|492597|492596|487053|486662|486587|472090|468574|468549|466904|458918|452997|452996|451696|451253|434948|417857|417856|410016|404854|404031|400440|480869|490889|409230|410352|454970|420884|476940|419080|476520|473713|473713|473227|444493|410122|405517|402789|417856|448712|453770|434541|411199|423465|434540|434542|434538|423018|488241|489634|434537|434539|434536|427156|427157|434535|434534|434533|423077|434532|434586|423001|434531|411197|443264|400276|400615|402914|404625|405069|434543|416679|405515|405516|405755|405896|405897|406290|406291|406375|406652|406998|406999|408515|410082|410083|410121|410123|410853|411849|417309|421738|423623|428062|428063|428064|434795|437996|439818|442371|442548|444060|446343|446344|446347|450412|450799|451377|451701|451751|451756|451757|451758|451761|451763|451764|451765|451766|451767|451768|451769|451770|451772|451773|457596|457665|462815|463465|468508|473710|473711|473712|473714|473715|473716|473717|473718|473719|473720|473721|473722|473725|477051|477053|481397|481501|481502|481550|483002|483020|483188|489412|492528|499859|446344|446345|446346|400448)
                                    )

                                [security_code] => Array
                                    (
                                        [length] => 3
                                        [card_location] => back
                                        [mode] => mandatory
                                    )

                            )

                    )

                [additional_info_needed] => Array
                    (
                        [0] => cardholder_name
                        [1] => cardholder_identification_type
                        [2] => cardholder_identification_number
                    )

                [min_allowed_amount] => 1
                [max_allowed_amount] => 700000
                [accreditation_time] => 2880
                [financial_institutions] => Array
                    (
                    )

                [processing_modes] => Array
                    (
                        [0] => aggregator
                    )

            )

    )


````