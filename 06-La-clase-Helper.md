**Esta clase la usaremos para inicializar el token ,obtener el id y obtener la información del jugador. Y también para obtener el número de objetos destruidos desde que el jugador empezó a jugar**
***
**InitializeToken**

![](https://cdn.discordapp.com/attachments/616004065545158686/720340879143075951/unknown.png)

[Estructura de la obtención del token](https://github.com/miguel-jesus/ClickyCratesApi/wiki/2-Obtener-valores-de-la-api-con-token)
***
**GetPlayerId**

![](https://cdn.discordapp.com/attachments/616004065545158686/712807307284709466/HelperGetPla.png)
***
**GetPlayerInfo**

![](https://cdn.discordapp.com/attachments/616004065545158686/720345912508940428/HelperGetPlayInf.png)
***
**UpdatePlayerInfo**

![](https://cdn.discordapp.com/attachments/616004065545158686/720379411903545394/unknown.png)
![](https://cdn.discordapp.com/attachments/616004065545158686/720379839441535056/unknown.png)

Ahora ya podriamos volver a la clase [Player](https://github.com/miguel-jesus/ClickyCratesClient/wiki/4-La-clase-Player)
***
**UpdateBan**
Es exactamente igual que el update anterior pero con una diferencia, no recibiremos parámetros todo lo haremos recogiendo la información que hay en el Player y solo cambiaremos el estado de banned a false porque esto lo ejecutaremos solo cuando haya pasado el tiempo para el desbann del Player

![](https://cdn.discordapp.com/attachments/616004065545158686/720385079922393108/unknown.png)
![](https://cdn.discordapp.com/attachments/616004065545158686/720379839441535056/unknown.png) 
***
**Ahora dentro de la clase Helper haremos un bloque de comentario para separar y de esta forma organizar nuestras Coroutines de nuestro Helper**
***
**GetObjectsInfo**

![](https://cdn.discordapp.com/attachments/616004065545158686/717117605311283350/getobjectsinfo.png)
***

**UpdateInfoObjects**

![](https://cdn.discordapp.com/attachments/616004065545158686/717117458007195708/updateinfoObjects.png)

* A diferencia del Update de Player en este no sobreescribimos la información guardada del objeto Object ,debido a que la lógica que usaremos hacemos el Update y seguidamente el Get de la información de Object sobreescribiendolo.