#¿QUÉ SIGNIFICA HTTP? - DEFINICIÓN DE HTTP
***
>HTTP de HyperText Transfer Protocol (Protocolo de transferencia de hipertexto)
es el método más común de intercambio de información en la world wide web, el
método mediante el cual se transfieren las páginas web a un ordenador.
***
>Todas las páginas web están escritas en lenguaje de hypertexto (hyper-text
markup language (HTML)), por lo que el hipertexto es el contenido de las páginas
web.
***
El protocolo de transferencia es el sistema mediante el cual se transfiere
información entre los servidores y los clientes (por ejemplo los navegadores).
Hay una versión de http para la transferencia segura de información llamada https
que puede utilizar cualquier método de cifrado siempre que sea entendido tanto
por el servidor como por el cliente.
***
>HTTP es un protocolo sin estado, es decir, que no guarda ninguna información
sobre conexiones anteriores. El desarrollo de aplicaciones web necesita
frecuentemente mantener estado. Para esto se usan las cookies, que es
información que un servidor puede almacenar en el sistema cliente. Esto le
permite a las aplicaciones web instituir la noción de "sesión", y también permite
rastrear usuarios ya que las cookies pueden guardarse en el cliente por tiempo
indeterminado.
***
##MÉTODOS DE PETICIÓN
***
>HTTP define 8 métodos (algunas veces referido como "verbos") que indica la
acción que desea que se efectúe sobre el recurso identificado. Lo que este
recurso representa, si los datos pre-existentes o datos que se generan de forma
dinámica, depende de la aplicación del servidor. A menudo, el recurso
corresponde a un archivo o la salida de un ejecutable que residen en el servidor.
***
1 HEAD
***
>Pide una respuesta idéntica a la que correspondería a una petición GET,
pero sin el cuerpo de la respuesta. Esto es útil para la recuperación de
meta-información escrita en los encabezados de respuesta, sin tener que
transportar todo el contenido.
***
2 GET
***
>Pide una representación del recurso especificado. Por seguridad no debería
ser usado por aplicaciones que causen efectos ya que transmite
información a través de la URI agregando parámetros a la URL. La petición
puede ser simple, es decir en una linea o compuesta de la manera que
muestra el ejemplo.
***
*Ejemplo:
>GET /images/logo.png HTTP/1.1 obtiene un recurso llamado logo.png
Ejemplo con parámetros:
/index.php?page=main&lang=es
***
3 POST
>Envía los datos para que sean procesados por el recurso identificado. Los
datos se incluirán en el cuerpo de la petición. Esto puede resultar en la
creación de un nuevo recurso o de las actualizaciones de los recursos
existentes o ambas cosas.
***
4 PUT
***
>Sube, carga o realiza un upload de un recurso especificado (archivo), es el
camino más eficiente para subir archivos a un servidor, esto es porque en
POST utiliza un mensaje multiparte y el mensaje es decodificado por el
servidor. En contraste, el método PUT te permite escribir un archivo en una
conexión socket establecida con el servidor.
***
La desventaja del método PUT es que los servidores de hosting compartido
no lo tienen habilitado.
>Ejemplo:
PUT /path/filename.html HTTP/1.1
***
5 DELETE
***
Borra el recurso especificado.
6 TRACE
***
>Este método solicita al servidor que envíe de vuelta en un mensaje de
respuesta, en la sección del cuerpo de entidad, toda la data que reciba del
mensaje de solicitud. Se utiliza con fines de comprobación y diagnóstico.7) OPTIONS
Devuelve los métodos HTTP que el servidor soporta para un URL
específico.Esto puede ser utilizado para comprobar la funcionalidad de un
servidor web mediante petición en lugar de un recurso específico.
***
8 CONNECT
***
>Se utiliza para saber si se tiene acceso a un host, no necesariamente la
petición llega al servidor, este método se utiliza principalmente para saber si
un proxy nos da acceso a un host bajo condiciones especiales, como por
ejemplo "corrientes" de datos bidireccionales encriptadas (como lo requiere
SSL).
***
##¿QUÉ ES Y CUANDO SE CREÓ LA WWW?
>En informática, la World Wide Web (WWW) o Red informática mundial1
comúnmente conocida como la Web, es un sistema de distribución de documentos
de hipertexto o hipermedios interconectados y accesibles vía Internet. Con un
navegador web, un usuario visualiza sitios web compuestos de páginas web que
pueden contener texto, imágenes, vídeos u otros contenidos multimedia, y navega
a través de esas páginas usando hiperenlaces.
***
>La Web se desarrolló entre marzo de 1989 y diciembre de 19902 3 por el inglés
Tim Berners-Lee con la ayuda del belga Robert Cailliau mientras trabajaban en el
CERN en Ginebra, Suiza, y publicado en 1992. Desde entonces, Berners-Lee ha
jugado un papel activo guiando el desarrollo de estándares Web (como los
lenguajes de marcado con los que se crean las páginas web), y en los últimos
años ha abogado por su visión de una Web semántica.
***
##¿QUÉ ES HTML5?
***
>HTML5 es un lenguaje markup (de hecho, las siglas de HTML significan Hyper
Text Markup Language) usado para estructurar y presentar el contenido para la
web. Es uno de los aspectos fundamentales para el funcionamiento de los sitios,
pero no es el primero. Es de hecho la quinta revisión del estándar que fue creado
en 1990. A fines del año pasado, la W3C la recomendó para transformarse en el
estándar a ser usado en el desarrollo de proyectos venideros. Por así decirlo, qué
es HTML5 está relacionado también con la entrada en decadencia del viejo
estándar HTML 4, que se combinaba con otros lenguajes para producir los sitios
que podemos ver hoy en día. Con HTML5, tenemos otras posibilidades para explotar usando menos recursos. Con HTML5, también entra en desuso el formato
XHTML, dado que ya no sería necesaria su implementación.
***
##TIPOS DE PROGRAMADORES
*BACKEND: LADO DEL SERVIDOR (PHP, RUBY ON RAILS, DJANGO,
NODE.JS, .NET)
***
>Un programador tiende a ser backend. Es la labor de ingeniería que
compone el acceso a bases de datos y generación de plantillas del lado del
servidor. En backend se encargan de implementar cosas como MySQL,
Postgres, SQL Server o MongoDB. Luego, un lenguaje como PHP o JSP, o
frameworks como RoR, Django, Node.JS o .NET se conectan a la base de
datos.
A través de estos lenguajes y frameworks se recibe, procesa y envía
información al navegador del usuario. En código HTML (que crea el
frontend) o enviando datos puros en XML, RSS o JSON, para ser
procesados por Javascript.
En Facebook, por ejemplo, PHP manda la estructura básica del sitio web,
pero son múltiples programas y servidores hechos en C++ o Erlang que
procesan la información en tiempo real (como chat, comentarios,
notificaciones) y las envían y reciben a través de Javascript en el
navegador.
***
*FRONTEND: LADO DEL CLIENTE (HTML, CSS, HTML5, CSS3,
JAVASCRIPT, JQUERY)
***
>Los frontends tienden a ser programadores, pero hay diseñadores genios
que también hacen frontend. Son los encargados de maquetar la estructura
semántica del contenido (HTML), codificar el diseño en hojas de estilo
(CSS) y agregar la interacción con el usuario (Javascript).
En la época actual los frontends tienen HTML5 y CSS3. Con HTML5, desde
el frontend, es posible hacer geolocalización, dibujo vectorial, guardar datos
en el disco del usuario, insertar audio y video, entre otras cosas.
Con CSS3, se pueden crear diseños altamente complejos sin la necesidad
de imágenes cortadas, sólo usando código. Bordes redondeados, sombras,
degradados, fondos múltiples, entre otros. Por último, Javascript y sus frameworks añaden el componente de
interactividad y conexión al servidor. Es posible comunicarse con el
backend y la base de datos sin recargar la página usando AJAX o
WebSockets, recibir esos datos y cambiar el diseño entero del sitio. jQuery
hace todo esto fácil pero no es el único framework de Javascript
***
##CONCEPTO DE LENGUAJE CSS
>CSS es un lenguaje utilizado en la presentación de documentos HTML. Un
documento HTML viene siendo coloquialmente “una página web”. Entonces
podemos decir que el lenguaje CSS sirve para organizar la presentación y aspecto
de una página web. Este lenguaje es principalmente utilizado por parte de los
navegadores web de internet y por los programadores web informáticos para elegir
multitud de opciones de presentación como colores, tipos y tamaños de letra, etc.