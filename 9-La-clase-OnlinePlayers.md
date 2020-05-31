En esta clase queremos obtener la información de todos los jugadores y como en la API ya hemos creado ese EndPoint ahora toca recuperarlo ,pero no es tan simple debido a que es una lista de jugadores y no solo un jugador lo que nos devuelve.

![](https://cdn.discordapp.com/attachments/616004065545158686/716348812146507857/GetOnlinePlayerInfo.png)

A parte de obtener la información queremos que se actualice cada 3 segundos para saber que jugadores han estado Online

![](https://cdn.discordapp.com/attachments/616004065545158686/716348750775451778/refresh.png)

Con el **WaitForSeconds** le ponemos un bloqueo de tal forma que tardará ,en este caso, unos 3 segundos en la siguiente vuelta del bucle y por lo tanto significará que tardará 3 segundos en volver a llamar a nuestra Coroutine de la obtención de información de los jugadores.