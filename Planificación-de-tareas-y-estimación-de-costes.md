# **Planificación de tareas y estimación de costes**
## **Planificación y organización de tareas**
Para la planificación y organización de tareas he utilizado, principalmente 2 herramientas. En primer lugar, GitKraken boards , que ofrece la posibilidad de crear un tablero Kanban para poder organizar las tareas del proyecto. Además, estas tareas se pueden descomponer en tareas más pequeñas en modo de CheckList. Lo mejor de GitKraken es que podemos establecer una fecha en la que queremos terminar cada tarea, pudiendo luego acceder a una vista Timeline en la que podemos ver de forma muy clara como van a avanzar nuestras tareas en el tiempo. Este es el timeline para el proyecto Instadroid:
[[https://raw.githubusercontent.com/CarlosDez23/Instadroid/master/documentacion/graficos/timeline.JPG|Timeline del proyecto]]
Como se puede ver las tareas de presentación del proyecto ya realizadas ya han pasado su fecha de entrega.
A continuación, este es un detalle de la estimación temporal de las tareas (de momento está hecho para una hipotética entrega el 17 de diciembre, pudiendo ser modificado si finalmente esta entrega es posteriormente)
**25 de octubre**
Hitos que finalizar:
-	Planificación de tarareas y estimación de costes. Detalle de la tarea
[[https://raw.githubusercontent.com/CarlosDez23/Instadroid/master/documentacion/graficos/2.JPG|Tarea 2]]

-	Análisis de la solución. Detalle de la tarea:
[[https://raw.githubusercontent.com/CarlosDez23/Instadroid/master/documentacion/graficos/3.JPG|Tarea 3]]

**8 de noviembre**
Hito que finalizar: 
-	Diseño de la solución. Detalle de la tarea:
[[https://raw.githubusercontent.com/CarlosDez23/Instadroid/master/documentacion/graficos/4.JPG|Tarea 4]]

**29 de noviembre**
Hito que finalizar:
-	Implementación de la solución. Detalle de la tarea:
[[https://raw.githubusercontent.com/CarlosDez23/Instadroid/master/documentacion/graficos/5.JPG|Tarea 5]]

**6 de diciembre**
Hito que finalizar: 
-	Testeo y pruebas de la solución. Detalle de la tarea:
[[https://raw.githubusercontent.com/CarlosDez23/Instadroid/master/documentacion/graficos/6.JPG|Tarea 6]]

**14 de diciembre**
Hito que finalizar:
-	Lanzamiento. Detalle de la tarea:
[[https://raw.githubusercontent.com/CarlosDez23/Instadroid/master/documentacion/graficos/7.JPG|Tarea 7]]

**16 de diciembre**
Hito final:
-	Valoración conclusiones y bibliografía. Detalle de la tarea:
[[https://raw.githubusercontent.com/CarlosDez23/Instadroid/master/documentacion/graficos/8.JPG|Tarea 8]]

Finalmente, este es el **aspecto final** del tablero:
[[https://raw.githubusercontent.com/CarlosDez23/Instadroid/master/documentacion/graficos/tablero.JPG|Tablero de Instadroid]]

Este tablero es para organización personal, ya que me gusta más que todas las demás alternativas, de igual manera se puede consultar su versión pública en el repositorio en GitHub del proyecto: https://github.com/CarlosDez23/Instadroid/projects

## **Uso de GitFlow como flujo de trabajo**
El flujo de trabajo GitFlow se basa principalmente en que nuestro repositorio tendrá dos ramas, una llamada develop y la máster. La rama develop es donde convergen todas las ramas de desarrollo y la rama máster es nuestra rama principal o de producción .
En el repositorio de Instadroid igualmente se utiliza GitFlow como flujo de trabajo:
Como se puede observar, se ven
las dos ramas de trabajo (develop
y master).
[[https://raw.githubusercontent.com/CarlosDez23/Instadroid/master/documentacion/graficos/gitflow.JPG|Gitflow de Instadroid]]

## **Wiki del proyecto**
Para finalizar, como herramienta para documentar el proyecto, he utilizado la Wiki de GitHub que nos permite añadir información acerca del proyecto en el propio repositorio. 
Esta herramienta que ofrece GitHub se trata de un espacio en el que podemos alejar la documentación , por lo que toda la documentación hecha y por hacer estará reflejada ahí. 

## **Estimación de costes**
1.	Estimación de costes
La estimación de costes es un proceso que consiste en desarrollar una aproximación a los recursos monetarios necesarios para completar las actividades del proyecto. Se trata de una predicción basada en la información que tenemos disponible en un momento dado. 
En el marco que nos atañe, el desarrollo de software es muy complicado determinar el tiempo y esfuerzo que tomará realizar un proyecto. Esto se debe a que la estimación de costes de software es esencialmente difícil , y los seres humanos somos bastante malos prediciendo resultados absolutos. No hay dos proyectos software iguales, por lo que no hay una “Biblia” acerca de cómo realizar estimaciones de costes sobre estos proyectos. Hay que tener en cuenta la cantidad de parámetros que conforman la existencia de los proyectos software, que muchas veces lo que parecen problemas simples se vuelven mucho más problemáticos cuando se los aborda desde el punto de vista técnico.
Con la llegada de las metodologías ágiles se ha cambiado la forma en la que se monetizan las aplicaciones, ya que estas no buscan establecer un coste inicial acerca de cuánto va a costar realizar x aplicación, si no que van estimando el coste del proyecto conforme el proyecto se va creando. De manera que, los contratos ágiles se enfocan en lo siguiente :
-	Paquetes de trabajo a precio fijo: Como bien sabemos el proyecto se divide en subtareas que se van lanzando, por lo que a cada subtarea se le establece un precio en función del esfuerzo que le ha costado a la empresa desarrollarla (no cuesta lo mismo realizar un chat que realizar un formulario)
-	Terminación anticipada: De forma general, significa que el cliente puede terminar el proyecto antes de lo esperado si ya se ha entregado un gran porcentaje del producto y se encuentra satisfecho con el resultado. 
-	Cambios flexibles: En un proyecto ágil, el cambio debe de ser un elemento transversal. De forma que, cualquier cambio que el equipo de desarrollo acuerde hacer sobre el producto (mientras tenga el mismo valor) debe ser correctamente estimado entrega en cuestión que en ese momento el equipo de desarrollo esté completando. 
Como Instadroid se va a llevar a cabo siguiendo la metodología ágil, necesitamos tener esto muy en cuenta para realizar las distintas estimaciones sobre las entregas que se van a ir remitiendo a cliente. 
En primer lugar, partimos de la base de que el coste de una aplicación móvil de tipo red social oscila entre los 15.000 € y 25.000€ . Pero claro, esto es contando con que la empresa ya está asentada. En este caso nosotros somos un startup, que empezamos desde 0 y que necesitamos local, hardware, contrataciones, etc.
Teniendo esto en cuenta, voy a dividir los costes que la empresa va a afrontar de la siguiente manera: 
Costes tecnológicos
Son aquellos entre los que se van a incluir los ordenadores, las redes y su disposición, si necesitamos un servidor, etc.
Resumen de los costes tecnológicos de Instadroid:
DESCRIPCION	PRECIO
Ordenadores. Necesitamos ordenadores que sean capaces de emular tanto Android como IOS, por lo que utilizaremos dispositivos de la marca Apple. En este caso será un MacBook Pro de 13 pulgadas, 8 GB de RAM, 512 GB de almacenamiento SSD y procesador Intel Core I5 de octava generación .


	


1749€ x 6 = 10494 €
Monitores. Necesitaremos uno por cada ordenador. En este caso utilizaremos el ASUS VZ249HE-W, ya que incorpora el eye-care (primer mecanismo para la prevención de riesgos laborales). Tiene 24 pulgadas, entrada HDMI y definición de 1920x1080 .	


129€ x 6 = 774 €

Periféricos: Necesitamos un teclado y un ratón para cada ordenador. En este caso, compraremos un pack de teclado y ratón Logitech .	
58.36€ x 6 = 350.16 €

Para unificar la conexión de red de las estaciones utilizaremos un switch  de 8 puertos, que meteremos en un armario rack . De igual manera se facilitará un cable ethernet  para cada estación de trabajo.	
Switch  23 €
Armario Rack  53 €
Cable ethernet  9.14 € x 6 = 54.84 €
Total  130.84 €
También utilizaremos un servidor NAS  con fines de almacenaje y parar crear una nube propia para guardar todos los documentos y archivos importantes como copias de seguridad. El SO será Ubuntu Server. 	

1092.42 €
Por último, licencias de ofimática, necesarias en cualquier proyecto. En este caso utilizaremos Microsoft 365 debido a la buena integración que tienen entre sus herramientas.	
10.50€ x usuario/mes
Tarifa mensual con 6 usuarios: 63 €/mes
4 meses de proyecto  252 €
Licencia de GitHub pro, para llevar a cabo el control de versiones del código	4€/mes/usuario  24€/mes x 4 meses = 96 €
TOTAL	14412.68 €

Costes de local y proveedores
Aquí vamos a incluir los cotes referentes al alquiler del local, la luz, el agua, el internet, servicio de limpieza. 
DESCRIPCIÓN	PRECIO
Local. Como nuestra actividad va a ser desarrollada en Ciudad Real, utilizaremos un local en alquiler para desempeñar el desarrollo de la aplicación .	
400 €/mes x 4 meses de proyecto = 1600 €
Luz. Utilizaremos el proveedor HolaLuz, que ofrece importantes descuentos a PYMES .	
500 € cada dos meses = 1000 €
Agua. Utilizamos el proveedor de agua local 	60 € cada dos meses = 120 €
Internet. Utilizaremos el proveedor Autónomos y Fibra móvil , que nos ofrece 600mb. 
	
49€/mes x 4 meses = 196 €
Limpieza del local. 1 hora todos los días se limpiará el local, la media  de los servicios de limpieza en Ciudad Real son 10€/hora.	
50€/semana  200€/mes x 4 = 800 €
Servicio ajeno de prevención de riesgos laborales. Se encargará de dar a los trabajadores la formación necesaria y aconsejará a la empresa sobre que acciones preventivas tomar. Yo estuve trabajando en uno por lo que sé los precios más o menos por nuestra actividad. Adjunto la página 	


220 €/año 
	TOTAL	3936 €

Costes de recursos humanos
En Instadroid contaremos con 4 desarrolladores, 1 analista y 1 jefe de proyecto, en este caso, yo. Se establecerán, pues, 3 capas de sueldos:
PUESTO	SALARIO
Analista 	1967.35€/mes x 4 meses = 7869.42 €
Jefe de proyecto 	2768.42€/mes x 4 meses = 11073.71 €
Desarrollador 	1436.42€/mes x 4 meses = 5745.71 €
TOTAL	24688.84 €

Costes de despliegue
Lo que nos va a costar desplegar el servidor y las aplicaciones en los dos market de aplicaciones de Android e IOS respectivamente.
En el caso de despliegue en AWS es complicado de cuantificar porque te cobran en función de las peticiones, por lo que adjunto el enlace de la tabla de precios como referencia .
En el caso de la aplicación Android pagaremos poco más de 20 euros por subirla al Play Store y no tendremos que pagar nunca más, y esta cuota nos valdría para subir todas las aplicaciones que queramos .
COSTES TOTALES	43.152,52 €

En IOS tendremos que pagar cerca de 95 euros cada año para poder seguir subiendo aplicaciones y manteniéndolas en el App Store . 
2.	Herramientas a utilizar (esta parte es ampliable)
Las herramientas a utilizar son las siguientes:
Para el desarrollo de código, vamos a utilizar Visual Studio Code, es una solución de código abierto, fácilmente extensible y muy ligero debido a que se trata de un editor de texto y no de un IDE. Está desarrollado para Windows, Linux y macOS. Incluye depuración, control integrado con Git y se puede extender con diversas extensiones para soportar los lenguajes que necesitemos. Este editor de texto se basa en Electron un framework que permite utilizar Chromium y Node.js para desarrollar aplicaciones de escritorio . 






Para todas las tareas de ofimática utilizaremos Office 365, un conjunto de programas que incluyen Word, Excel, Outlook (cliente de correo) y demás herramientas de sobra conocidas . 




Para poder probar las aplicaciones utilizaremos los emuladores de iPhone y Android. 
Para el control de código fuente utilizaremos Git y GitHub. Para gestionar estas herramientas utilizaremos GitKraken, que además incorpora GitKraken boards, que es un gestor de incidencias a travaés de un tablero Kanban. Esto nos ayudará a descomponer el proyecto en pequeñas tareas y poder planificarlas todas de forma muy ordenada. Para ponernos un poco en contexto, GitKraken es utilizado por empresas como Netflix, Tesla y Apple . 
 

3.	Prevención de riesgos 
	Riesgos laborales
Se entiende por prevención el conjunto de actividades o medidas adoptadas en todas las fases de la actividad de la empresa con el fin de evitar o disminuir los riesgos derivados del trabajo. Estos riesgos del trabajo son riesgos laborales, que es la posibilidad de que un trabajador sufra un determinado daño derivado del trabajo. Estos daños pueden ser enfermedades, patologías o lesiones . Para más información acudir a la Ley 31/1995, de 8 de noviembre de 1995, de prevención de riesgos laborales o LPRL . 
En este caso, al ser una empresa de informática hay que prestar especial atención a :
-	Dolores de espalda y otros trastornos musculoesqueléticos
-	Fatiga visual
Nuestra acción prevención de riesgos laborales se centrará, principalmente:
-	Facilitar un puesto de trabajo adecuado, silla adecuada, escritorio a altura correcta, teclado separado del monitor, buena iluminación y ventilación. La luz debe ser en su mayoría natural y debe entrar por un lado del trabajador, ya que no es bueno que le dé por detrás y se refleje en el monitor. 
-	Facilitar herramientas ergonómicas: pantallas con eye-care, teclados con una franja para apoyar correctamente las muñecas.
-	Obligación de levantarse y estirar se cada hora.
Fuera de los riesgos específicos del sector habrá que adecuar el local, especificando sus salidas de emergencia y proveyéndolo de sistemas para evacuación de incendios (extintores) de acuerdo con las normativas vigentes . De igual manera, como vamos a contratar un servicio de prevención de riesgos laborales ajeno, ellos se encargarán de ofrecernos la información necesaria que complemente a esta. 




	Riesgos específicos de proyectos software
La gestión de riesgos es una actividad de protección dentro de la gestión de proyectos, encargada de identificar, mitigar y monitorizar los riesgos que pudieran afectar a la ejecución y viabilidad del proyecto .
Estos riesgos pueden ser de 3 tipos:
-	Riesgos del proyecto: Ponen en peligro al plan, si se producen supondrá un mayor esfuerzo y dinero.
-	Riesgos técnicos: Ponen en peligro la calidad del producto final.
-	Riesgos del negocio: Ponen en peligro la realización del proyecto, si se cumplen, el proyecto se cancela. 
Las principales causas que incrementan el nivel de riesgo en un proyecto son :
-	Caer en alguno de los errores típicos
-	Desarrollar sin metodología
-	No tener una correcta estimación, evaluación y administración de los riesgos
En Instadroid, hemos establecido una política clara en cuanto a los riegos a los que nos enfrentamos: 
RIESGO	ACCIÓN
Falta de conocimiento de la metodología o sobre algún paso para la consecución del proyecto	Se garantizará la contratación de personal que conozca las tecnologías a implementar. De igual manera se distribuirá material formativo.
Desarrolladores ineficientes	Se procederá a su despido por circunstancias económicas

Falta de organización del equipo	Se van a utilizar herramientas como GitKraken Boards que favorecen la organización del trabajo en equipo

Poca retroalimentación del cliente	Se le instará a contestar las preguntas que sean necesaria. Utilizaremos metodología ágil para tener este feedback continuo del cliente.


Mala elección de herramientas	Se intentará estar al día sobre nuevas herramientas que nos pudieran ayudar de mejor forma a las actuales. Tendremos segundas opciones, como en el caso del editor cambiar de visual studio code a Atom o Sublime Text


Pérdida de código fuente o archivos	Disponemos de un servidor NAS, en el que haremos copia de todo nuestro trabajo, además lo tendremos en la nube y el servidor hará copia de seguridad todos los días

Conflictos entre miembros del equipo	Se instará a su profesionalidad y en caso contrario se les sancionará siguiendo el artículo 58 del Estatuto de los Trabajadores .
Cambio de la plataforma sobre la que funcionará el software	Habrá qué ver qué ha cambiado y cómo nos afecta, por eso mejor no utilizar código nativo y utilizar algún framework 

El cliente insiste en involucrarse en cuestiones técnicas	Se le debe explicar amablemente hasta dónde pueden ser útiles sus conocimientos. Si el cliente tiene formación técnica mejor, estará más involucrado 

Mala calidad del producto final 	Se pospone el lanzamiento y si es necesario se rehace el equipo para ofrecer siempre la máxima calidad en nuestros productos
No hay suficiente gente para el tamaño del proyecto	Se procederá a realizar más contrataciones


Retraso en una entrega	Se debe trabajar hasta terminarla (siempre dentro de lo razonable y dentro de los límites legales). Habrá que descontar del precio ofertado al cliente debido a nuestro retraso. Siempre cumpliremos nuestra palabra. 

El usuario final insiste en nuevos requisitos	Se aceptará el mismo y se le informará de los cambios en cuanto al precio acordado.
Si el requisito no se puede integrar se le explicará igualmente
Interfaz o código mal implementada/o	Se vuelve a diseñar e implementar 
El producto depende las normativas del gobierno	Estar siempre al tanto de estas normativas para estar siempre bajo el amparo de la ley












