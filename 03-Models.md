**Para hacer nuestro registro y login y tener la autorización para poder ver todo necesitamos 4 modelos o clases serializables : AspNetUserRegister, AuthorizationToken,PlayerSerializable y LoginSerializable. Crearemos un quinto modelo llamado PlayerSerializableList para cuando recibamos la información de varios jugadores. Y finalmente tres modelos más:
ObjectsSerializable ,MessagesSerializable y MessagesSerializableList para poder recoger nuestro objetos Json y en el
caso del List para cuando recuperemos una lista de tipo MessagesSerializable de la base de datos**

***

En el **AspNetUserRegister** si recordamos como registrabamos a un usuario en postman veremos que los campos son los mismos

![](https://cdn.discordapp.com/attachments/616004065545158686/712783303266009139/aspnet.png)

[Aqui podemos comparar esos 3 campos con una explicación](https://github.com/miguel-jesus/ClickyCratesApi/wiki/1-Insertar-un-Usuario)
***
En el **AuthorizationToken** si volvemos a recordar lo que hicimos en postman con la api ,recordaremos que para ver los datos necesitamos una authorization y eso indicaba que necesitariamos un token ,entonces guardaremos el token y de que tipo es.
Al final vemos que la idea es recoger los datos que recibimos de nuestro endPoint token y guardando el valor en estas variable.

![](https://cdn.discordapp.com/attachments/616004065545158686/712784482188525658/token.png)

[Si nos fijamos en esta página en la primera captura veremos los mismo campos](https://github.com/miguel-jesus/ClickyCratesApi/wiki/2-Obtener-valores-de-la-api-con-token)
***
El **PlayerSerializable** es para una idea rápida ,es una copia exacta de nuestro model de la tabla Players que tenemos en nuestra API ,esto lo hacemos mas que nada para respetar el esquema que le hemos dado en la API y asi librarnos de posibles errores.

![](https://cdn.discordapp.com/attachments/616004065545158686/720316188638445708/unknown.png) 
[Aquí podemos ver la comparativa](https://github.com/miguel-jesus/ClickyCratesApi/wiki/4-Crear-un-modelo-para-los-datos-de-nuestro-Player)
***
El **LoginSerializable** ya que queremos hacer login con un usuario ya registrado ,en el que simplemente veremos si existe un usuario con esas credenciales y de ser así podremos hacer login sin problemas y una vez que haya funcionado guardaremos el Id y el nombre de nuestro usuario para no perderlo y tenerlo identificado.

![](https://cdn.discordapp.com/attachments/616004065545158686/712788097108017212/loginCliente.png)
***
El **PlayerSerializableList**. Si nos fijamos es una lista de tipo PlayerSerializable ¿Por qué de este tipo? Porque queremos que nos muestre en la interfaz del juego una lista con cierta información del jugador,y así de esta manera en nuestra lista solo habrá objetos del tipo del jugador.

![](https://cdn.discordapp.com/attachments/616004065545158686/716211073006436362/PlayerSerializableList.png)
***
El **ObjectsSerializable**,es igual que el **PlayerSerializable**,solo que en este caso es una copia exacta de nuestro model de la tabla Objects que tenemos en nuestra API ,esto lo hacemos mas que nada para respetar el esquema que le hemos dado en la API y así librarnos de posibles errores.

![](https://cdn.discordapp.com/attachments/616004065545158686/717065280450461766/unknown.png)
***
El **MessagesSerializable **,es igual que el **PlayerSerializable**,solo que en este caso es una copia exacta de nuestro model de la tabla Messages que tenemos en nuestra API ,esto lo hacemos mas que nada para respetar el esquema que le hemos dado en la API y así librarnos de posibles errores.

![](https://cdn.discordapp.com/attachments/616004065545158686/720317410510503976/unknown.png)
***
El **MessagesSerializableList**. Si nos fijamos es una lista de tipo MessagesSerializable ¿Por qué de este tipo? Porque queremos que nos muestre en la interfaz del juego una lista con cierta información del jugador,y así de esta manera en nuestra lista solo habrá objetos del tipo del jugador.

![](https://cdn.discordapp.com/attachments/616004065545158686/720317311419940964/unknown.png)

