Bien, acá dependemos de cada proyecto, pero detallare las opciones que tenemos actualmente.

__Antes de continuar:__ Si nosotros miramos  los ejemplos de [Ejemplos/General 1.0](https://github.com/gusgeek/SAPIDK-MercadoPago/tree/master/Ejemplos/General%201.0) tendremos funciones basadas en formularios con __*$_GET*__ ya trabajadas para ejemplo.

Según el POST, dependemos de una función distinta en la cual ejecutaremos la consulta.

| Funcion | Accion | Elementos |
| ------ | ----------- |----------- |
| `responseid`|Ejecuta una consulta en base a un ID  | `$url, $id, $token`  |
| `responsesimple`|Ejecuta una consulta simple  | `$url, $token`  |
| `post`|Ejecuta un POST con ARRAY  | `$url, $array, $token`  |
| `deletePoint`|Exclusivo de Point, libera device_name para otro pago | `$url, $device_name, $token`  |

Mas explicito, dejare un cuadro para el desglose de funciones

+ Acción es la referencia que tenemos que usar en la función de PHP

+ POST es el dato que hay o no que enviar

+ Condicionado es aquel elemento que hay que tener en cuenta para la utilización

Todos los casos, actualmente, responden un ___JSON___ pero ya están listos para ser trabajados ya que queda preparados para parsear por Array

| Accion | POST | Funcion | Condicionado | Descripcion |
| ------ | ----------- | ----------- |----------- | ----------- |
| __$ipn__   |id|`responseid($ipn, $_REQUEST['id'], $token)`|| Recibe la notificación desde MercadoPago o la Consultamos |
| __$category__ ||`responsesimple($category, $token)`|| Obtiene las categorías autorizadas para ventas |
| __$qrlist__||`responsesimple($qrlist, $token)`|| En lista los QR's disponibles  |
|__$qrlist__ |array|`post($qrlist, $array, $token)`||Crea un nuevo QR'  |
| __$qrPost__|array|`post($qrPost.$user_id."/".$external_id, $array, $token)`|Si por URL a tener user_id y external_id| Envía la solicitud de pago al QR indicado  |
| __$devicesPoint__||`responsesimple($devicesPoint, $token)`||En lista los Points sincronizados a la Cuenta|
| __$pointActive__|array|`post($pointActive, $array, $token)`||Envía la solicitud de pago al Point indicado|
| __$pointDelete__ |device_name|`deletePoint($pointDelete, $_REQUEST['device_name'], $token)`||Elimina la solicitud de pago del Point Indicado|
| __$hlink__ |array|`post($link, $array, $token)`||Crea link de solicitud de Pago con Checkout de MP|
| __$suscriptionscreate__ |array|`post($suscriptionscreate, $array, $token)`||Crea una nueva suscripción |
| __$payment__ |id|`responseid($payment, $_REQUEST['id'], $token)`||Consulta una transacción realizada |
| __$payment__ |array|`post($payment."/".$payment_id."/refunds", $array, $token)`|Si por URL a tener payment_id|Realiza la devolución de un pago |
| __$user__ |id|`responseid($user, $_REQUEST['id'], $token)`||Consulta un user_id |

Ya tienes la base, para empezar.