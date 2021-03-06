
Muy similar a Hyper Link, con la diferencia de que elegiremos cuando se cobra, nos devolverá una URL (que se puede ver en el Panel de Mercado Pago), con el que podremos asociar nuestros clientes a el plan de suscripción que crearemos

```

    $data = array (

        'reason' => 'Prueba',
        'collector_id' => 264344951,
        'status' => 'active',
        'back_url' => 'https://www.suscripcion.com.ar/',
        'external_reference' => 1212, // referencia interna
        'payer_email' => "hola@test.com",
        'auto_recurring' => array(
            'frequency' => 30, // frecuencia de cobro
            'frequency_type' => "days", // se cobraria cada dia o mes segun frequency
            'transaction_amount' => 10, // monto a cobrar
            'currency_id' => "ARS", // moneda con la que se cobrar
            'debit_date' => 1, // que dia del mes se cobra

        ),

    );



    $MP->RecurrentCreator($data, TOKEN);

```

<p align="center">
 <b>EN CONSTRUCCION</b>
</p>
