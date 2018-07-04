# Integración en Telegram

Para integrar nuestro chatbot en la plataforma Telegram haremos uso de *botfather*, que nos permite gestionar todos nuestros bots en en ésta plataforma. Para ello, añadiremos a @BotFather desde el buscador de Telegram. Una vez iniciemos conversación nos ofrecerá una amplia gama de posibilidades.

Para crear un nuevo bot usaremos el comando `/newbot`
Nos pedirá un nombre para éste, el cual debe terminar en ‘bot’ o ‘_bot’. Una vez comprobado que el nombre es válido, nos devolverá un **Token** de acceso y el enlace desde al que acceder a nuestro bot (t.me/nombre_bot) 

El siguiente paso es dirigirnos a la consola de ***Dialogflow*** y acceder a la sección _Integrations_. Desde esta sección podemos ver todas las plataformas con las que podremos conectar nuestro chatbot. Localizamos la tarjeta de Telegram y, tras habilitar la integración, haciendo click sobre ella, introducimos el token que nos ha proporcionado el BotFather y pulsamos _Start_.

A partir de ahora podremos acceder a nuestro chatbot desde Telegram.

## Uso de comandos de Telegram

Finalmente, para ofrecer una mayor funcionalidad a nuestro bot en Telegram, veremos cómo añadir comandos de respuesta rápida.

En primer lugar, definiremos una lista de comandos. Para ello, accedemos de nuevo a BotFather y ejecutamos el comando `/setcommands` , nos pedirá que indiquemos el bot que vamos a editar, y una vez indicado, nos pedirá que escribamos la lista de comandos con el siguiente formato:

> comando1 - descripcion

> comando2 - descripcion...
 
Una vez añadidos, podemos comprobar la lista de comandos disponibles accediendo a nuestro bot y pulsando la tecla ‘/’

Si bien nuestro bot ya nos muestra el listado de comandos desde ésta plataforma, aún no tendrían ninguna funcionalidad, puesto que aún no le hemos especificado qué debe hacer cuando el usuario utilice uno de estos comandos.
Para ello existen dos opciones, 
* podemos crear un webhook, un script que integraríamos con nuestro bot para responder de forma particular ante ciertas entradas sin utilizar los outputs que nos proporciona la API de Dialogflow, 

* o bien podemos añadir nuevos Intents a nuestro chatbot que reciban éstos comandos como inputs de entradas. A fin de simplificar su manejo, explicaremos cómo hacerlo por medio de la segunda opción.

Siguiendo este procedimiento, simplemente tendríamos que acceder al panel de administración y añadir un nuevo Intent, definiendo una única entrada del usuario, que se correspondería con el comando en cuestión (`/comando`), y definiendo la salida que devolverá el bot cuando reciba dicho comando.

Claro está, no sólo podremos conectar nuestros comandos de Telegram con un Intent básico, sino que podremos conectarlo a un Intent de tipo gif aleatorio. 