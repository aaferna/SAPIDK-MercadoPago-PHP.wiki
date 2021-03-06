### Activando un QR
Enviar la solicitud de pago, es sencillo, primero tenemos que tener identificado cual QR necesitamos utilizar. luego de eso, indicar el monto y el nombre de el/los artículos.

***Por defecto, la orden del QR expira a los 10 minutos de ser creada o automáticamente al ser cerrada.***

```

    $dataArray = array (

        'external_reference' => "NombredeQR/Caja", 
        'notification_url' => "http://ejemplo.com/ipn",  // si es true EL CLIENTE INGRESA EL MONTO, si es false el monto lo indicamos nosotros
        'items' => array (
            0 => array (
                'id' => '', // identificador del articulo
                'currency_id' => 'ARS', // Podrán Obtener las Monedas invocando $MP->Currencies();
                'title' => 'Articulo de Ejemplo',
                'picture_url' => '', // HTTP a foto
                'description' => '', // descripcion si corresponde
                'category_id' => 'services', // Podrán Obtener las categorías invocando $MP->Categories();
                'quantity' => 1,
                'unit_price' => 150,
            ),
        ),

    );

    $credentials = array (

        'user_id' => "654654654", 
        'external_id' => "321651",  // ID de la Caja, indicado en la creacion

    );
        

    $MP->QRActive($dataArray, $credentials, TOKEN);

```