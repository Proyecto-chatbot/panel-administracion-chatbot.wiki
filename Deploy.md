# Despliegue de la aplicación

Para desplegar la aplicación es necesario llevar a cabo una serie de pasos que se describen a continuación.

1. Acceder a la consola de [Dialogflow](https://dialogflow.com) y acceder a nuestro Agent/chatbot. Si no tenemos ninguno, éste es el momento de crearlo
    >  Settings >> New Agent

    Al crearlo, nos ofrece la posibilidad de vincularlo a un Google Project o crear uno nuevo.

2. Una vez creado nuestro chatbot, debemos acceder al panel de Ajustes (el icono de engranaje en la parte superior del panel izquierdo) y seleccionar la V1 de la API (Ésta es la version con la que se ha desarrollado el proyecto), lo cual nos permitirá ver nuestro *developer access token* . Guardamos dicho Token pues lo necesitaremos para vincular el agent/chatbot a nuestra aplicación.

3. El siguiente paso es acceder a los repositorios donde se encuentra la aplicación en [Github](https://github.com/Proyecto-chatbot) y copiarlos. Podemos realizar un fork de éstos o clonarlos en nuestro directorio local y subirlos posteriormente en nuestro repositorio remoto.
    Ambos repositorios, pese a haber sido creados por separado para facilitar su desarrollo, son necesarios de forma conjunta para el correcto funcionamiento del chatbot y del panel de administración. Recomendamos crear un proyecto que los integre a ambos para facilitar su gestión.

    **Nota**: En estos repositorios se añadió un fichero .gitignore donde indicamos que no se subieran al repositorio remoto los ficheros de configuración con las keys privadas ni el directorio node_modules del proyecto.

4. Una vez que tenemos ambos repositorios, el siguiente paso será generar una API Key para trabajar con Giphy (API para generar gifs), para ello accedemos al [portal para desarrolladores](https://developers.giphy.com) de Giphy.
Y hacemos click en la opción *Create an App*. Nos pedirá un nombre y descripción para nuestra aplicación. Una vez creada, nos mostrará nuestras distintas Apps y sus correspondientes keys.

5. Una vez que hemos obtenido las claves necesarias, podemos pasar a preparar el entorno de despliegue de nuestra aplicación. Para ello nos registramos o accedemos a nuestra cuenta de [Heroku](https://heroku.com).

    Es necesario que creemos dos aplicaciones dentro de Heroku, una para el panel de administración y otra para el Webhook. En ambos casos debemos seguir el mismo procedimiento.

    1. Accedemos al área de despliegue (Deploy) donde podremos escoger el procedimiento preferido. En nuestro caso indicamos que lo haremos conectando con Github, lo cual nos abrirá una serie de opciones de configuración para indicar qué directorio vamos a vincular.

        Una ventaja de seguir éste procedimiento es que podremos escoger la rama desde la que se hará el despliegue, y si queremos establecer una integración contínua, de hacerlo así, los despliegues de la aplicación se realizarán de forma automática cada vez que hagamos un cambio en la rama seleccionada.

        En el caso de que la propia plataforma no haya detectado el lenguaje de nuestra aplicación (Node.js), debemos dirigirnos a la sección Settings, y en el apartado Buildpacks pulsar sobre el botón *add buildpack*, los buildpacks son scripts que se ejecutan al desplegar nuestra aplicación. En el caso de Node.js, ejecutara el archivo package.json, donde tenemos almacenadas las dependencias necesarias y el fichero que debe ejecutar para lanzar la aplicación.

    2. Aunque nuestra aplicación ya estaría desplegada, aún debemos instalar el módulo de Redis ( motor de base de datos que usaremos para el almacenamiento de tokens y usuarios) en Heroku, pues aunque podemos comprobar que redis se encuentra entre los módulos del fichero package.json, ésta plataforma no permite su uso de forma directa.

        Para ello nos dirigimos a nuestra terminal y, en primer lugar, instalamos el cliente de heroku ( el procedimiento difiere según el S.O que estemos utilizando, consultar documentación). Una vez instalado, y después de habernos logueado desde la terminal

```
heroku login
```

Procedemos a añadir el [add-on](https://elements.heroku.com/addons/heroku-redis) a nuestra aplicación:

```
heroku addons:create heroku-redis:hobby-dev -a nombreDeMiAplicación
```

Es importante indicar que al igual que puede verse en otros add-ons de heroku, redis ofrece varias modalidades, en nuestro caso utilizamos la modalidad gratuita (hobby-dev) pues consideramos que satisface todo lo que necesitamos para esta aplicación. 
 
Una vez instalado el módulo confirmaremos que nuestra aplicación está correctamente desplegada desde la sección de *Overviews*, que nos muestra los últimos cambios en la aplicación, en caso de que no se haya realizado el deploy de forma automática, podemos hacerlo manualmente desde la sección Deploy. Con nuestras aplicaciones ejecutándose, accederemos a las urls a través del botón *Open app*​ que se encuentra en la zona superior derecha del panel de Heroku.

Esto nos llevará a una dirección con el formato https://nombreAplicacion.herokuapp.com  

Bien, en primer lugar debemos copiar la url de nuestra aplicación Webhook y volver a  dirigirnos a la consola de Dialogflow, accediendo a la sección *Fulfillment*. 

Aquí debemos habilitar la opción de utilizar un Webhook, que nos abrirá un formulario donde debemos añadir la url de nuestra app webhook de Heroku.  
Podríamos definir una autenticación básica y diferentes cabeceras en esta sección, pero en nuestro caso hemos preferido definirlas en los scripts. 

Una vez definido nuestro webhook, este actuará en todos aquellos Intents en los que habilitemos la respuesta a través de éste. 
    Para abrir nuestro panel de administración, simplemente basta con acceder a la url de ésta aplicación en Heroku.