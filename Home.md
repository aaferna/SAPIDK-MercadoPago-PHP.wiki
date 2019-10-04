Te comento que estoy armando de a poco la informacion de ese SDK. Porfavor, tenme paciencia. Si encuentras algo fuera de lugar o quieres ayudarme con algo crea un Issue con el tag Idea. 

### Tal vez te interese ver [¿Como Empiezo?](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/%C2%BFComo-Empiezo%3F)

## Obtenelo

Puedes obtener este paquete simplemente descargarlo de las [Releases](https://github.com/gusgeek/SAPIDK-MercadoPago/releases/latest)

## Aclaraciones

1. En los Ejemplos [Creando un nuevo Link](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/Hyper-Link#crear-uno-nuevo-link) y [Activando un QR](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/QR#activando-un-qr), el array items puede tener mas de un elemento, solo quedaría buclearlo de alguna forma según cada proyecto. Además, si se agrega un valor en quantity mayor a 1, MercadoPago multiplicara el valor de unit_price por quantity.

2. Cada uno puede manejar el core.php de la forma que mejor le convenga, con que solo este el include de genius.php y declarado $token y $user_id sera suficiente el uso de este SDK

3. Comprendo la diferencia entre el SDK original y este proyecto, pero en pocos Kb tenemos resueltas 4 herramienta de pago por ahora. Agradecería criticas constructivas y la colaboración en el debug o lo que fuere.

4. Recomiendo que ejecuten el Ejemplo "General 1.0" bajo un servidor con PHP para la entera funcionalidad, Pueden ver mas de este ejemplo [Ingresando Aquí](https://github.com/gusgeek/SAPIDK-MercadoPago/tree/master/Ejemplos/General%201.0)

5. Errores __*400*__: Estos se pueden producir por la falta de algún dato o algún problema en el Servidor / Internet / URL, en ese caso recomiendo que verifiquen bien los datos que envían.
