# decide-part-lorca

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
* [GitHub Insights](https://github.com/EGC-23-24/decide-part-lorca/pulse)

## Indicadores del Proyecto

| Miembro del Equipo | Horas (HH) | Commits (XX) | Líneas de Código (YY) | Pruebas (ZZ) | Issues (II) | Incremento |
|--------------------|------------|--------------|------------------------|--------------|-------------|-------------|
| Benítez Ruis Díaz, Francisco Sebastián (https://github.com/sebasruii)|65|27|400|8|14|Implementación de multiple choice en Voting y Booth|
|Bernal Caunedo, Álvaro Jesús (https://github.com/alvarobernal2412)|70|90|650|14|2|Impementación del comment questions en el módulo voting|
|Campos Mejías, Gonzalo (https://github.com/goncammej)|70|31| |6|13|Interfaz de multiple questions módulo booth|
|Delgado Pallares, David (https://github.com/davdelpal1)|50|26|1940|23|0|Gestión de la interfaz del censo|
|Gallardo Pelayo, Alejandro (https://github.com/Thealean28)|60|45|700|21|11|Autenticación con redes sociales|
|García Berdejo, José María (https://github.com/josgarber6)|60|33|1000|16|12|Implementación del voto por preferencia en el módulo Voting|
|García Ruíz, Manuel (https://github.com/mangarrui)|60|22|600|9|11|Interfaz de listado de votaciones de cada usuario|
|Gónzalez Frías, Álvaro (https://github.com/alvgonfri)|65|72|1200|52|11|configurador para el administrador|
|Jímenez del Villar, Juan Antonio (https://github.com/JuanAntonioJimenezdelVillar)|60|24|350|5|13|Soportar todos los tipos de votaciones en el postprocesado|
|López-Benjumea Novella, Alberto Miguel (https://github.com/alblopnov)|55|23|270|11|8|Implementación del voto si/no|
|Martín Acuña, Joaquín (https://github.com/jmartinacu)|70|67|700|11|17|Implementación de todos los tipos de votación en el módulo store|
|Medina Durán, Alejandro (https://github.com/alejandromd)|60|53|725|13|16|Mostrar datos en tiempo real en visualizer|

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

-	Módulo Booth: se encarga de gestionar las estaciones de votación y facilitar la emisión de votos. Implementa protocolos de seguridad para garantizar la autenticidad del votante y la integridad del voto, además de asignar recursos de manera eficiente para minimizar el tiempo de espera.
-	
-	Módulo Census: administra el registro de votantes, verificando la elegibilidad y garantizando que cada votante tenga derecho a participar en el proceso electoral.
-	Módulo MixNet: facilita la transmisión segura de votos entre las estaciones de votación y el sistema central. Implementa técnicas de mezcla de votos para preservar el anonimato del votante y asegurar la confidencialidad de la elección.
-	Módulo Postproc: se encarga de realizar el recuento y verificación de votos de manera automatizada. Aplica algoritmos avanzados para garantizar la precisión y la integridad del resultado electoral, proporcionando información confiable en tiempo real.
-	Módulo Store: gestiona el almacenamiento seguro de datos electorales, incluyendo la información del censo, los votos emitidos y los resultados finales. Utiliza tecnologías de almacenamiento distribuido para garantizar la resistencia a fallos y la disponibilidad continua de la información.
-	Módulo Visualizer: ofrece herramientas de visualización interactivas para representar gráficamente los resultados electorales. Permite a los administradores y votantes explorar y comprender fácilmente los datos generados durante el proceso de votación.
-	Módulo Voting: implementa un sistema de votación. Utiliza algoritmos de consenso para registrar de manera inmutable cada voto, garantizando la transparencia y la resistencia a manipulaciones. También es donde se realiza el desencriptado de los votos y su recuento una vez la votación ha terminado.
- Módulo Authentication: Encargado de garantizar la autenticidad y seguridad en el acceso a las funcionalidades críticas del sistema. Este módulo juega un papel fundamental en la protección de la integridad del proceso electoral y la validación de la identidad de los usuarios.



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


## Entorno de desarrollo

En el marco de nuestro proyecto, conformado por un equipo de doce personas, se ha adoptado una diversidad de enfoques en cuanto a la configuración de los entornos de desarrollo y las herramientas utilizadas. Este panorama heterogéneo refleja la flexibilidad y adaptabilidad de nuestro equipo para satisfacer las necesidades individuales de cada miembro. En este sentido, se han identificado tres enfoques principales en la elección de sistemas operativos y entornos de desarrollo, cada uno con sus propias ventajas y consideraciones. 

Algunos de nuestros compañeros han optado por implementar máquinas virtuales que ejecutan la última versión de Ubuntu, la 22.04.3 LTS. Esta elección proporciona un ambiente aislado y replicable, lo que facilita la consistencia en el desarrollo y la eliminación de posibles conflictos entre dependencias. Las máquinas virtuales ofrecen una solución robusta para garantizar que todos los miembros del equipo trabajen en un entorno homogéneo. 

Por otro lado, algunos integrantes han decidido utilizar una partición en su disco duro para alojar el sistema operativo Ubuntu 22.04.3 LTS. Este enfoque puede ser más eficiente en términos de recursos y proporciona un acceso más directo al sistema operativo subyacente. Sin embargo, la gestión de dependencias y la consistencia del entorno pueden requerir una atención adicional para evitar posibles conflictos. 

Una tercera opción adoptada por algunos miembros del equipo es la utilización de Codespaces o Windows Subsystem for Linux 2 (WSL2). Estas tecnologías permiten ejecutar un entorno de desarrollo de Linux directamente en el sistema operativo principal, ya sea en un entorno basado en la nube o en una máquina local. Esta opción ofrece una integración más estrecha con el sistema operativo principal y puede simplificar la gestión de recursos, aunque puede requerir configuraciones adicionales para asegurar la coherencia en todo el equipo. 

Independientemente del enfoque elegido, todos los miembros del equipo han acordado el uso de Visual Studio Code en su versión 1.83.1 como entorno de desarrollo integrado (IDE). Esta elección común proporciona una base sólida para la colaboración, ya que todos los desarrolladores pueden aprovechar las mismas herramientas y características. Además, la extensión de Python v2023.22.1 y Pylance v2023.12.1 se ha convertido en un estándar para garantizar la compatibilidad y la eficiencia en el desarrollo de aplicaciones Python. 

En cuanto a las tecnologías y bibliotecas utilizadas en el desarrollo, se ha establecido un conjunto de dependencias esenciales para arrancar el sistema y sus subsistemas relacionados. La elección de Django 4.1 como marco de desarrollo web refleja la preferencia por un marco robusto y versátil para la construcción de aplicaciones web. Entre las dependencias clave se incluyen pycryptodome 3.15.0, djangorestframework 3.14.0, django-cors-headers 3.13.0, requests 2.28.1, django-filter 22.1, psycopg2 2.9.4, pynose 1.4.8, coverage 6.5.0, jsonnet 0.18.0, django-nose 1.4.6, django-rest-swagger 2.2.0, selenium 4.7.2, dj-database-url 2.1.0, whitenoise 6.5.0, gunicorn 21.2.0, social-auth-app-django 5.4.0, social-auth-core 4.5.0 y openpyxl 3.1.2. 

La elección de PostgreSQL 14.9 como sistema de gestión de bases de datos subraya la preferencia por una solución robusta y de código abierto. La inclusión de estas dependencias es crucial para garantizar la coherencia en el desarrollo y facilitar la colaboración entre los miembros del equipo. La versión específica de cada dependencia se ha estandarizado para evitar posibles discrepancias que podrían surgir al trabajar con diferentes versiones de las bibliotecas. 

En conclusión, la diversidad en las elecciones de entornos de desarrollo y tecnologías dentro de nuestro equipo refleja la flexibilidad y la adaptabilidad de cada miembro. La adopción de máquinas virtuales, particiones en el disco duro, Codespaces o WSL2 demuestra la capacidad del equipo para adaptarse a las preferencias individuales y a los requisitos específicos de cada proyecto. La estandarización en el uso de Visual Studio Code y las versiones específicas de las dependencias aseguran una base común para la colaboración efectiva en el desarrollo de nuestro proyecto. 

## Ejercicio propuesta de cambio

En nuestro proyecto tuvimos la idea de desarrollar una funcionalidad que permitiera crear una votación con diversos tipos de preguntas. Desgraciadamente, no pudimos completar su desarrollo, pero si tuviéramos que implementarlo al completo, estos habrían sido los pasos: 

    Dado que el cambio implicaría la modificación de varios módulos del proyecto django, procederíamos a la creación de una Issue con la etiqueta de “epic” en GitHub y asignándosela a la persona que tenga que desarrollarla junto con la etiqueta del grupo al que pertenece, además de “new feature”. 

    Creación de una rama épica desde develop con la siguiente estructura: epic/funcionalidad-modulo, donde funcionalidad es lo que tiene que implementar el compañero y módulo, la aplicación del proyecto Django al que pertenece el cambio. 

    Creación de una rama de tipo feature desde la épica creada anteriormente, siguiendo el mismo patrón que con la rama épica. 

    En el entorno de desarrollo que esté usando el compañero, se abre una consola y ejecuta los siguientes comandos: 

    git branch –a 

    git switch develop 

    git fetch origin develop 

    git pull 

    git switch feature/funcionalidad-modulo 


    A partir de la rama feature empezaría a picar código hasta que terminara su tarea. Una tarea se considera terminada cuando a nivel funcional responde como se espera (ejecutando ./manage.py runserver y poniendo http://localhost:8000/ en el navegador para comprobar lo que sea necesario) y además el compañero ha creado las pruebas correspondientes (en este caso podrían ser de vista dinámicas, es decir, usando selenium) y al ejecutarlas, la funcionalidad pasa las pruebas (ejecutando ./manage.py test –v 2). 


    Si todo lo anterior ha funcionado correctamente primero se debería hacer un commit con los cambios en la funcionalidad (git add . ; git commit –m “feat: Multiple questions voting #ID” donde ID denota el número de Issue asociada al commit; git push origin feature/funcionalidad-modulo) y luego otro con los tests (git add . ; git commit –m “feat: Multiple questions voting tests #ID”; git push origin feature/funcionalidad-modulo) 


    Hecho esto, es hora de crear una pull request hacia la rama épica en GitHub con estos cambios, poniendo como título “Feature/Multiple questions voting” y si es necesario agregando una descripción que contenga un paso a paso de cómo funcionan los nuevos cambios en la aplicación decide incluyendo imágenes que faciliten la tarea de la comprobación. Además, el compañero debe etiquetar la pull request con la etiqueta “ready” para que se ejecute la integración continua que tenemos configurada en el proyecto. Si la build es exitosa y no hay fallos, otros compañeros deben revisar esos cambios y aceptar la pull request. Habría que seguir el mismo procedimiento, pero haciendo una pull request hacia develop. Una vez aprobado el cambio por dos compañeros, se fusiona el código con develop resolviendo si es necesario los conflictos.

## Conclusiones y trabajo futuro

A modo de conclusión, comentar de forma sincera y honesta la disconformidad completa del grupo con la forma de evaluación práctica actualmente. Consideramos que decide necesita ser modificado o sustituido por un software más manipulable/extensible. Haciendo retrospectiva, algunos del grupo han tenido más problemas que otros para seguir la metodología definida, pero finalmente se ha conseguido entregar un producto coherente y homogéneo. Además, al ser dos grupos, la gestión de dichos grupos y conseguir avanzar de forma continuada en el tiempo es una tarea considerablemente complicada. Por último, mencionar que este proyecto ha sido motivo de conflicto a lo largo del avance del proyecto pero consideramos que se ha alcanzado la entrega final habiendo transformado los conflictos en experiencias y en anécdotas (Incluidas en el Github Pages). 
 

 



