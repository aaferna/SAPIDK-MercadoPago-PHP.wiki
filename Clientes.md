Mediante el SDK podremos crear una cartera de Clientes para luego asociarlos a pagos o asociar tarjetas de credito o debito para cobrar pagos sin CVV (Lo que seria la nueva version de Suscripciones)

### Crear un Cliente

```
$dataArray = array(

		"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
	        "user_id" => "264334950",
			"post" => array(
				'customers' =>  array(
					'create' => true
				),
				'data' => array(
					"email" => "agustinalejandrofernandez@mail.com.ar",
					"first_name" => "agustin",
					"last_name" => "fernandez",
					"phone" => array(
						"area_code" => "11",
						"number" => "23923157",
					),

					"identification"=> array(
						"type" => "DNI",
						"number" => "34684457",
					),
				),
			),
		);
```

Luego, nos devolvera un array como el siguiente donde nos manejaremos con el ID que otorgue, los campos que nos deje como `null` o vacios son completables por nosotros mediante el ARRAY

```
Array
(
    [id] => 480129164-wurI4cJbzluMXw
    [email] => agustinalejandrofernandez@mail.com.ar
    [first_name] => agustin
    [last_name] => fernandez
    [phone] => Array
        (
            [area_code] => 11
            [number] => 23923157
        )

    [identification] => Array
        (
            [type] => DNI
            [number] => 34684457
        )

    [address] => Array
        (
            [id] => 
            [zip_code] => 
            [street_name] => 
            [street_number] => 
        )

    [date_registered] => 
    [description] => 
    [date_created] => 2019-10-15T11:53:02.840-04:00
    [date_last_updated] => 
    [metadata] => Array
        (
        )

    [default_card] => 
    [default_address] => 
    [cards] => Array
        (
        )

    [addresses] => Array
        (
        )

    [live_mode] => 1
)
```

### Buscar Cliente por ID

Indicando el metodo informamos el ID a buscar y obtendremos el ARRAY anterior

```
$dataArray = array(

	"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
	"user_id" => "264334950",
		"get" => array(
			'customers' =>  array(
				"client" => true,
			),
			'id' => "116145032-LGoQXCOsd0NLF5",
		),
	);
```

### Listar todos los Clientes

```
$dataArray = array(

	"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
	"user_id" => "264334950",
		"get" => array(
			'customers' =>  array(
				'search' => true
			),
		),
	);
```

### Eliminar Cliente

Usando el ID generado, lo indicamos para eliminar explícitamente ese usuario, nos responderá un array con los mismos datos como si una consulta o creacion se tratase

```
$dataArray = array(

"accessToken" => "APP_USR-1864213086135942-012340-8b0cb3af04c2567f7bb8d09779aefba5-264334950",
"user_id" => "264334950",
	"delete" => array(
		'customers' =>  "116145032-LGoQXCOsd0NLF5"
	),
);
```