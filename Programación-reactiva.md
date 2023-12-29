1. Realice una consulta sobre la programación reactiva

La programación reactiva es un paradigma enfocado en el trabajo con flujos de datos finitos o infinitos de manera asincronica y permite que estos datos se propaguen generando cambios en la aplicación, la programación reactiva esta relacionada con el _patrón de diseño Observer_.

Al utilizar la _programación asíncrona_ su idea es disminuir el uso ineficiente de recursos usando unos que de lo contrario estarían inactivos ya que permanecen a la espera de actividad de algún componente.

 **Manifiesto Reactivo**

Es un conjunto de directrices y principios, su objetivo principal es guiar el diseño y desarrollo de sistemas y así estas directrices tienen como objetivo garantizar que los sistemas sean capaces de adaptarse adecuadamente a los desafíos y variaciones que presentan las situaciones cambiantes.

Entre los manifiestos reactivos tenemos:
 
* _Los responsivos_ que responden de manera oportuna y la capacidad de respuesta es la piedra angular de la usabilidad y la utilidad, lo que significa que los problemas se pueden detectar rapidamente y resolver de manera efectiva.

* _Los resilientes_ se diseñan para manejar fallos sin afectar su operación general. Esta capacidad no solo es vital para sistemas de alta disponibilidad, sino para cualquier sistema que pueda experimentar fallos. La resiliencia se logra mediante técnicas como replicación, delegación y permite que partes individuales fallen y se recuperen sin dañar el sistema completo.

* _Los elásticos_ siguen respondiendo a las variaciones de la carga de trabajo y pueden reaccionar a los cambios en la frecuencia de las solicitudes y, por lo tanto, pueden aumentar o disminuir los recursos para  esas solicitudes. También admiten algoritmos de escalamiento predictivos y reactivos que brindan relevancia en tiempo real y medidas de desempeño.

* _Los orientados a mensajes_ se basan en el intercambio de mensajes asincrónicos para establecer límites entre componentes, lo que garantiza un bajo acoplamiento y aislamiento de ubicación. El uso del intercambio explícito de mensajes permite la gestión de carga, la elasticidad y el control de flujo gracias al modelado y seguimiento de las colas de mensajes en el sistema

**Patrón Observer**

Nos permite observar los cambios que ocurren en un objeto y asi  cualquier modificación que afecte su estado activa una notificación a los observadores. Esto se conoce como publicador-suscriptor. El patrón Observer es utilizado en interfaces gráficas de usuario ya que permite desacoplar el componente gráfico de la acción a realizar.
 
Tenemos: 

* _IObservable_ en donde el interface que se deben de implementar todos los objetos que quieren ser observados, en ella se definen los métodos mínimos que se deben implementar.

* _ConcreteObservable_ es la clase que desea ser observada, esta implementa IObservable y debe implementar sus métodos.

* _IObserver_ son los interfaces que deben implementar todos los objetos que desean observar los cambios de IObservable.

* _ConcreteObserver_ es la clase concreta que está atenta de los cambios de IObserver, esta clase hereda de IObserver y debe de implementar sus métodos.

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
