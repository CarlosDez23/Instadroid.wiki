# **Diseño de la solución**
A partir de este punto empezamos con el diseño de la solución. Este proceso juega un papel determinante en el desarrollo, ya que permite a los ingenieros de software producir diversos modelos que:
-	Caracterizan la solución a implementar
-	Pueden ser analizados y evaluados con el fin de determinar si se satisfacen los requisitos
-	Facilitan el examen y evaluación de alternativas
-	Sirven para planificar las siguientes actividades de desarrollo
En definitiva, este proceso es la actividad del ciclo de vida del software en la cual se analizan los requisitos de la solución (¿Qué?) para producir una descripción de la estructura interna del software que sirva de base para su construcción (¿Cómo?) .
## **Diseño de la interfaz de usuario y prototipos**
En esta primera parte de nuestro proceso de diseño, nos centraremos en el diseño de la interfaz de usuario o ingeniería de interfaz. Se trata del resultado de definir la forma, función, utilidad, ergonomía, imagen de marca y otros aspectos que afectan a la apariencia externa de las interfaces de usuario en sistemas de todo tipo .
Se trata de una actividad multidisciplinar que abarca a varias ramas del diseño y del conocimiento :
-	Diseño gráfico
-	Diseño industrial
-	Diseño web
-	Diseño de software
-	Diseño de ergonomía
El objetivo de la interfaz de usuario es mantener la interacción con los mismos de la forma más atractiva, centrando el diseño en ellos. Las herramientas principales son los recursos gráficos, los pictogramas, los estereotipos y la simbología.
Es por ello, que toda interfaz de usuario sigue estos 6 principios:
-	Familiaridad con el usuario: Se utilizan términos y conceptos que se toman de la experiencia de las personas que más utilizan el sistema
-	Consistencia: La interfaz debe ser consistente en el sentido de que las operaciones comparables se activan de la misma forma
-	Mínima sorpresa: El comportamiento del sistema no debe provocar sorpresa en los usuarios
-	Recuperabilidad: La interfaz tiene que incluir mecanismos para permitir a los usuarios recuperarse de los errores (como la confirmación de actividades destructivas)
-	Guía al usuario: Cuando los errores ocurren, la interfaz debe dar feedback significativo al usuario
-	Diversidad de usuarios: La interfaz debe proveer características de interacción apropiada para los diferentes tipos de usuarios.
Normalmente, el diseño de interfaces se realiza a través de la elaboración de prototipos (ejecutables o no ejecutables). En nuestro caso vamos a utilizar la herramienta Just In Mind  de cara a la realización del prototipado para nuestra aplicación Instadroid.
Para ello, en este documento se expondrán los casos de uso más importantes del sistema junto con su navegabilidad reflejada en el prototipo. De esta manera, los requisitos funcionales del cliente se verán quedarán bien plasmados en la interfaz de usuario.
### **Prototipado de Instadroid**
Antes de mostrar el prototipo realizado para la UI voy a mostrar la paleta de colores utilizada y acordada con el cliente, así como las fuentes utilizadas.
-    Paleta de colores
Se estableció con el cliente que la paleta de colores tendría tonos azules/verdosos marinos, por lo que he utilizado el color “Aquamarine” que se acerca a este requisito de color azul-verdoso:

![Color azul verdoso](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/color1.JPG)

Este color junto con el blanco corriente conforma los dos colores más presentes en la aplicación.
De forma complementaria para acentuar el menú de navegación se ha utilizado:

![Color secundario](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/color2.JPG)

Además, en el login y splash screen se ha utilizado una imagen de fondo que pretende unificar esta paleta de colores (siguiendo una tendencia de diseño muy actual que son los paisajes vectoriales):

![SplashImage](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/splash.JPG)

