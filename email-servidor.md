
1.Diferencia entre SMTP y POP, POP3, IMAP características de cada uno, ventajas y desventajas, enlaces a paginas o vídeos de interés.

SMTP
El protocolo SMTP (Protocolo simple de transferencia de correo) es el protocolo estándar que permite la transferencia de correo de un servidor a otro mediante una conexión punto a punto, funciona en linea. El protocolo SMTP funciona con comandos de textos enviados al servidor SMTP. A cada comando enviado por el cliente le sigue una respuesta del servidor SMTP compuesta por un número y un mensaje descriptivo.

-Ventajas de usar SMTP
Es un protocolo de servidor, no de cliente
Le permite crear un número ilimitado de direcciones de correo electrónico en su servidor de correo, sin tener que preocuparse acerca de los alias, etc.
-Desventajas de usar SMTP
Necesita una IP publica

POP
Uno de los protocolos utilizados por clientes de email (Windows Mail, Outlook, etc) para recibir mensajes en el servidor de email. Los mensajes son transferidos desde el servidor hacia la computadora local cuando el usuario se conecta al servidor. Después de recibir los mensajes, la conexión puede interrumpirse, procediéndose a la lectura de los mensajes sin necesidad de continuar conectado al servidor.

-Ventajas de usar POP
Poder utilizar un programa especializado en la gestión de correos para descargarlos a la computadora y poder leerlos posteriormente, aún sin tener conexión a internet.
No es necesario tener un gran espacio de almacenamiento en nuestro servidor de correo, ya que todo se descarga a la computadora

-Desventajas de usar POP
Si la computadora donde están almacenados los correos descargados se daña, es extraviada o robada también se pierden los correos

POP3
Es un protocolo de acceso a los mensajes almacenados en el servidor sencillo y agil. El cliente se conecta al servidor y descarga los mensajes recibidos recientemente, almacenandolos en el ordenador personal del usuario. Los mensajes descargados se eliminan del servidor, excepto que el usuario haya indicado lo contrario.

-Ventajas de usar POP3

Los mensajes, así como su clasificación en carpetas se almacenan en nuestro ordenador. Su lectura y gestión puede hacerse sin estar conectado al servidor.
Al eliminar los mensajes descargados, nuestro buzón no crecerá de forma indefinida, lo cual evitará la saturacirón de nuestra cuenta y el acceso será mas ágil.
La ventaja principal que tiene este protocolo es que carpetas, mensajes, etc. se guardan en nuestro ordenador personal, con lo que nos permite leer el correo recibido sin estar conectado a la red. Además, liberamos espacio en nuestro buzón residentes en el servidor.
Es el más extendido (prácticamente todos los clientes de correo lo soportan) y es el ideal para conectarse siempre desde un mismo ordenador. En la Universidad de Zaragoza, un 50% de las conexiones se hacen utilizando el protocolo POP3.

-Desventajas de usar POP3

Todas las operaciones se realizan en el equipo local, excepto la descarga de mensajes. En el servidor no quedarrá reflejado ninguna acción sobre los mensajes.
Si los mensajes se descargan desde un ordenador (en el trabajo, por ejemplo), no estarán disponobles para su descarga desde otro (en casa, por ejemplo)
Las copias nocturnas realizadas de los buzones de correo solamente contienen los mensajes residentes en el servidor en el momento de hacer la copia. No se incluye aquellos mensajes que se han ido descargando a lo largo del día.
El cliente solamente tiene acceso al buzon de entrada (Inbox), quedando inaccesibles todas las demas carpetas que pudiran haberse creado (carpeta spam, por ejemplo)
Si alguien tiene acceso a nuestro ordenador, tendrá acceso también a nuestra correspondencia.
Para poder descargar los mensajes desde varios ordenadores, podemos configurar los clientes para que dejen copia en el servidor. Pero corremos el riesgo de acumular mensajes de forma indefinida, ocupando espacio y ralentizando el acceso.

IMAP
Es un protocolo de red que nos permite acceder a mensajes de correo electrónico y que, además, están almacenados en un servidor. A través de este protocolo se puede acceder al email desde cualquier ordenador que posea una conexión a Internet.

