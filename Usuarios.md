Con esta herramienta, podemos obtener información sobre los usuarios de MercadoLibre. Los atributos privados se muestran solo si el usuario está autenticado y autorizado.

Es una forma mas de verificar y tener mas completo un perfil de usuarios. Si bien, para poder realizarlo tenemos que tener un User ID, se puede conseguir fácilmente usando este SDK mediante IPN (``$response['collection']['payer']['id']``) o por Payment (``$response['payer']['id']``)

Este se puede ejecutar de la siguiente manera

```
$dataArray = array(

"accessToken" => "APP_USR-1512413086135942-081220-8b0cb3af04c2567f7bb8d09779aefba5-264344950",
"user_id" => "264344950",
	"get" => array( 
		'user' => true,
		'id' => "264344950" 
	),

);
```

Este nos responderá un ``array`` de la siguiente forma
```
Array
(
    [id] => 1
    [nickname] => NICTRAFFICGENER1
    [registration_date] => 2011-09-05T12:00:00.000-04:00
    [country_id] => CL
    [address] => Array
        (
            [city] => 
            [state] => 
        )

    [user_type] => normal
    [tags] => Array
        (
            [0] => normal
            [1] => test_user
            [2] => mshops
        )

    [logo] => 
    [points] => 0
    [site_id] => MLC
    [permalink] => http://perfil.mercadolibre.cl/NICTRAFFICGENER1
    [seller_reputation] => Array
        (
            [level_id] => 
            [power_seller_status] => 
            [transactions] => Array
                (
                    [canceled] => 0
                    [completed] => 0
                    [period] => historic
                    [ratings] => Array
                        (
                            [negative] => 0
                            [neutral] => 0
                            [positive] => 0
                        )

                    [total] => 0
                )

        )

    [buyer_reputation] => Array
        (
            [tags] => Array
                (
                )

        )

    [status] => Array
        (
            [site_status] => deactive
        )

)
```

### Metodo de empleo recomendado

Si bien, esta utilidad al momento de emplearla no ofrece mucho, nos puede servir para comprobar que la cuenta que ingresemos para trabajar con nuestra integración, sea la correcta. 

¿Que quiero decir?: Al momento de comprobar nuestro user_id y token, nos devuelve toda nuestra información detallada, con etiquetas que nos puede llegar a ser de utilidad como verificación de registro o nivel de la cuenta.

Dejo un ejemplo
```
Array
(
    [id] => 234024450
    [nickname] => CALIBURNUSCOMPUTACION
    [registration_date] => 2017-07-14T10:00:10.000-04:00
    [first_name] => Agustin
    [last_name] => Fernandez
    [gender] => 
    [country_id] => AR
    [email] => estoesunmail@tiendacomputacion.com
    [identification] => Array
        (
            [number] => 3323257
            [type] => DNI
        )

    [address] => Array
        (
            [address] => Artigas 4949
            [city] => Villa Ballester
            [state] => AR-B
            [zip_code] => 1653
        )

    [phone] => Array
        (
            [area_code] => 
            [extension] => 
            [number] => +54 1598273245
            [verified] => 
        )

    [alternative_phone] => Array
        (
            [area_code] => 
            [extension] => 
            [number] => 
        )

    [user_type] => normal
    [tags] => Array
        (
            [0] => normal
            [1] => user_info_verified
            [2] => messages_as_seller
            [3] => messages_as_buyer
        )

    [logo] => 
    [points] => 42
    [site_id] => MLA
    [permalink] => http://perfil.mercadolibre.com.ar/CALIBURNUSCOMPUTACION
    [shipping_modes] => Array
        (
            [0] => custom
            [1] => not_specified
            [2] => me2
        )

    [seller_experience] => ADVANCED
    [bill_data] => Array
        (
            [accept_credit_note] => Y
        )

    [seller_reputation] => Array
        (
            [level_id] => 4_light_green
            [power_seller_status] => 
            [transactions] => Array
                (
                    [canceled] => 1
                    [completed] => 14
                    [period] => historic
                    [ratings] => Array
                        (
                            [negative] => 0
                            [neutral] => 0
                            [positive] => 1
                        )

                    [total] => 15
                )

            [metrics] => Array
                (
                    [sales] => Array
                        (
                            [period] => 60 months
                            [completed] => 14
                        )

                    [claims] => Array
                        (
                            [period] => 60 months
                            [rate] => 0
                        )

                    [delayed_handling_time] => Array
                        (
                            [period] => 60 months
                            [rate] => 0
                        )

                    [cancellations] => Array
                        (
                            [period] => 60 months
                            [rate] => 0
                        )

                )

        )

    [buyer_reputation] => Array
        (
            [canceled_transactions] => 0
            [tags] => Array
                (
                )

            [transactions] => Array
                (
                    [canceled] => Array
                        (
                            [paid] => 
                            [total] => 
                        )

                    [completed] => 
                    [not_yet_rated] => Array
                        (
                            [paid] => 
                            [total] => 
                            [units] => 
                        )

                    [period] => historic
                    [total] => 
                    [unrated] => Array
                        (
                            [paid] => 
                            [total] => 
                        )

                )

        )

    [status] => Array
        (
            [billing] => Array
                (
                    [allow] => 1
                    [codes] => Array
                        (
                        )

                )

            [buy] => Array
                (
                    [allow] => 1
                    [codes] => Array
                        (
                        )

                    [immediate_payment] => Array
                        (
                            [reasons] => Array
                                (
                                )

                            [required] => 
                        )

                )

            [confirmed_email] => 1
            [shopping_cart] => Array
                (
                    [buy] => allowed
                    [sell] => allowed
                )

            [immediate_payment] => 
            [list] => Array
                (
                    [allow] => 1
                    [codes] => Array
                        (
                        )

                    [immediate_payment] => Array
                        (
                            [reasons] => Array
                                (
                                )

                            [required] => 
                        )

                )

            [mercadoenvios] => not_accepted
            [mercadopago_account_type] => personal
            [mercadopago_tc_accepted] => 1
            [required_action] => 
            [sell] => Array
                (
                    [allow] => 1
                    [codes] => Array
                        (
                        )

                    [immediate_payment] => Array
                        (
                            [reasons] => Array
                                (
                                )

                            [required] => 
                        )

                )

            [site_status] => active
            [user_type] => simple_registration
        )

    [secure_email] => m12312.3123fjb@mail.mercadolibre.com
    [company] => Array
        (
            [brand_name] => Tienda Computacion
            [city_tax_id] => 
            [corporate_name] => FERNANDEZ AGUSTIN ALEJANDRO
            [identification] => 2033232570
            [state_tax_id] => 2033232570
            [soft_descriptor] => TIENDACOMPU
        )

    [credit] => Array
        (
            [consumed] => 0
            [credit_level_id] => MLA1
            [rank] => payer
        )

    [context] => Array
        (
            [device] => web-desktop
            [flow] => normal
            [registration_level] => completed
            [source] => mercadolibre
        )

    [thumbnail] => Array
        (
            [picture_id] => 934359-MLA32025557454_082019
            [picture_url] => https://mla-s2-p.mlstatic.com/934359-MLA32025557454_082019-O.jpg
        )

)

```