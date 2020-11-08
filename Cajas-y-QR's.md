Cajas, hace referencia a la unificación de cobros por lo que literalmente resulta ser una "Caja por Tienda". La opción de pago por QR, es en realidad "Cajas". Es desde aquí, donde podremos acentuar los pagos de POINT y QR esa manera tendremos dividido y controlados los cobros por cada una de ellas, siendo también un filtro de búsqueda.

### Crear una nueva Caja / QR

Al Crear una nueva Caja, se le tiene que indicar una Tienda de referencia a la que va a estar vinculado. Por ahora es algo omitible, pero lo correcto es asignárselo de entrada. Para esto, pueden ver la sección de [Tiendas en la Wiki](https://github.com/cheprogramadora/SAPIDK-MercadoPago-PHP/wiki/Tiendas) para más información. 

Para que esto este organizado, recomiendo que los QRs se edifiquen como "Caja X" donde X puede ser el Nombre que le quieran indicar o un número, ya que MP lo idéntica así y no como accesorios como lo es con Points. 

Al crear una caja, se creara un QR cual será vinculado, (o no, como mencione anteriormente), a una tienda; Esto se logra de la siguiente forma:

```

	$data = array (

		'name' => "NombredeQR/Caja", 
		'fixed_amount' => false,  // si es false EL CLIENTE INGRESA EL MONTO, si es true el monto lo indicamos nosotros
		// 'store_id' => "idstore",  Identificador de la sucursal a la que pertenece el Punto de Venta, es omitible
		'external_id' => mt_rand(3,20000), // Identificador único de la caja definido por el integrador, le recomendamos usar mt_rand(3,20000) 

	);


	SAPIDK_MP\Action::NewBox($data, TOKEN);

```
Mas tarde, si uno se fija en el panel de Locales o Negocios les mostrara que las Cajas creadas quedaran pendientes para vincular a alguna sucursal, si es que no se especifico `store_id`

<p align="center">
  <img  src="https://i.imgur.com/62nw492.png">
</p>

### Listando Cajas y QR
Obtenemos todos los QR's (Cajas, por sucursal o global) asociados a nuestra cuenta

```
	
	SAPIDK_MP\Action::GetBox(TOKEN);

```