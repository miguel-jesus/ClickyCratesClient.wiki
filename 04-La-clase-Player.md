**Ahora nos vamos a centrar en nuestra clase Player.**

![](https://cdn.discordapp.com/attachments/616004065545158686/712796305034051625/PlayerScript.png)

![](https://cdn.discordapp.com/attachments/616004065545158686/712796624279306250/contiuacionPlayerScr.png)

![](https://cdn.discordapp.com/attachments/616004065545158686/716215989599207424/playerCosas.png)

![](https://cdn.discordapp.com/attachments/616004065545158686/720318806102245406/unknown.png)

* Se llama a **Awake()** cuando se carga la instancia del script.
  Awake se usa para inicializar cualquier variable o estado del juego antes de que comience el juego.

![](https://cdn.discordapp.com/attachments/616004065545158686/716223961200853002/awake.png)

* Ahora crearemos una función que se complementará con el Update que haremos en la clase Helper,para evitar cualquier conflicto volver después del paso de la coroutine del Update. [Ir al paso previo](https://github.com/miguel-jesus/ClickyCratesClient/wiki/5-La-clase-Helper). Dicho esto ,prosigamos con esta función **OnApplicationQuit()** que nos proporciona Unity. Esta función nos ayuda a realizar determinadas cosas antes de que se cierre completamente la aplicación, entonces lo que hacemos aquí es decirle que nos actualice el estado del jugador a IsOnline false para saber que se ha desconectado. En resumen sería lo mismo que hacemos en el logout pero de esta forma nos aseguremos que si clican el botón de Quit o cierren el juego con un alt+F4 o en la X actualicemos a un estado offline.

![](https://cdn.discordapp.com/attachments/616004065545158686/720320983193485332/onappquit.png)

* Por último solo nos falta añadir este Script que hemos creado a un Empty Object que crearemos llamado Player y añadirle este
Script

![](https://cdn.discordapp.com/attachments/616004065545158686/712798232199036998/ba270372849f7a6208256e7dbab9e97d.gif)