-Ventajas de usar IMAP

Comunicación bidireccional entre el servidor de correo y el cliente de correo electrónico, lo que permite que varios dispositivos trabajen con una misma cuenta viendo los cambios realizados por todos.
Los correos están en todo momento en el servidor, por lo que se puede acceder a ellos desde cualquier lugar, teniendo un dispositivo con acceso a internet.
En caso de una avería en el ordenador en el que esté configurado el buzón, o si por cualquier razón se elimina la cuenta, siempre es posible recuperar los correos.
Al no descargarse los correos directamente en el dispositivo que accede al servidor de correo no consume espacio local.
Es posible gestionar carpetas locales y archivos desde el servidor.
Permite la búsqueda de mensajes por medio de palabras claves.

-Desventajas de usar IMAP

No es posible acceder a los correos sin acceso a internet.
En caso de hacer un uso intensivo del servicio de correo, es necesaria una gran cantidad de espacio de almacenamiento en el servidor.
Las carpetas que se hayan creado con IMAP no podrán ser leídas usando POP (la única excepción es la carpeta de la Bandeja de entrada).

2.- Definir las características principales de los servidores de correo Microsoft Exchange, Exim, postfix, qmail y sendmail.

Microsoft Exchange
·Seguridad:
Listas de distribución restringidas a usuarios autenticados.
Soporte para listas en tiempo real de seguridad y bloqueo
Filtración para mensajes recibidos
Integración antispam
Seguridad en Clustering
Permisos administrativos
Envíos restringidos

·Rendimiento: Bloqueo de mensajes "fuera de la oficina" en listas de distribución.
Rendimiento en la sincronizacion con Outlook.
Memoria de almacenamiento de caché para miembros de listas de distribución.
Distribución mejorada de correo en internet por DNS

·Sencillez de configuración:

Postfix

·Seguridad:
Gran Seguridad: Desde el comienzo de su diseño ésta ha sido una de sus premisas fundamentales. De este modo, nos provee de:
Seguridad frente a ataques contra el servidor
Seguridad contra el uso inadecuado (spam, relay, etc.), debido a que soporta directamente (sin modificaciones suplementarias) listas negras y que es complicado configurarlo como relay abierto. Además, se puede instalar Postfix de forma que corra en modo chroot, lo que le confiere a su operativa más seguridad.
Filtrado de cabeceras y cuerpos de mensajes por expresiones regulares.
Cada proceso corre con los mínimos permisos necesarios para realizar su tarea (ventaja dada por su modularidad).

·Rendimiento:
Gran Rendimiento: Postfix puede procesar cientos de miles o millones de mensajes al día sin problemas. De hecho, según la documentación, un "PC normal" puede recibir y entregar hasta un millón de mensajes distintos al día con Postfix. Esta potencia se debe en partea su modularidad, que además viene con el añadido de que se pueden definir ciertos parámetros para cada uno de los procesos, como el número máximo de procesos simultáneos de un tipo, activar o desactivar un proceso (funcionalidad) innecesario, etc., que permiten optimizar aún más su funcionamiento. Además, el sistema de gestión de colas de mensajes es también modular, consistiendo en 4 colas distintas que está procesadas muy eficientemente.

·Sencillez configuración:
Facilidad de configuración
Con los dos ficheros de configuración: main.cf y master.cf se controla todo, y además están muy bien explicados.
Uso sencillo de listas negras.

·Documentación disponible:
Abundante documentación, y de calidad: Aunque en su mayoría, en inglés.

3.- ¿Qué son los webmail?

Es un servicio que permite acceder a tu cuenta de correo electrónico a través de una página web utilizando un navegador y sin descargar los mensajes al propio ordenador.
Este servicio es muy útil, ya que puedes leer, enviar y organizar tu correo electrónico desde cualquier ordenador, desde cualquier parte del mundo, con conexión a Internet.
La privacidad de los usuarios de webmail se lleva a cabo mediante la utilización de nombres de usuario y contraseña únicos.

Los más conocidos son:

Yahoo
Hotmail
Msn
Gmail