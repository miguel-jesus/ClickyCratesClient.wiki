**Como comenté en el apartado de interfaz ,este apartado no muestro su desarrollo porque viene de un juego de create with code, así que solo mostraré lo que retocamos para que funcione nuestro juego como queremos.**
***
* Primero de todo añadiremos todos estos campos para lo que haremos con nuestro código.

![](https://cdn.discordapp.com/attachments/616004065545158686/717129854914658305/unknown.png)

* A continuación crearemos 4 funciones para incrementar el valor de nuestras variables int de cada objeto ,de esta forma tendremos un control de cuantos objetos y que objetos han sido destruidos

![](https://cdn.discordapp.com/attachments/616004065545158686/717131821636386816/unknown.png)
* Ahora que contamos los objetos que destruye vamos a cambiar los valores en la interfaz a tiempo real ,es decir, que cada vez que destruya un objeto se actualizará al instante.

![](https://cdn.discordapp.com/attachments/616004065545158686/720408808152760482/unknown.png)

* Ahora crearemos nuestras 2 Coroutines.
1. ObjectsInfo : en esta Coroutine llamaremos a la Coroutne de la llamada Get de Objects de nuestro Helper y rellenaremos los campos de textos de cada objeto con su puntuación.
2. UpdateObjectsInfo: simplemente llamaremos a nuestra Coroutine de Update de Objects de nuestro Helper y le pasaremos por parámetro que objetos y la cantidad que ha destruido el jugador en esta partida. 

![](https://cdn.discordapp.com/attachments/616004065545158686/717133416629403658/unknown.png)

* Y por último llamamos a estas Coroutines ¿Pero dónde? Sabemos que la de ObjectsInfo en el Start dando asi que se refrescará la información de nuestro Objects si tiene nuevos valores. En el caso del Update en la función de cuando hacemos click en el botón RestartGame

![](https://cdn.discordapp.com/attachments/616004065545158686/717135297065779261/unknown.png)