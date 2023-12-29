1. Realice una consulta sobre la programación reactiva

La programación reactiva es un paradigma enfocado en el trabajo con flujos de datos finitos o infinitos de manera asincronica y permite que estos datos se propaguen generando cambios en la aplicación, la programación reactiva esta relacionada con el _patrón de diseño Observer_.
Al utilizar la _programación asíncrona _su idea es disminuir el uso ineficiente de recursos usando unos que de lo contrario estarían inactivos ya que permanecen a la espera de actividad de algún componente.

 **Manifiesto Reactivo**

Los sistemas construidos como sistemas reactivos son más flexibles, débilmente acoplados y escalables.Esto los hace más fáciles de desarrollar y susceptibles de cambio.Son mucho más tolerantes con el fracaso y, cuando éste ocurre, lo afrontan con elegancia en lugar de desastre. Los sistemas reactivos son altamente receptivos y brindan a los usuarios comentarios interactivos efectivos.

Entre los manifiestos reactivos tenemos:
 
Los _responsivos_ el cual responde a tiempo en la medida, tambien la capacidad de respuesta es la piedra angular de la usabilidad y la utilidad, esto significa que los problemas pueden detectarse rapidamente y abordarse de una manera efectiva. Estos manifiestos se centran en proporcionar tiempos de respuesta rapidos y estableciendo límites superiores confiables para que nos brinden una calidad de servicio constante.
----------------------------------------------------------------------------------------
Los responsivos aseguran la calidad del servicio cumpliendo unos tiempos de respuesta establecidos.
----------------------------------------------------------------------------------------
Los _resilientes_ en donde este permanece responsivo frente a fallos, esto se aplica no solo a los sistemas de alta disponibilidad sino que a cualquier sistema que no sea resiliente que dejará de ser responsivo después de un fallo, esta  resiliencia se alcanza con replicación, contención, aislamiento y delegación y los fallos son manejados dentro de cada componente y aisla cada componente de los demás y asegura que cualquier parte del sistema pueda fallar y recuperarse sin comprometer el sistema como un todo.
----------------------------------------------------------------------------------------
Los resilientes se mantienen responsivos incluso cuando se enfrentan a situaciones de error.
----------------------------------------------------------------------------------------
Los _elásticos_ en este manifiesto se mantiene responsivo bajo variaciones en la carga de trabajo, estos pueden reaccionar a cambios en la frecuencia de peticiones y asi puede incrementar o reducir los recursos asignados para servir dichas peticiones.Estos tambien soportan algoritmos de escalado predictivos así como Reactivos que al proporcionar relevantes medidas de rendimiento en tiempo real.
----------------------------------------------------------------------------------------
Los elásticos se mantienen responsivos incluso ante aumentos en la carga de trabajo.
----------------------------------------------------------------------------------------
Los _orientados a mensajes_ se confían en el intercambio de mensajes asíncrono para asi establecer las fronteras entre componentes, lo que asegura bajo acoplamiento, aislamiento y transparencia de ubicación. Estas fronteras también proporcionan los medios para delegar fallos como mensajes. El uso del intercambio de mensajes explícito posibilita la gestión de la carga, la elasticidad, y el control de flujo, gracias al modelado y monitorización de las colas de mensajes en el sistema. La comunicación No-bloqueante permite a los destinatarios consumir recursos sólo mientras estén activos, llevando a una menor sobrecarga del sistema.
----------------------------------------------------------------------------------------
Los orientados a mensajes minimizan el acoplamiento entre componentes al establecer interacciones basadas en el intercambio de mensajes de menera asíncrona.
----------------------------------------------------------------------------------------
**Patrón Observer**

Nos permite observar los cambios que se producen por un objeto y asi de esta forma cada cambio que afecte el estado del objecto va a lanzar una notificación a los observadores, a esto se le conoce como publicador-suscriptor, Observer es uno de los diseños mas utilizados en las interfaces gráficas de usuario ya que nos permite desacoplar al componente gráfico de la acción a realizar
 
Tenemos: 

_IObservable_ en donde el interface que se deben de implementar todos los objetos que quieren ser observados, en ella se definen los métodos mínimos que se deben implementar.

_ConcreteObservable_ es la clase que desea ser observada, esta implementa IObservable y debe implementar sus métodos.

_IObserver_ son los interfaces que deben implementar todos los objetos que desean observar los cambios de IObservable.

_ConcreteObserver_ es la clase concreta que está atenta de los cambios de IObserver, esta clase hereda de IObserver y debe de implementar sus métodos.

**Ventajas / Desventajas de la programación reactiva**

_Ventajas de la programación reactiva_

* Mejora la escalabilidad,en donde aprovecha los recursos de una forma eficiente y puede escalar facilmente para manejar un gran numero de solicitudes.
* Tiene alta disponibilidad, la programación se diseña para asegurar que los sistemas esten disponibles durante los periodos de alta demanda
* Mejora la eficiencia, se diseña de tal manera que no se desperdicien recursos y mejora la eficiencia y reduce los costos de computación.
* Mejora el rendimiento, se utiliza para minimizar el tiempo de respuesta y mejorar el rendimiento de la aplicación y asi permite que la aplicación responda rapidamente a las solicitudes del usuario

_Desventajas de la programación reactiva_

* Mayor complejidad, los desarrolladores deben tener una compresión más profunda de la programación y asi utilizarla de una forma eficaz y asi tambien los errores pueden ser mas dificiles de diagnosticar y corregir.
* Falta de soporte, los desarrolladores pueden tener difilcultades para encontar una amplia gama de documentación y recursos útiles si necesitan ayuda para construir aplicaciones.
* Mayor curva de aprendizaje, los desarrolladores pueden necesitar más tiempo aprendiendo y practicando los conceptos básicos antes de poder comenzar a escribir código.

**Frameworks reactivos**
Cada framework se llama de una forma distinta y son un conjunto de hilos donde se van a ejecutar las operaciones.
_RxJava_ es una de las librerias con mas interes, ya que tiene sistemas que funcionan de forma asíncrona y necesitan poder gestionar flujos de información conplejos. 


_Para Java se utiliza el project reactor_ , su principal ventaja es que al ser parte de pivotal ha sido elegida como fundación del futuro Spring 5 WebFlux Framework.
_Para JavaScript se utiliza el_,
_Para Scala se utiliza Akka_, 


averiguar cuales son los frameworks de la prog reactiva, tratar de buscar los
que sean mas utilizados, sin tomar en cuenta el lenguaje.
Operadores, que nos permitan realizar la prog. reactiva.

*Adjuntar bibliografias y normas APA*
*Se puede agregar información que a nuestro parecer pueda ser de relevancia*

Algunas de las aplicaciones que utilizan la programación reactiva son: 
* Netflix
* Soundcloud
* Microsoft
* GitHub
* Trello

2. Elabore un ejemplo sencillo en donde de use programación Reactiva.

*El ejemplo debe contener varios operadores, debemos entenderlo, comprenderlo e implementarlo*
*Hacerlo en la wiki de gitHub, debemos acercarnos a la oficina para explicar nuestro trabajo, se debe interactuar en gitHub para que se tome como parte de la nota, entre más commits mejor*

*se presenta en la semana 10, desde hoy 18 - 12 - 23 en un mes*
*preferiblemente se lo puede hacer en un lenguaje conocido*

***
