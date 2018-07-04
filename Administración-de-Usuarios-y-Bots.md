# Administración de usuarios y bots

Como cabe esperar por el título de esta sección, la aplicación ha sido diseñada para el manejo de múltiples bots y la gestión de éstos por múltiples usuarios.

Cuando abramos nuestra aplicación, lo primero que encontraremos será una pantalla de Login que nos obligará a registrarnos como usuarios. Todos los usuarios son almacenados en *Redis* con nuestra contraseña encriptada y en estado de no-validado, a excepción del primer usuario registrado en la aplicación, por lo que será éste primer usuario registrado (y en adelante todos los usuarios validados) quienes puedan acceder a la aplicación y validar a otros usuarios registrados.

Para poder validar o invalidar a cualquiera de los usuarios registrados simplemente debemos acceder a la sección *Usuarios* de la barra de navegación, desde donde podremos visualizar todos los usuarios registrados.

Una vez logueados, la plataforma nos redireccionará a la sección de elección de Agents/Bots, desde la cual podremos añadir uno nuevo.

Para añadir un nuevo bot basta con indicar el *nombre* con el que queremos identificarlo y añadir el *Developer Access Token* de nuestro bot, que encontraremos en la sección de ajustes de nuestro bot. 
Una vez seleccionado nuestro chatbot, podremos acceder al resto de funcionalidades del panel.