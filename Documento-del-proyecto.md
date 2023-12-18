# decide-part-lorca-1

* grupo 1
* Curso escolar: 2023/2024
* Asignatura: Evolución y gestión de la configuración
## Miembros del equipo:
| Miembro     | Implicación   |
| ------------ | ------------ |
|Benítez Ruis Díaz, Francisco Sebastián (https://github.com/sebasruii)|	8|
|Bernal Caunedo, Álvaro Jesús (https://github.com/alvarobernal2412)|	10|
|Campos Mejías, Gonzalo (https://github.com/goncammej)|	10|
|Delgado Pallares, David (https://github.com/davdelpal1)|	5|
|Gallardo Pelayo, Alejandro (https://github.com/Thealean28)|	8|
|García Berdejo, José María (https://github.com/josgarber6)|	8|
|García Ruíz, Manuel (https://github.com/mangarrui)|	6,75|
|Gónzalez Frías, Álvaro (https://github.com/alvgonfri)|	10|
|Jímenez del Villar, Juan Antonio (https://github.com/JuanAntonioJimenezdelVillar)| 8|
|López-Benjumea Novella, Alberto Miguel (https://github.com/alblopnov)|6,5|
|Martín Acuña, Joaquín (https://github.com/jmartinacu)|	9|
|Medina Durán, Alejandro (https://github.com/alejandromd)|	10|

# Enlaces de interés:
* [repositorio de código](https://github.com/EGC-23-24/decide-part-lorca)
* [sistema desplegado](https://decide-part-lorca.onrender.com/)

## Indicadores del Proyecto

| Miembro del Equipo | Horas (HH) | Commits (XX) | Líneas de Código (YY) | Pruebas (ZZ) | Issues (II) | Incremento |
|--------------------|------------|--------------|------------------------|--------------|-------------|-------------|
| Benítez Ruis Díaz, Francisco Sebastián (https://github.com/sebasruii)|65|27|400|8|15|Autenticación con redes sociales|, implementación de multiple choice en Voting y Booth|
|Bernal Caunedo, Álvaro Jesús (https://github.com/alvarobernal2412)|70|90|650|14|21|Impementación del comment questions en el módulo voting|
|Campos Mejías, Gonzalo (https://github.com/goncammej)|70|31| |6|13|Interfaz de multiple questions módulo booth|
|Delgado Pallares, David (https://github.com/davdelpal1)|50|26| |23|0|Gestión de la interfaz del censo|
|Gallardo Pelayo, Alejandro (https://github.com/Thealean28)|60|45||21|11|
|García Berdejo, José María (https://github.com/josgarber6)|60|33|1000|16|12|Implementación del voto por preferencia en el módulo Voting|
|García Ruíz, Manuel (https://github.com/mangarrui)|60|22|600|9|11|Interfaz de listado de votaciones de cada usuario|
|Gónzalez Frías, Álvaro (https://github.com/alvgonfri)|65|72|1200|52|11|configurador para el administrador|
|Jímenez del Villar, Juan Antonio (https://github.com/JuanAntonioJimenezdelVillar)|60|24|350|5|15|Soportar todos los tipos de votaciones en el postprocesado|
|López-Benjumea Novella, Alberto Miguel (https://github.com/alblopnov)|55|23| |11|9|Implementación del voto si/no|
|Martín Acuña, Joaquín (https://github.com/jmartinacu)|70|67|700|11|19|Implementación de todos los tipos de votación en el módulo store|
|Medina Durán, Alejandro (https://github.com/alejandromd)|60|53|725|13|17|Mostrar datos en tiempo real en visualizer|

## Integración con otros equipos

- Los dos equipos decide-part-lorca-1 y decide-part-lorca-2 nos hemos integrado completamente donde en cada modulo se ha contribuido por parte de los dos equipos.

## Resumen ejecutivo

El presente trabajo tiene como objetivo presentar un proyecto de mejora de un software de votaciones que se utiliza en diferentes ámbitos y situaciones, tales como elecciones políticas, consultas ciudadanas o encuestas de opinión. El software de votaciones es una herramienta fundamental para el ejercicio de la democracia y la participación ciudadana, ya que permite expresar la voluntad de los electores y obtener los resultados de forma rápida y eficiente. Sin embargo, el software actual presenta algunas limitaciones y problemas que afectan a la calidad del servicio y a la confianza de los votantes. Entre estos problemas se encuentran los siguientes:

- Bajas funciones: el software no permite el uso de distintos tipos de votaciones, teniendo, por eso, una carente modalidad a la hora de realizar una votación.
- Escasa transparencia: el software no ofrece suficiente información sobre el proceso electoral, ni permite la verificación independiente de los resultados.
-Diseño de interfaz de administrador desfasada: La experiencia del administrador a la hora de gestionar las votaciones mediante la interfaz de usuario no es de la más satisfactoria.
Para solucionar estos aspectos, se propone una serie de incrementos que mejoren los problemas descritos anteriormente. Estas mejoras permitirán aumentar la confianza y la participación de los votantes, así como garantizar la integridad y la veracidad de los resultados electorales. Las mejoras propuestas son las siguientes:

- Mejora de la accesibilidad: se mejorará la interfaz del sistema para adaptar el software a las necesidades y preferencias de cada votante, ofreciendo interfaces personalizadas y accesibles. 
-Ampliación de características: Se dará soporte a mas tipos de votaciones como votación por preferencia, opción de elegir si o no, y respuesta abierta donde el votante contesta con un comentario.
- Mejora de la transparencia: se mostrará información durante las votaciones, donde todos los actores del proceso electoral puedan acceder a la información relevante y verificar sus resultados. Además, se empleará el postprodesado de los datos para generar informes detallados y estadísticos sobre el desarrollo y el resultado del proceso electoral por cada tipo de votación.

El proyecto se ha desarrollado siguiendo una metodología ágil y colaborativa, involucrando a todos los miembros de los dos grupos para mejorar un producto con mejores características, mejor accesibilidad y transaparencia. Se ha realizado un análisis de requisitos, un diseño de la arquitectura, una implementación de las funcionalidades y una evaluación de la calidad y el impacto del software. Los resultados obtenidos muestran que el software mejorado cumple con los objetivos planteados. El proyecto se ha realizado en un plazo razonable, cumpliendo con las fechas de entrega. Se concluye que el proyecto es viable y beneficioso para mejorar el sistema de votaciones.


## Descripción del sistema

El sistema de votaciones es una aplicación web que tiene como objetivo facilitar la participación ciudadana en los procesos electorales de forma segura, transparente y eficiente. El sistema se compone de varios subsistemas que se encargan de diferentes aspectos del proceso electoral, desde la identificación de los votantes hasta la publicación de los resultados, pasando por el registro y el recuento de los votos. El sistema se basa en el proyecto Decide Voting, que es un software libre y abierto que ofrece una plataforma de votación electrónica basada en tecnologías innovadoras y estándares abiertos.
1.  **Arquitectura del Sistema:**

1.1.  **Módulos Funcionales:**

El producto se compone de diversos módulos funcionales que abarcan áreas clave de la votación electoral. Entre ellos se incluyen:

-	Modulo Booth: se encarga de gestionar las estaciones de votación y facilitar la emisión de votos. Implementa protocolos de seguridad para garantizar la autenticidad del votante y la integridad del voto, además de asignar recursos de manera eficiente para minimizar el tiempo de espera.
-	
-	Modulo Census: administra el registro de votantes, verificando la elegibilidad y garantizando que cada votante tenga derecho a participar en el proceso electoral.
-	Modulo MixNet: facilita la transmisión segura de votos entre las estaciones de votación y el sistema central. Implementa técnicas de mezcla de votos para preservar el anonimato del votante y asegurar la confidencialidad de la elección.
-	Modulo Postproc: se encarga de realizar el recuento y verificación de votos de manera automatizada. Aplica algoritmos avanzados para garantizar la precisión y la integridad del resultado electoral, proporcionando información confiable en tiempo real.
-	Modulo Store: gestiona el almacenamiento seguro de datos electorales, incluyendo la información del censo, los votos emitidos y los resultados finales. Utiliza tecnologías de almacenamiento distribuido para garantizar la resistencia a fallos y la disponibilidad continua de la información.
-	Modulo Visualizer: ofrece herramientas de visualización interactivas para representar gráficamente los resultados electorales. Permite a los administradores y votantes explorar y comprender fácilmente los datos generados durante el proceso de votación.
-	Modulo Voting: implementa un sistema de votación. Utiliza algoritmos de consenso para registrar de manera inmutable cada voto, garantizando la transparencia y la resistencia a manipulaciones. También es donde se realiza el desencriptado de los votos y su recuento una vez la votación ha terminado.


1.2. **Capa de Presentación:**

La interfaz de usuario proporciona una experiencia un poco amigable e intuitiva para votantes y administradores debido al uso de la interfaz de Django por defecto de administrador.

1.3 **Comunicación entre Módulos:**

La comunicación entre módulos se implementa mediante servicios web RESTful facilitando esta comunicación. Se prioriza la descentralización y la redundancia para garantizar la operatividad continua incluso en circunstancias adversas.

1.4. **Capa de Datos:**

La base de datos distribuida almacena de manera segura todos los datos electorales. Se implementan medidas de seguridad avanzadas para proteger la confidencialidad y la integridad de la información almacenada. Se usa PostgreSQL como tecnología de base de datos.

2. **Cambios Implementados para el Proyecto:**

2.1. **Ampliación de tipos de votaciones:**

En el marco de la evolución y mejora continua del Sistema de Gestión de Votaciones, se ha llevado a cabo una significativa ampliación en la diversidad de tipos de votaciones que la plataforma puede gestionar. Estas mejoras buscan adaptar el sistema a una gama más amplia de contextos electorales, promoviendo la flexibilidad y la personalización según las necesidades específicas de cada proceso de votación.

2.1.1. **Votación por Orden de Preferencia:**

La Votación por Orden de Preferencia es una modalidad que permite a los votantes clasificar las opciones según sus preferencias. En este tipo de votación, los participantes tienen la libertad de asignar un orden específico a las opciones disponibles. Cada opción recibe un rango, y la elección ganadora se determina considerando las preferencias de todos los votantes. Este enfoque es valioso en situaciones con múltiples candidatos o propuestas, ya que proporciona una representación más precisa de las preferencias de la comunidad.

2.1.2. **Votación con Opción de Sí o No:**

La Votación con Opción de Sí o No es una modalidad sencilla y directa que permite a los votantes expresar su posición sobre una única cuestión. En este tipo de votación, los participantes eligen entre dos opciones: "Sí" o "No". Este método es eficaz para consultas rápidas y decisiones binarias, proporcionando claridad en la elección de la comunidad.

2.1.3. **Votación con Comentario:**

La Votación con Comentario permite a los votantes expresar su respuesta proporcionando un campo de texto para justificar su decisión. Cada participante tiene la opción de agregar comentarios que expliquen su perspectiva, ofreciendo una valiosa retroalimentación cualitativa que puede ser considerada en la evaluación de los resultados. Este enfoque fomenta la participación activa y facilita la comprensión de las razones detrás de las elecciones de la comunidad.

Estas ampliaciones en los tipos de votaciones ofrecen una mayor diversidad y flexibilidad, permitiendo adaptar la plataforma a una variedad más amplia de contextos electorales. Desde decisiones complejas con múltiples opciones hasta consultas simples de "Sí" o "No", así como la posibilidad de recoger comentarios detallados, la plataforma ahora abarca un espectro más amplio de necesidades en procesos democráticos. Estas opciones permiten a los organizadores personalizar las votaciones según los requisitos específicos de cada situación, mejorando la adaptabilidad y utilidad general del sistema.

2.2. **Ampliacion del Módulo Postproc:**

El Módulo Postproc, que desempeña un papel crucial en la Plataforma de Gestión de Votaciones, ha experimentado una significativa ampliación para dar cabida a los nuevos tipos de votación introducidos en la versión mejorada del sistema. Además, se ha integrado un método adicional que convierte los datos desencriptados a formato ASCII, contribuyendo a facilitar su manejo y análisis.
Esta ampliación del Módulo Postproc no solo refuerza la capacidad del sistema para gestionar tipos de votación más diversos, sino que también mejora la capacidad de análisis y presentación de resultados. La integración del método de conversión a ASCII agrega una capa adicional de flexibilidad y facilidad de manejo de datos, contribuyendo así a la eficiencia global de la Plataforma de Gestión de Votaciones Descentralizadas.

2.3. **Mejoras en la Interfaz de Usuario:**

Se han introducido mejoras en la interfaz de usuario mostrando datos a tiempo real para proporcionar retroalimentación clara al votante. Se ha optimizado la visualización de resultados añadiendo una seria de graficas para facilitar la interpretación de los datos electorales. También se ha extendido el soporte de las interfaces necesarias para los nuevos tipos de votación añadidos.

2.4. **Autenticación con Redes Sociales:**

Como parte de la mejora continua de la Plataforma de Gestión de Votaciones, se ha implementado la funcionalidad de autenticación con redes sociales. Esta adición ofrece a los usuarios una opción conveniente y segura para acceder a la plataforma utilizando sus cuentas en redes sociales existentes. Esta mejora no solo simplifica el proceso de autenticación, sino que también amplía las opciones disponibles para los votantes, mejorando la accesibilidad y la participación.

Integración con Plataformas de Redes Sociales:

La plataforma ahora permite a los usuarios autenticarse utilizando sus cuentas en plataformas de redes sociales populares, como Facebook, Twitter, o Google. Se ha establecido una integración segura que cumple con los estándares de seguridad y privacidad.
Simplificación del Registro y Acceso:

La autenticación con redes sociales simplifica significativamente el proceso de registro y acceso. Los usuarios pueden vincular sus cuentas de redes sociales a sus perfiles en la plataforma, eliminando la necesidad de recordar múltiples credenciales y agilizando la experiencia de usuario.
Mayor Accesibilidad y Participación:

Al ofrecer la opción de autenticación con redes sociales, la plataforma se vuelve más accesible para una audiencia más amplia. Los usuarios que prefieren utilizar sus cuentas de redes sociales existentes pueden hacerlo fácilmente, fomentando una participación más activa en los procesos de votación.

2.5. **Gestión de la Interfaz del Censo:**

Dentro del continuo desarrollo de la Plataforma de Gestión de Votaciones Descentralizadas, se ha implementado una mejora sustancial en la gestión de la interfaz del censo. Esta ampliación tiene como objetivo facilitar la administración y consulta del censo electoral, brindando a los administradores y votantes una experiencia más intuitiva y eficiente.

Esta mejora en la gestión de la interfaz del censo no solo simplifica la administración interna, sino que también mejora la experiencia del usuario, promoviendo la transparencia y la eficiencia en el proceso de votación. Al facilitar la consulta y edición del censo, la plataforma se adapta a las necesidades tanto de los administradores como de los votantes, contribuyendo a un proceso electoral más fluido y bien administrado.



2.6. **Ampliacion del módulo Store:**

Como parte de la evolución constante de la Plataforma de Gestión de Votaciones, se ha llevado a cabo una expansión integral en el Módulo Store para incorporar y gestionar todos los tipos de votación introducidos en la versión mejorada del sistema. Esta implementación fortalece la capacidad del sistema para almacenar y recuperar de manera eficiente datos diversos, garantizando la integridad y accesibilidad de la información de votación.

La implementación integral de todos los tipos de votación en el Módulo Store representa un paso fundamental para garantizar la cohesión y eficiencia del sistema. Al organizar y gestionar datos diversificados de manera efectiva, esta mejora contribuye a una infraestructura robusta que respalda la complejidad y diversidad de los procesos de votación, asegurando la confiabilidad y la integridad de la información almacenada.

## Vision global

Una visión global del proceso de desarrollo  

El proceso de desarrollo de nuestro proyecto se caracterizó por un enfoque estructurado y colaborativo, utilizando diversas herramientas y métodos para garantizar la eficiencia y la calidad del software producido.  

Desde la gestión de incidencias hasta la entrega y la implementación, cada fase está estrechamente integrada para garantizar un desarrollo fluido y controlado hemos utilizado diferentes tipos de pruebas para minimizar los errores posibles. 


3.1.  **Gestión de incidencias:**

Una incidencia es un problema que se ha detectado en la documentación o en el software de nuestro proyecto. En nuestro caso también puede ser tareas de implementación de nueva funcionalidad o de mejoras en el repositorio (integración continua, documentación,). 

Nuestro grupo ha seguido el siguiente protocolo para gestionar incidencias. 

Primero debe crearse una Issue que describa cuál es el problema del módulo o funcionalidad afectado. Tras hacerlo, se debe asignar a la persona responsable de realizar los cambios necesarios para corregir el error, además de etiquetar al equipo cuyo miembro está encargado de realizar dichos cambios, la gravedad del problema y qué de tipo de incidencia se trata (problema, mejora o nueva funcionalidad). 

Una vez hecho eso, el encargado debe crear una rama fix a partir de la rama afectada por la incidencia, trabajar en la corrección y/o implementación del problema/mejora y luego crear una Pull Request hacia la rama correspondiente (puede ser develop o una épica, dependiendo de la rama origen del problema). Si la rama es una épica, el responsable podría mergear directamente la rama fix, pero si se trata de develop habría que pasar por la revisión de al menos dos compañeros más para mergear y pasar todas las pruebas lanzadas en el workflow de forma favorable (Esto es algo bligatorio en nuestro repositorio) 

3.2.  **Gestión del código fuente:**

Nuestro equipo ha utilizado Gitflow para la gestión del código fuente de la siguiente manera: 

Se han creado ramas épicas por cada tarea de nueva funcionalidad a implementar, de forma que esas ramas épicas tenían asociadas ramas feature con los cambios de funcionalidad correspondientes y sus pruebas como estaba establecido en nuestra estrategia de ramas. 

A la hora de integrar cambios, se han utilizado las pull requests de forma que se crea una solicitud de extracción cada vez que una nueva funcionalidad sea implementada correctamente para fusionarla con develop. Una vez creada, buscamos posibles errores y si no se encuentran ninguno y la aplicación funciona como debería, se requerirán dos revisores que verificaran los cambios. Para finalizar si en la integración continua no se detectan fallos, se podrá realizarla fusión de la rama.  

 

Como gestor de versiones hemos utilizado git y como repositorio GitHub, donde en nuestro caso, personas de diferentes grupos han trabajado en el mismo módulo y para que esas personas pudiesen mantener ese módulo lo más actualizado posible se consideró más útil que se trabajase en un mismo repositorio llamado “decide-part-lorca”. 

Cabe destacar que tenemos una política de versionado con la siguiente estructura: Mayor.Menor.Parche, donde Mayor indica cambios de funcionalidad que rompen la compatibilidad, Menor son cambios relativos a mejoras o nuevas funcionalidades que no rompen la compatibilidad y Parche indica que se han detectado pequeños bugs que han sido corregidos. 

3.3.  **Gestión de pruebas:**

En nuestro proyecto hemos implementado diferentes casos de prueba dependiendo del módulo a probar, aunque en general hemos realizado pruebas de vistas dinámicas usando selenium, que en algunas ocasiones se han combinado con tests de integración y de regresión para realizar una suite de prueba aún más específica teniendo siempre en cuenta los posibles casos negativos para evitar que suceda un desastre durante la ejecución de la aplicación. 

Además, se han realizado tests de vistas estáticas usando la api de decide y pruebas unitarias tanto con persistencia como sin persistencia, y algunas pruebas de carga. 

En cuanto a la técnica de diseño de casos de prueba, hemos realizado las pruebas en función de los casos de uso, es decir, cada método de prueba simula un caso de uso específico por tanto hemos aplicado un enfoque modular en el diseño de nuestros casos de prueba. 

3.4.  **Proceso y ciclo de integración continua:**

En nuestro proyecto el ciclo de integración continua se ha basado en el uso de workflows de GitHub para el lanzamiento de un job que arranca la aplicación en GitHub y ejecuta todos los tests verificando que pasen correctamente. Si los requisitos de despliegue con las dependencias fallan o los tests fallan, nos llega una notificación en la que se nos avisa de que algo no ha ido bien en la fase de integración y que tenemos que corregir esos errores para que la aplicación en su conjunto funcione correctamente. Además, hay un workflow específico que se encarga de crear una incidencia en caso de que el workflow de pruebas falle debemos modificar el archivo issues.yml.  

Esos workflows los tenemos configurados en una carpeta denominada .github/workflow en la que tenemos un archivo .yml en el que residen los jobs que tenemos, que, como hemos mencionado anteriormente, están programados para lanzar la aplicación y testearla. 

Cabe destacar que los workflows sólo los ejecutamos al crear una solicitud de fusión del código, añadiendo la etiqueta “ready” a la pull request. Si algo falla tendríamos que seguir el proceso de gestión de incidencias definido en nuestro proyecto. Junto al uso de codacy que ha revisado todo nuestro código automatizando el análisis. 

Para finalizar el uso de celery lo utlizamos para comprar de forma asíncrona que la fecha de votación se cumple. 

3.5.  **Estrategia de despliegue:**

Para el despligue en local hemos usado varias herramientas. La más básica ha sido runserver del propio django con el que se puede acceder a la aplicación a través de una url como http://localhost:8000/ por ejemplo. Sin embargo, nosotros como equipo hemos conseguido desplegar en docker, vagrant y render nuestro decide; utilizando para ello algunas técnicas vistas en clase. 

La estrategia de entrega se realiza mediante el uso de las releases de github. O realizando un formulario donde se especifica dónde está el código del proyecto.

3.6.  **Estrategia de gestión:**

La gestión de equipos en nuestro proyecto ha sido un componente esencial para el éxito y la eficiencia del desarrollo. Nos hemos apoyado en diversas estrategias y herramientas que han facilitado la colaboración, la comunicación y la toma de decisiones democráticas. 

Hemos utilizado plataformas de mensajería instantánea como Discord y WhatsApp para facilitar la comunicación en tiempo real entre los miembros del equipo. Discord ha sido particularmente valioso, proporcionando canales temáticos para discutir aspectos específicos del proyecto, compartir enlaces relevantes y mantener conversaciones informales que fortalecen el sentido de comunidad dentro del equipo. WhatsApp, por otro lado, se ha utilizado para comunicaciones más urgentes o para situaciones donde la movilidad es un factor importante. 

La gestión del tiempo es crucial en cualquier proyecto, y para asegurarnos de que cada miembro del equipo pueda realizar un seguimiento eficiente de sus tareas, hemos implementado la herramienta Clockify. Esta aplicación nos permite registrar el tiempo dedicado a cada tarea, proporcionando una visión clara de la carga de trabajo y ayudando en la planificación de futuras actividades. Además, Clockify facilita la generación de informes detallados sobre el tiempo invertido en diferentes aspectos del proyecto, lo que contribuye a una mejor gestión de recursos y plazos. 

Reconociendo la importancia de la interacción human, hemos adoptado la práctica de realizar reuniones informales después de los laboratorios formales. Estas reuniones, no estructuradas y más relajadas, proporcionan un espacio para discusiones más personales, la resolución de dudas o problemas y la creación de un ambiente de trabajo más cohesionado 

Para asegurar una colaboración efectiva y proporcionar un espacio para abordar asuntos específicos de cada grupo, hemos implementado reuniones solicitadas por cada grupo. Estas reuniones permiten que cada equipo se reúna según sus necesidades, ya sea para discutir el progreso de sus tareas, abordar desafíos específicos o planificar estrategias para futuras etapas del proyecto. Al fomentar estas reuniones específicas por grupo, se promueve una comunicación más detallada y personalizada, asegurando que cada equipo tenga la oportunidad de expresar sus inquietudes y recibir orientación según sea necesario. 



 

 