Para el texto de la aplicación se ha utilizado un negro común. Como se puede observar (y a petición del cliente, se trata de una paleta de colores suaves y poco sobrecargada.
-   Fuente
Como fuentes de la aplicación se han utilizado dos: 
-	Para los textos normales de la aplicación, la fuente Roboto :

![Fuente Roboto](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/fuente1.JPG)

-	Para el logotipo de la aplicación que aparece en el login y en el timeline de la aplicación, la fuente Dancing Script :

![Fuente Dancing Script](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/fuente2.JPG)

### **Prototipado de Instadroid**
Se remite a la visualización del vídeo de demostración del prototipo en Youtube a través del siguiente enlace: https://www.youtube.com/watch?v=_RwGjg4G_dE 
Igualmente el archivo que contiene el proyecto de Just in Mind se encuentra en este repositorio, para descargarlo y ejectuarlo: https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/prototipo/protipoui.vp
Se adjuntan algunas capturas del prototipo:
- Pantalla de Login

![PantallaLogin](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/login.JPG)

- Pantalla de timeline

![PantallaTimeline](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/timelineprot.JPG)

- Pantalla de búsqueda

![PantallaBusqueda](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/busqueda.JPG)

- Pantalla de chat

![PantallaChat](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/chat.JPG)

- Pantalla del perfil

![PantallaPerfil](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/perfil.JPG)

- Pantalla de notificaciones y actividad

![PantallaNotificaciones](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/notificaciones.JPG)

- Pantalla de subida de foto

![PantallaSubirFoto](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/subirfoto.JPG)

### **Pequeña guía de navegación**

**Caso de uso login y extensiones**

![culogin](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/culoginregistro.JPG)

**Caso de uso timeline y extensiones**

![cutimeline](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/cutimeline.JPG)

**Caso de uso subir foto**

![cusubirfoto](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/cusubirfoto.JPG)

**Caso de uso perfil y extensiones**

![cuperfil1](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/cuperfil1.JPG)

![cuperfil2](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/cuperfil2.JPG)

![cuperfil3](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/cuperfil4.JPG)

**Caso de uso búsqueda y extensiones**

![cubusqueda1](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/cubusqueda.JPG)

![cubusqueda2](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/cubusqueda2.JPG)

**Caso de uso chat**

![cuchat](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/cuchat.JPG)

**Caso de uso notificaciones**

![cunotificaciones1](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/cunotificaciones.JPG)

![cunotificaciones2](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/cunotificaciones2.JPG)

## **Diagrama de clases y diagrama de persistencia de la información**
### **Diagrama de clases**
Un diagrama de clases en Lenguaje Unificado de Modelado (UML) es un tipo de estructura estática que describe la estructura de un sistema mostrando las clases de este, sus atributos, operaciones (o métodos) y las relaciones entre los objetos.
En cuanto a las clases, podemos definir las mismas como una plantilla para la creación de objetos de datos según un modelo predefinido. Cada clase es un modelo que define un conjunto de variables (estado) y métodos para operar con dichos datos (comportamiento). Cada objeto creado a partir de la clase se conoce como instancia de la clase . 
En cuanto a las relaciones entre los objetos, son el tercer pilar fundamental del diagrama de clases. Pueden ser binarias o de orden superior. Si dos clases están relacionadas significa que esas clases tienen algo que ver entre sí.
Hay varios tipos de relación:
-	Asociación: Se utiliza para expresar simplemente que dos clases están vinculadas entre sí.
-	Pertenencia: Se apoya en el punto de vista del binomio [PARTE] – [TODO]. El componente [PARTE] se caracteriza porque es una pieza del componente [TODO], teniendo este último la capacidad de albergar al componente [PARTE], integrándolo dentro de sí mismo. 
-	Autonomía: La autonomía define qué ciclo de vida tienen los objetos de la clase [TODO] y cuál tienen los objetos de la clase [PARTE]. En concreto, la regla para determinar el tipo de asociación es fijarse en el ciclo de vida de los objetos de la clase [PARTE] cuando la clase [TODO] se destruye. ¿Qué ocurre con los objetos de la clase [PARTE] cuando la clase [TODO] desaparece?, la respuesta da lugar a dos tipos de asociación:
            - Agregación: Cuando el objeto [TODO] se destruye, los objetos [PARTE] pueden seguir existiendo de forma autónoma. En la agregación, la      clase [TODO] se representa con un rombo en blanco y la clase [PARTE] se identifica con una flecha de navegación.
            - Composición: Cuando el objeto [TODO] se destruye, los objetos [PARTE] desaparecen igualmente, ya que su existencia no tiene sentido. En la composición, la clase [TODO] se representa con un rombo en negro y la clase [PARTE] se identifica con una flecha de navegación.

### **Diagrama de clases Instadroid**

![Diagrama de clases](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/diagramaclases.JPG)

Como se puede observar, todas las relaciones de la aplicación Instadroid son relaciones de composición, porque ¿qué sentido tiene que permanezcan en la aplicación las publicaciones de un usuario, sus comentarios, sus mensajes y sus relaciones de amistad si el usuario es eliminado?
Voy a explicar una por una la naturaleza de estas relaciones.
Usuario - publicación
En Instadroid, los usuarios suben publicaciones a la aplicación, por lo que la publicación está asociada al usuario que la sube. 
- Tipo de asociación: Composición, ya que, si el usuario desaparece, sus publicaciones también.
- Cardinalidad: Una publicación pertenece a un usuario, pero un usuario puede subir (o no) varias publicaciones 1 - 0..*

Usuario -- Comentario -- Publicación
Los usuarios comentan las publicaciones subidas a Instadroid.
- Tipo de asociación: Composición, ya que, si el usuario o la publicación comentada desaparecen, los comentarios también.
- Cardinalidad: Un comentario es realizado por un usuario, pero un usuario puede realizar (o no) varios comentarios 1 - 0..*. Un comentario pertenece a una publicación, y una publicación puede tener ninguno o N comentarios 1 - 0..*.
Usuario -- Mensaje
En Instadroid, los usuarios envían y reciben mensajes (pueden ser emisores o receptores en un mensaje concreto).
- Tipo de asociación: Composición, ya que, si el usuario desaparece, sus mensajes también.
- Cardinalidad: Un mensaje es enviado/recibido por un usuario y un usuario puede enviar/recibir ninguno o varios mensajes 1 - 0..*.
Usuario -- relación de amistad
En Instadroid, los usuarios pueden enviar y recibir solicitudes de amistad. Las relaciones de amistad se componen por las id’s de los dos usuarios que son amigos.
- Tipo de asociación: Composición, ya que, si el usuario desaparece, sus relaciones de amistad, también.
- Cardinalidad: Una relación de amistad pertenece a dos usuarios y los usuarios pueden tener a su vez varias relaciones de amistad 2 - 0..*.

### **Diseño de la persistencia de la información**
Se denomina persistencia a la capacidad de guardar la información de un programa para poder volver a utilizarla en otro momento . Esto puede significar guardar los datos en un fichero (de texto, binario, csv) o guardar los datos en una base de datos (y sus distintas alternativas)
Para el desarrollo de Instadroid, distintos factores me han llevado a elegir la opción de utilizar la base de datos NoSQL de Google Firebase.
Antes que nada, debo contextualizar las cosas. 
En primer lugar ¿qué es una base de datos NoSQL?
NoSQL significa “not only SQL”, es decir, no sólo SQL. No es un modelo antagónico, si no un enriquecimiento y complemento útil de las tradicionales bases de datos SQL relacionales . NoSQL plantea modelos de datos específicos de esquemas flexibles que se adaptan a los requisitos de las aplicaciones más modernas . 
Este tipo de bases de datos surgió debido a las limitaciones y problemas de las bases de datos relacionales, que no son capaces de hacer frente a las exigencias del desarrollo moderno. En cambio, las bases de datos NoSQL utilizan novedades, como los servidores en la nube y estructuras de datos muy potentes y flexibles.
El funcionamiento de estas bases de datos parte de la premisa de no usar tablas tradicionales y rígidas para almacenar los datos. En su lugar, organizan grandes volúmenes de datos con técnicas más flexibles como por ejemplo documentos y pares de clave valor.
Una de las particularidades de los sistemas NoSQL es el escalamiento horizontal. Para entender este concepto es necesario saber que las bases de datos tradicionales escalan de manera vertical, es decir, toda su capacidad de rendimiento se basa en un solo servidor, por lo que para aumentar su capacidad hay que invertir en un servidor más potente (una opción muy cara en el largo plazo). El escalamiento horizontal supone que las soluciones NoSQL distribuyen sus datos en varios servidores, por lo que si necesitamos manejar más volumen de datos con un servidor austero sería suficiente. De esta manera, pueden almacenar grandes cantidades de datos a un precio menor.
Para terminar de entender bien el concepto de base de datos NoSQL, debemos atender a sus cuatro conceptos más importantes:
- Bases de datos orientadas a documentos
Los datos se almacenan directamente en documentos de diferentes longitudes, sin ser necesario que los datos estén estructurados. Se les asigna distintos atributos sobre los cuales se puede rastrear los contenidos de los documentos. Son especialmente indicados para gestión de contenidos y blogs. Utilizan JSON como formato de archivo ya que permite el intercambió de datos más rápido entre aplicaciones.
- Bases de datos de grafos
Una base de datos de grafos forma relaciones entre datos mediante nodos. Así con contenidos de información muy entrelazada, ofrecen mejor rendimiento que las SQL relacionales. Se usan sobre todo en el ámbito de las redes sociales para representar relaciones entre seguidores.
- Bases de datos clave-valor
Guardan los datos en pares clave-valor. Los valores individuales están asignados a claves específicas y el propio juego de datos funciona como clave y representa un valor. La clave crea un índice que se puede usar para buscar en la base de datos. Estas claves un unívocas y se pueden comparar a las Primary Key de las bases de datos relacionales. 
- Base de datos orientadas a columnas
A diferencia de SQL, no se guardan los registros en líneas, sino en columnas. Este cambio implica procesos de lectura mucho más cortos y una mayor capacidad de rendimiento. Este modelo se utiliza para minería y análisis de datos. 
En segundo lugar ¿por qué decido utilizar una base de datos NoSQL? 
Para ello vamos a realizar un análisis de los conceptos más importantes de la persistencia de datos .
- Integridad de datos
Es la garantía de que los datos almacenados mantendrán su exactitud y consistencia en el tiempo.
- En SQL las tablas tienen estructuras rígidas, donde cada dato es de un tipo previamente definido, por lo que, si tu código funciona en un registro, debe funcionar en todos los demás
- En NoSQL no hay que definir el tipo de dato a almacenar, en un momento puedes almacenar un número y después almacenar una string o un array. Más que en los propios datos, NoSQL da la prioridad a cómo vamos a acceder a los mismos. 
Si necesitamos que nuestros datos se mantengan exactos y consistentes, utilizaremos SQL. Esto es ideal en sistemas intolerantes a los fallos (por ejemplo, bancos, empresas).
Si nuestras estructuras de datos son propensas a cambiar, puede ser problemático en SQL ya que modificar la estructura rígida de la base de datos puede darnos más de un problema.
En este caso será mejor utilizar NoSQL, ya que añadir claves nuevas a un documento no supone ningún problema y es sencillo. 
- Operaciones atómicas
Se trata de cuando realizamos un cambio que afecta a múltiples entidades de la base de datos al mismo tiempo. Se acompaña del concepto de transacciones y los famosos commits y rollbacks.
- En SQL, como las tablas están conectadas, pueden “ponerse de acuerdo” para no aceptar nuevos cambios hasta que termine la transacción.
- NoSQL, al no existir las fuertes relaciones entre los datos que hay en SQL, no hay posibilidad de hacer una transacción atómica. Cuando queremos cambiar algo en 5 entidades diferentes, tendremos que hacer 5 llamadas a la base de datos.
Si nuestra aplicación maneja operaciones críticas como pagos a la vez del mismo producto, por ejemplo, SQL nos cubre las espaldas mejor, pero si no es el caso es mejor acudir a NoSQL porque la atomicidad no siempre es crucial… o ¿acaso es importante que dos usuarios difieran en la cantidad de likes de una foto? 
- Escalabilidad
Se trata de lo que he expuesto justo antes de la escalabilidad horizontal de las bases de datos NoSQL. Esto viene muy bien principalmente en las primeras fases de crecimiento de una aplicación ya que expandir el volumen de datos a manejar será barato.
- Velocidad
¿Cómo de rápido leemos y escribimos en la base de datos?
- En SQL, las garantías que otorgan las relaciones conllevan un precio. En cuanto comenzamos a hacer consultas con muchas joins que involucran múltiples entidades aumentamos el tiempo de búsqueda.
- En NoSQL, se suele contar con mecanismos de búsqueda sumamente rápida para conseguir un dato específico entre millones. La principal ventaja en la velocidad es que puedes diseñar la base de datos en función de las consultas que le haremos. 
- Consistencia vs redundancia
- En SQL, consiste en asegurarse de que un único dato esté una única vez en toda la base de datos.
- En NoSQL, la redundancia es repetir adrede los datos a conveniencia en varias partes de la base de datos. Por ejemplo, en mi caso yo tendré un documento con usuarios y otro con publicaciones. Cuando se muestran las publicaciones en la app también tienen datos de los usuarios, por lo que podría repetir los datos del usuario que ha subido la publicación (nombre de usuario, foto de perfil) y meterlos también como datos de la propia publicación. De esta forma gano velocidad porque no tengo que realizar dos consultas para simular una “relación”. 
**Conclusión**
Después de esto, creo que se puede ver claro y justificado el porqué de mi elección.
-	 Requisitos del propio proyecto. Si necesito ver información en tiempo real la mejor alternativa es Firebase y su Cloud Storage, por lo que aquí ya estoy condicionado a elegir NoSQL.
-	No vamos a realizar operaciones sensibles y críticas en la aplicación por lo que la integridad no es un factor de principal importancia (priorizamos velocidad). Además, como estamos en etapas tempranas del desarrollo los tipos de datos pueden cambiar en algún momento y NoSQL nos dará facilidades para ello.
-	No requerimos de operaciones atómicas que cambien muchas entidades, si cambia una publicación solo cambia la publicación, si el usuario edita su nombre, solo cambia el usuario, etc.
-	Si la aplicación tiene buena acogida y necesitamos manejar más volumen de datos podremos hacerlo de forma austera gracias a la escalabilidad horizontal que nos ofrece NoSQL, comprando servidores baratos y aumentando la base de datos
-	Con el objetivo de alcanzar la máxima velocidad posible de lectura y escritura nos serviremos de los mecanismos que ofrece NoSQL (recuerdo que debemos mostrar datos en tiempo real).
### **Diagrama de persistencia de la información **
Este diagrama hay que entenderlo en 2 dimensiones. Por un lado, tenemos la dimensión de negocio que describe a los propios objetos/clases que se manejan a nivel de aplicación. Por otro lado, tenemos el grupo de documentos NoSQL físicos que se van a crear, indicando los datos de qué clases van a almacenar . 
Las flechas muestran las clases de las que los documentos guardan datos, cuando hacen referencia a dos clases en este caso significa que el documento tendrá los datos de una y la referencia a otra (no quiero que por ejemplo cada vez que me traiga un usuario de la base de datos, forzadamente me tenga que traer sus publicaciones, por ejemplo, si no que en la publicación guardaré una referencia al usuario, por lo que tendré que realizar dos consultas a la base de datos, pero será más rápido). 
Diagrama:

![Diagrama persistencia de la información](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/diagramapersistenciainfo.JPG)

Como se puede observar, se reutiliza el propio diagrama de clases con los datos de cada clase para marcar qué es lo que va a contener cada documento.
**Relaciones**
De izquierda a derecha:
-	Mensaje: Contendrá los elementos de la clase mensaje y el idEmisor y el idReceptor serán referencias a datos de la clase Usuario, que tendremos en el documento de usuarios.
-	Amistad: Contendrá dos referencias a datos de la clase Usuario que estarán en el documento de usuarios.
-	Usuario: Contendrá los datos del usuario sin más referencias.
-	Comentario: Contendrá los datos propios del comentario además de una referencia a datos de la clase Usuario (usuario que realiza el comentario), que estarán en el documento de usuarios y una referencia a los datos de la clase Publicación (publicación comentada), que estarán en el documento de publicaciones.
-	Publicación: Contendrá los datos propios de la publicación y una referencia a la clase Usuario (usuario que sube la publicación) cuyos datos estarán en el documento de usuarios. 

## **Arquitectura del sistema**
En los inicios de la informática, la programación era bastante difícil para la mayoría de las personas, pero con el tiempo se han ido descubriendo y desarrollando formas y guías generales para resolver problemas. A las mismas se les ha denominado arquitectura de software, por la semejanza con los planos de un edificio, debido a que la arquitectura indica la estructura, funcionamiento e interacción entre las distintas partes del software . 
Abordada desde el punto de vista técnico, la arquitectura de software es el diseño de más alto nivel de la estructura de un sistema:
- También denominada arquitectura lógica, integra un conjunto de patrones y abstracciones coherentes que proporcionan un marco definido y claro para interactuar con el código fuente del software. 
- Se selecciona y diseña con base en requisitos y restricciones.
      -	Objetivos: Prefijados por el sistema, no solo son de tipo funcional, sino que también incluyen      otros aspectos como el mantenimiento, la auditoría, flexibilidad e interacción con otros sistemas.
      -	Restricciones: Limitaciones derivadas de las tecnologías disponibles.
- Define de manera abstracta los componentes que llevan a cabo tareas de cómputo, sus interfaces y la comunicación entre los mismos. La arquitectura general del sistema especifica las distintas particiones físicas del mismo, su descomposición lógica en subsistemas de diseño y la ubicación de cada subsistema en cada partición . 

### **Arquitectura del Sistema Instadroid**
**Justificación**
Como bien he descrito a la hora de mostrar el diseño de la persistencia de datos, Instadroid necesita que los datos sean mostrados en tiempo real, por lo que cualquier cambio respecto a ellos deberá reflejarse automáticamente en la interfaz del cliente de la aplicación.
En este sentido, como ya he descrito, utilizaré Firebase ya que me otorga las herramientas necesarias a tal fin (se explicará Firebase de forma detallada en el apartado de herramientas de la implementación del proyecto).
Al utilizar Firebase, la arquitectura de Instadroid será una arquitectura en tiempo real que además utiliza arquitecturas basadas en servicios web y servicios. 
Una arquitectura en tiempo real es un software cuyo correcto funcionamiento depende de los resultados producidos por el mismo y del instante de tiempo en el que se producen esos resultados . Hay dos tipos:
-	Soft: Es aquel que se degrada si los resultados no se producen correctamente de acuerdo con los requisitos especificados.
-	Hard: Su funcionamiento será incorrecto si los resultados no se producen de acuerdo con la especificación temporal. 
Firebase ofrece estos servicios de consulta de datos en tiempo real, por lo que, en nuestra implementación, cuando un usuario comenta una foto, otro usuario que esté viendo los comentarios de la misma foto verá el comentario aparecer al momento, sin necesidad de “refrescar” la pantalla. 
Una arquitectura orientada a servicios (SOA) es una forma de pensar en servicios, su construcción y resultados. Cada servicio es una representación lógica de una actividad de negocio que tiene un resultado de negocio específico, por ejemplo, comprobar el crédito de un cliente . 
Firebase, ofrece distintos servicios, si un usuario quiere autenticarse lo hará contra el servicio de autenticación de Firebase. Si un usuario quiere subir una publicación los datos de esta se subirán al servicio de base de datos (Firestore) y la imagen se subirá a el servicio de almacenamiento (Storage). 
Finalmente, una arquitectura orienta a servicios web es muy similar a la anterior, utilizando un conjunto de protocolos y estándares que sirven para intercambiar datos entre aplicaciones. Nos permiten intercambiar datos entre aplicaciones programadas en distintos lenguajes. Estos estándares utilizados han sido muchos, pero principalmente en los últimos años se utiliza el estándar REST (Representational State Transfer), que utiliza los verbos del protocolo HTTP proporcionando una API que utiliza los verbos para poder realizar distintas operaciones entre la aplicación que ofrece el servicio web y el cliente . 
Todo el conjunto de herramientas de Firebase se puede mirar como un servicio Web , que expone una API Rest a la que nosotros le enviamos peticiones, solo que Firebase facilita librerías a los distintos lenguajes de programación con métodos que se encargan de realizar estas peticiones. Por lo que, en realidad, la comunicación con Firebase es con el protocolo HTTP, aunque nosotros no lo “escribamos” específicamente. 
Así, por ejemplo, cuando hacemos un set a una colección de datos en realidad estamos mandando esos datos vía POST.
**Diagrama de la arquitectura**
![Diagrama de la arquitectura Instadroid](https://github.com/CarlosDez23/Instadroid/blob/master/documentacion/graficos/arquitecturasolucion.JPG)
Instadroid está conformado por un cliente (aplicación móvil), válido para ambos sistemas operativos (Android y iOS) y que utiliza como Backend Firebase. Como podemos ver, la parte de Firebase está dividida entre los distintos servicios que utilizaremos en el desarrollo de nuestra aplicación:
- Autenticación
Cuando el usuario se autentica lo hace contra el servicio de autenticación de Firebase, como por ejemplo signInWithEmailAndPassword, que autenticará a un usuario con su email y contraseña. 
- Firestore
Se trata de la base de datos en tiempo real (ya entraremos en detalles en el punto oportuno). Cuando el usuario suba una publicación o actualice su información de usuario se registrará en esta base de datos NoSQL. 
- Storage
Es el servicio de almacenamiento de ficheros. Aquí almacenaremos todas las imágenes de la aplicación en vez de guardarlas en los propios documentos de la base de datos como cadena codificada a base 64. 
La comunicación utilizada por las dos partes del sistema es el protocolo HTTP, como ya expliqué antes. He añadido una serie de métodos que utiliza Firebase en sus librerías para mostrar como cada uno de ellos es en realidad una petición HTTP. 



