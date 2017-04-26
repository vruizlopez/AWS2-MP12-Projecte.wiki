# Especificaciones: portal multimedia

Crear un portal en el cual ofreceremos contenido propio y los propios usuarios podrán subir su contenido. (Tipo Youtube).

## Proyecto 

El portal multimedia se realizara con el Framework Laravel.

## El cliente: Que es un portal multimedia?

Un portal Multimedia de Internet es un sitio web que ofrece al usuario, de forma fácil e integrada, el acceso a una serie de recursos y de servicios relacionados a un mismo tema. Incluye como su propio nombre indica contenido multimedia.

## La aplicación

Perfiles:

Tenemos varias caras de la aplicación.

* Visitante (sin autentifiación).

* Usuario (con autentifiación).

Especificacions:

    1. Visitante (sin autentificación): 

         1. Visitante del portal (front-end): Visualiza los videos y imagenes. 

    2. Usuario (con autentificación):

         2. Visitante del portal (front-end): Visualiza los videos y imagenes, tiene posibilidad de subir contenido, de valorar contenido, de comentar-lo y de visitar los datos de su cuenta..

Podemos distinguir varias views/vistas en la aplicación:

Vista home: Se mostrara el contenido de vídeos. (Común Visitante/Usuario).

Vista albums: Se mostraran los albums que hay. (Común Visitante/Usuario).

Vista vídeo: Se mostrara el vídeo en cuestión, los comentarios de este, "Likes" y "Dislikes". (Común pero con diferentes funcionalidades si eres usuario o no).

Vista del album: Se mostraran las fotos del album, los comentarios, etc. (Común pero con diferentes funcionalidades si eres usuario o no).

Vista contacto: Habrá un formulario de contacto para el usuario. (común)

Vista de categorías: Se podrá filtrar el contenido por categorías. (común)

Vista filtraje categorías: Se mostrara el contenido una vez filtrado. (común)

Vista del perfil: El usuario podrá ver y editar la información de su perfil. (Únicamente usuarios logueados).

Vista del chat: Habrá un chat en el cual los usuarios podrán hablar entre ellos. (Usuarios logueados).



