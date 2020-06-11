**En el paso anterior hemos visto que creamos la estructura de los mensajes de error ,pues ahora crearemos esos objetos de error y recogeremos el mensaje.**

* Primero de todo crearemos una función para indicarle donde verá el usuario el mensaje de error.

![](https://cdn.discordapp.com/attachments/616004065545158686/720550462276894750/unknown.png)

* Ahora en la Coroutine RegisterUser del Script Register, en la exception montaremos nuestro mensaje de error. Luego recogeremos de este objeto el mensaje de error y se lo pasaremos a la función que se encargará de mostrarlo al usuario

![](https://cdn.discordapp.com/attachments/616004065545158686/720551277473431552/unknown.png)

       le indicamos la posición 1 que es donde guarda el mensaje de email is taken,podemos verlo en el paso anterior en la captura de como se ve el objeto que envia la Api

* Ahora en la Coroutine InitializeToken Script Helper, en la exception montaremos nuestro mensaje de error cuando intentamos hacer login. Luego recogeremos de este objeto el mensaje de error y se lo pasaremos a la función que se encargará de mostrarlo al usuario

![](https://cdn.discordapp.com/attachments/616004065545158686/720552531037782016/unknown.png)