1. Realice una consulta sobre la programación reactiva

 **Manifiesto Reactivo**

Los sistemas construidos como sistemas reactivos son más flexibles, débilmente acoplados y escalables.Esto los hace más fáciles de desarrollar y susceptibles de cambio.Son mucho más tolerantes con el fracaso y, cuando éste ocurre, lo afrontan con elegancia en lugar de desastre. Los sistemas reactivos son altamente receptivos y brindan a los usuarios comentarios interactivos efectivos.

Entre los manifiestos reactivos tenemos:
 
Los _responsivos_ el cual responde a tiempo en la medida, tambien la capacidad de respuesta es la piedra angular de la usabilidad y la utilidad, esto significa que los problemas pueden detectarse rapidamente y abordarse de una manera efectiva. Estos manifiestos se centran en proporcionar tiempos de respuesta rapidos y estableciendo límites superiores confiables para que nos brinden una calidad de servicio constante.

Los _resilientes_ en donde este permanece responsivo frente a fallos, esto se aplica no solo a los sistemas de alta disponibilidad sino que a cualquier sistema que no sea resiliente que dejará de ser responsivo después de un fallo, esta  resiliencia se alcanza con replicación, contención, aislamiento y delegación y los fallos son manejados dentro de cada componente y aisla cada componente de los demás y asegura que cualquier parte del sistema pueda fallar y recuperarse sin comprometer el sistema como un todo.

Los _elásticos_ en este manifiesto se mantiene responsivo bajo variaciones en la carga de trabajo, estos pueden reaccionar a cambios en la frecuencia de peticiones y asi puede incrementar o reducir los recursos asignados para servir dichas peticiones.Estos tambien soportan algoritmos de escalado predictivos así como Reactivos que al proporcionar relevantes medidas de rendimiento en tiempo real.

Los _orientados a mensajes_ se confían en el intercambio de mensajes asíncrono para asi establecer las fronteras entre componentes, lo que asegura bajo acoplamiento, aislamiento y transparencia de ubicación. Estas fronteras también proporcionan los medios para delegar fallos como mensajes. El uso del intercambio de mensajes explícito posibilita la gestión de la carga, la elasticidad, y el control de flujo, gracias al modelado y monitorización de las colas de mensajes en el sistema. La comunicación No-bloqueante permite a los destinatarios consumir recursos sólo mientras estén activos, llevando a una menor sobrecarga del sistema.

**Patrón Observer**

Nos permite observar los cambios que se producen por un objeto y asi de esta forma cada cambio que afecte el estado del objecto va a lanzar una notificación a los observadores, a esto se le conoce como publicador-suscriptor, Observer es uno de los diseños mas utilizados en las interfaces gráficas de usuario ya que nos permite desacoplar al componente gráfico de la acción a realizar
 
Tenemos: 

_IObservable_ en donde el interface que se deben de implementar todos los objetos que quieren ser observados, en ella se definen los métodos mínimos que se deben implementar.

_ConcreteObservable_ es la clase que desea ser observada, esta implementa IObservable y debe implementar sus métodos.

_IObserver_ son los interfaces que deben implementar todos los objetos que desean observar los cambios de IObservable.

_ConcreteObserver_ es la clase concreta que está atenta de los cambios de IObserver, esta clase hereda de IObserver y debe de implementar sus métodos.









*  Patrón Observer.
*  Ventajas / Desventajas de la programación reactiva.
* Frameworks reactivos, averiguar cuales son los frameworks de la prog reactiva, tratar de buscar los
que sean mas utilizados, sin tomar en cuenta el lenguaje.
* Operadores, que nos permitan realizar la prog. reactiva.

*Adjuntar bibliografias y normas APA*
*Se puede agregar información que a nuestro parecer pueda ser de relevancia*


2. Elabore un ejemplo sencillo en donde de use programación Reactiva.

*El ejemplo debe contener varios operadores, debemos entenderlo, comprenderlo e implementarlo*
*Hacerlo en la wiki de gitHub, debemos acercarnos a la oficina para explicar nuestro trabajo, se debe interactuar en gitHub para que se tome como parte de la nota, entre más commits mejor*

*se presenta en la semana 10, desde hoy 18 - 12 - 23 en un mes*
*preferiblemente se lo puede hacer en un lenguaje conocido*
