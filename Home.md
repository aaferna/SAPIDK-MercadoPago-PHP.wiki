Te comento que estoy armando de a poco la información de ese SDK. Porfavor, tenme paciencia. Si encuentras algo fuera de lugar o quieres ayudarme con algo crea un Issue con el tag Idea. 

## Obtenerlo

Puedes obtener este paquete simplemente descargarlo de las [Releases](https://github.com/gusgeek/SAPIDK-MercadoPago/releases/latest)

## Deprecate
Podes ver e interactuar con nuestra version 1.0 viendo el [repositorio deprecate](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/tree/1.0-deprecate)

## Aclaraciones

1. En los Ejemplos [Creando un nuevo Link](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/Hyper-Link#crear-uno-nuevo-link) y [Activando un QR](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/QR#activando-un-qr), el array items puede tener mas de un elemento, solo quedaría buclearlo de alguna forma según cada proyecto. Además, si se agrega un valor en quantity mayor a 1, MercadoPago multiplicara el valor de unit_price por quantity.

2. Comprendo la diferencia entre el SDK original y este proyecto, pero en pocos Kb tenemos resueltas 4 herramienta de pago por ahora. Agradecería criticas constructivas y la colaboración en el debug o lo que fuere.

3. Errores __*400*__: Estos se pueden producir por la falta de algún dato o algún problema en el Servidor / Internet / URL, en ese caso recomiendo que verifiquen bien los datos que envían.

4. A partir de la version 2.4.0, las respuestas que se obtengan bajo la función `sapidk_mp` vendran condicionadas  con el metodo que se utilizo.
