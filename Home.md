Comento que estoy armando de a poco la información de ese SDK. Porfavor, les solicito paciencia. Si encuentras algo fuera de lugar o quieres ayudarme con algo crea un Issue con el tag Idea. 

## Obtenerlo

Puedes obtener este paquete simplemente descargarlo de las [Releases](https://github.com/gusgeek/SAPIDK-MercadoPago/releases/latest)

## Versiones Deprecate
### [v1.0](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/tree/1.0-deprecate)
Queda deprecate debido a la metodología de uso. Se puede [descargar y usar](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/1.2.2) siguiendo [la documentacion](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/blob/1.0-deprecate/documentation.html) agradada, no la WIKI ya que vincula a la versión 2.0.

### [v2.0](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/tree/2.0-deprecate)
Queda deprecate debido a la metodología de uso. Se puede [descargar y usar](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/releases/tag/2.4.2) siguiendo [la documentacion](https://github.com/gusgeek/SAPIDK-MercadoPago-PHP/tree/2.0-deprecate/Documentacion) agradada, no la WIKI ya que vincula a la versión 3.0.



## Aclaraciones

1. En los Ejemplos [Creando un nuevo Link](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/Hyper-Link#crear-uno-nuevo-link) y [Activando un QR](https://github.com/gusgeek/SAPIDK-MercadoPago/wiki/QR#activando-un-qr), el array items puede tener mas de un elemento, solo quedaría buclearlo de alguna forma según cada proyecto. Además, si se agrega un valor en quantity mayor a 1, MercadoPago multiplicara el valor de unit_price por quantity.

2. Comprendo la diferencia entre el SDK original y este proyecto, pero en pocos Kb tenemos resueltas 4 herramienta de pago por ahora. Agradecería criticas constructivas y la colaboración en el debug o lo que fuere.

3. Errores __*400*__: Estos se pueden producir por la falta de algún dato o algún problema en el Servidor / Internet / URL, en ese caso recomiendo que verifiquen bien los datos que envían.

4. A partir de la version 2.4.0, las respuestas que se obtengan bajo la función `sapidk_mp` vendran condicionadas  con el metodo que se utilizo.
