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
