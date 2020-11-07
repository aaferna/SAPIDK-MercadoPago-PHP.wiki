<b> En Mercado Pago disponemos de distintas API's que son las que utilizamos en este SDK para poder trabajar con ellos. En forma simple, todas las funciones son parecidas en su codificación, variando algún dato a ingresar. </b>

La Lina central de este SDK es la siguiente


```
<?php 

  include("./library/core.php");
  SAPIDK_MP\Action:: <FUNCION A ACCIONAR> (dataArray, token);

?>
```

Siempre invocaremos a SAPIDK con **SAPIDK_MP\Action**, es nuestro punto de partida. Dependerá que función utilizaremos para saber como continuar.

Otra forma de iniciar y accionar el SDK es instando a la clase de la siguiente forma.


```
<?php 

  include("./library/core.php");

   $MP = new SAPIDK_MP\Action(); 
   $MP-> <FUNCION A ACCIONAR> (dataArray, token);

?>
```

En los Ejemplos, trabajaremos con el primer ejemplo, tengamos en cuenta que la respuesta que nos entregara será un JSON que luego trabajaremos según las necesidades.