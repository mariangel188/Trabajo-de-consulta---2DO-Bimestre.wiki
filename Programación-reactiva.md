`Consulta sobre la programación reactiva`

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

* _IObservable_ es la interfaz que se debe implementar para que todos los objetos sean observados y define los métodos mínimos que se deben implementar.

* _ConcreteObservable_ es la clase que quiere ser observada e implementa el IObservable y necesita implementar sus métodos.

* _IObserver_ son las interfaces que deben implementar todos los objetos que quieran observar los cambios de IObservable.

* _ConcreteObserver_ es la clase que actúa como un observador de un objeto en específico y al implementar la interfaz IObserver esta puede recibir y responder a notificaciones sobre cambios en ese objeto IObservable.

**Ventajas / Desventajas de la programación reactiva**

**_Ventajas de la programación reactiva_**

* _Mejora la escalabilidad_ al utilizar los recursos de una manera eficiente y permite un facil escalamiento para manejar una gran cantidad de solicitudes.
* _Tiene alta disponibilidad_, la programación tiene como objetivo garantizar que los sistemas esten disponibles durante momentos de alta demanda.
* _Mejora la eficiencia_, esta diseñado para no desperdiciar recursos, mejora la eficiencia y reduce los costos informáticos.
* _Mejora el rendimiento_, se utiliza para minimizar el tiempo de respuesta y mejorar el rendimiento de la aplicación. Esto permite que la aplicación responda rápidamente a las solicitudes del usuario.

**_Desventajas de la programación reactiva_**

* _Mayor complejidad_, los desarrolladores deben tener una compresión más profunda de la programación y por lo tanto utilizarla de manera efectiva por lo que los errores también pueden ser mas difíciles de diagnosticar y corregir.
* _Falta de soporte_, los desarrolladores pueden tener difilcultades para encontrar una amplia gama de documentación y recursos útiles si necesitan ayuda para crear aplicaciones.
* _Mayor curva de aprendizaje_,  es posible que los desarrolladores necesiten más tiempo para aprender y practicar los conceptos básicos antes de poder comenzar a escribir código.

**Frameworks reactivos**

Cada framework se llama de una forma distinta y son un conjunto de hilos donde se van a ejecutar las operaciones.

ReactiveX es un conjunto de herramientas que permiten que la programación imperativa opere en secuencia de que si los datos independientes son síncronos o asíncronos.

Algunos lenguajes que poseen una librerìa que se basa en reactiveX son:

* _RxJava_  para Java

* _RxJS_ para JavaScript

* _RxScala_ para Scala

* _RxPY_ para Python

**Operadores de la programación reactiva**

* Operador de creación - create(), of(), from()

* Operador de transformación - map()

* Operador de filtrado -  filter()

* Operador de combinación - merge()

* Operador de multidifusión - do(), multicast()

* Operador de manejo de errores - catch()

* Operador de utilidad - toPromise(), toArray()

* Operadores condicionales - find()

* Operadores  matemáticos - count() // revisar los operadores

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
