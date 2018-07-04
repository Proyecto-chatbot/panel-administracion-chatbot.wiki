# Integración en Wordpress

Para poder integrar nuestro chatbot en nuestro sitio *Wordpress* podemos realizar dos acciones. Por un lado incluir en cualquiera de nuestras páginas una etiqueta `<iframe>` y conectarlo a la aplicación, y por otro utilizar un plugin diseñado para tal fin.

En este caso, describiremos la segunda opción, puesto que muchos de estos plugins nos permiten mantener nuestra aplicación activa aunque naveguemos por diferentes páginas de nuestro sitio web. En concreto, usaremos el plugin [My Chatbot](https://wordpress.org/plugins/my-chatbot/), desarrollado precisamente por *Dialogflow*, lo que nos garantiza una mejor integración con la aplicación.

El primer paso que debemos realizar es dirigirnos a la sección de plugins de nuestro sitio web, buscar el plugin *My chatbot* , instalarlo y activarlo.

Una vez activo, nos dirigimos a la sección de ajustes de éste plugin, donde lo primero que podemos ver es un formulario de configuración, aquí podremos vincularlo con nuestra aplicación de Dialogflow a través del *Client Access Token*

Con el Token registrado, nuestro sitio web estará plenamente sincronizado con nuestro chatbot.
Es interesante indicar el tipo de plataforma que deseamos emular, pues el tipo de respuesta mostrada variará en función del que hayamos añadido a nuestro chatbot (la respuesta por defecto, por ejemplo, no permite la visualización de imágenes o gifs)
