# Paso 1: Análisis de los inputs del sistema

Nos encontramos en un contexto greenfield de dominio maduro, en el que consideraremos que nuestros drivers serán los descriptos en la wiki, visitando:  
[[Atributos de Calidad]]  
[[Requerimientos Funcionales]]  
[[Restricciones]]  
[[ArbolDeUtilidad]]  
[diagrama-de-modulos](https://github.com/martinjueguen/Ingenieria-Software/wiki/ADD-%E2%80%90-Iteraci%C3%B3n-1-%E2%80%90-Digramas#diagrama-de-modulos)
# Paso 2: Establecemos los objetivos de la iteración seleccionando los drivers
En esta iteración vamos a definir la arquitecura inicial del sistema, por esto atacaremos la mayoría de los drivers antes descriptos.
Para elegir la aquitectura de referencia o estructura general del sistema vamos a tener en cuenta principalmente los atributos de calidad con mayor prioridad:

- QA-R1: Frescura de datos (H,H)
- QA-D1: Falla de infraestructura (H,H)
- QA-E1: Carga pico (H,H)
- QA-S2: Acceso al correo (H,H)
- QA-R2: Tiempo de respuestas web (H,M)
- QA-D2: Falla de proveedor externo (H,M)
- QA-I1: Proveedores de viajes (H,M)
- QA-S1: Autorizacion de itinerariós (H,M)
- QA-M1: Nuevos medios de transporte (H,M)

*(Importancia para el negocio, Dificultad de implementacion)  
*H=High (alta)  
*M=Medium (media)  
*L=low (baja)  

# Paso 3: Elección de elemento/s a refinar

Dado que nos encontramos desarrollando un sistema greenfield, vamos a refinar el sistema completo
(https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/Imagenes/Diagrama_contexto.jpg)

# Paso 4: Elección de uno o mas conceptos de diseño para satisfacer los drivers seleccionados

## Alternativa 1: Arquitectura cliente-servidor monolítica

Los clientes web y móviles se comunicarían con un único backend que concentraría la lógica de negocio, el procesamiento de correos electrónicos y las integraciones con las APIs de terceros. Todos estos módulos formarían parte de una única unidad desplegable.

### Pros

- **Simplicidad:** es una arquitectura más sencilla de desarrollar, probar y desplegar, ya que los componentes forman parte de una misma aplicación.
- **Facilidad de comunicación:** los módulos pueden comunicarse directamente dentro del backend, sin necesidad de implementar un sistema de mensajería.
- **Consistencia de los datos:** es más sencillo coordinar las operaciones que modifican las reservas y los itinerarios dentro de una misma aplicación.

### Contras

- **Escalabilidad:** si aumenta el procesamiento de correos o las consultas a proveedores externos, puede ser necesario replicar la aplicación completa, aunque solo una parte necesite más recursos.
- **Disponibilidad:** al concentrar las funcionalidades en una misma unidad, un error puede afectar a gran parte del sistema. Aunque es posible utilizar varias instancias para reducir este riesgo, existe un mayor acoplamiento entre las funcionalidades.
- **Rendimiento:** las tareas pesadas, como el análisis de correos y las consultas analíticas, pueden competir por los mismos recursos que las operaciones que necesitan respuestas rápidas para los usuarios.
- **Mantenibilidad y evolucionabilidad:** las modificaciones en una integración externa pueden causar que haya que reconstruir y desplegar la aplicación completa, aunque el cambio afecte a una funcionalidad específica.
- **Interoperabilidad:** la incorporación de nuevos proveedores o medios de transporte puede aumentar el acoplamiento entre los módulos.

## Alternativa 2: Arquitectura cliente-servidor con procesamiento asíncrono orientado a eventos

Los clientes web y móviles se comunicarían con un backend mediante un modelo cliente-servidor. Sin embargo, los procesos internos que no necesitan completarse durante la solicitud del usuario, como los correos electrónicos, el procesamiento de actualizaciones de vuelos y la generación de datos analíticos, se ejecutarían de forma asíncrona mediante eventos.

Los componentes publicarían y consumirían eventos a través de un sistema de mensajería, evitando que los procesos internos dependan de una comunicación síncrona bloqueante entre sí.

### Pros

- **Rendimiento y latencia:** las consultas de los usuarios se atenderían directamente desde el servidor, mientras que las tareas más lentas, como el análisis de correos y la consulta de proveedores externos, se procesarían en segundo plano. Esto ayuda a cumplir los tiempos de respuesta exigidos para la web y los dispositivos móviles.
- **Escalabilidad:** sería posible aumentar los recursos de los consumidores que procesan grandes volúmenes de correos, actualizaciones o datos analíticos sin tener que escalar todos los componentes del sistema.
- **Disponibilidad y tolerancia a fallos:** si un proveedor externo deja de responder, los procesos dependientes de él pueden reintentarse posteriormente. Para ello, el sistema de mensajería debe contar con almacenamiento persistente de eventos y mecanismos de reintento.
- **Interoperabilidad:** las integraciones con proveedores de viajes, servicios de correo y redes sociales pueden implementarse mediante componentes específicos que intercambien eventos con el resto del sistema.
- **Evolucionabilidad y mantenibilidad:** la incorporación de nuevos medios de transporte o proveedores puede realizarse agregando nuevos componentes consumidores o adaptadores, siempre que respeten los contratos de comunicación establecidos.
- **Aislamiento de responsabilidades:** el procesamiento de correos, la actualización de reservas y la analítica pueden ejecutarse de forma independiente, reduciendo la interferencia entre las operaciones principales y las tareas pesadas.

### Contras

- **Mayor complejidad inicial:** es necesario diseñar los eventos, definir sus contratos y configurar la infraestructura de mensajería, además de implementar los mecanismos de reintento y monitoreo.
- **Consistencia eventual:** las actualizaciones recibidas desde un proveedor no siempre estarán disponibles inmediatamente, ya que deben pasar por el procesamiento asíncrono. Es necesario controlar que se cumpla el límite de actualización de 5 minutos.
- **Dependencia de la infraestructura de mensajería:** si el sistema de mensajería falla o se satura, el procesamiento puede retrasarse.
- **Mayor esfuerzo de monitoreo:** es necesario supervisar las colas, los retrasos, los errores de procesamiento y los reintentos para detectar problemas y asegurar que los eventos se procesen dentro de los plazos establecidos.

## Elección: Alternativa 2

Elegimos la **arquitectura cliente-servidor con procesamiento asíncrono orientado a eventos**, ya que se adapta mejor a los atributos de calidad más prioritarios del sistema Trotamundos.

La arquitectura se divide en dos partes principales. Por un lado, el modelo cliente-servidor permite separar la interfaz de usuario de la lógica del backend y atender rápidamente las consultas y operaciones que necesitan una respuesta inmediata. Por otro lado, la arquitectura orientada a eventos permite ejecutar en segundo plano los procesos que pueden resultar lentos o consumir muchos recursos, sin bloquear las solicitudes de los usuarios.

Esta elección favorece el cumplimiento de los principales atributos de calidad:

- **Rendimiento:** las consultas se atienden directamente desde el servidor, mientras que el procesamiento de correos, las actualizaciones externas y las tareas analíticas se realizan de forma asíncrona.
- **Disponibilidad:** los mecanismos de mensajería persistente y reintento permiten recuperarse de fallos temporales de los proveedores externos sin perder los eventos pendientes de procesamiento.
- **Escalabilidad:** los componentes que reciben más carga pueden escalarse de manera independiente para responder a los picos de actividad, como los que se producen ante interrupciones importantes de viajes.
- **Interoperabilidad:** las integraciones con correos electrónicos, aerolíneas, hoteles y redes sociales pueden organizarse en componentes específicos que se comuniquen mediante contratos definidos.
- **Evolucionabilidad y mantenibilidad:** los contratos de los eventos permiten incorporar nuevos proveedores y medios de transporte reduciendo el impacto sobre los componentes existentes.


<img width="99" height="152" alt="Diagrama_de_modulos_iteracion_1" src="https://github.com/user-attachments/assets/06e6493d-1eae-4426-8af8-1f6174211439" />


# Paso 5: Instanciar elementos arquitectónicos, asignar responsabilidades y definir interfaces
Las decisiones de diseño consideradas y adoptadas durante esta iteración se resumen en la siguiente tabla:  
| Decisión de diseño y ubicación | Justificación |
|---|---|
| **Separar los clientes web y móvil del backend.** | Permite separar las interfaces de usuario de la lógica de negocio y evolucionar cada cliente de manera independiente. Además, facilita optimizar los tiempos de respuesta requeridos para las plataformas web y móvil. |
| **Crear un módulo de gestión de viajes y reservas.**| Centraliza las operaciones de creación, modificación, eliminación y consulta de viajes y reservas, evitando duplicar lógica. También facilita incorporar nuevos medios de transporte, favoreciendo la mantenibilidad y la evolucionabilidad. |
| **Incorporar un sistema de mensajería con procesamiento asíncrono.**| Permite ejecutar en segundo plano tareas como el procesamiento de correos y las actualizaciones de reservas, evitando que bloqueen las solicitudes de los usuarios. La persistencia de eventos y los mecanismos de reintento contribuyen a la disponibilidad y al cumplimiento del límite de actualización. |
| **Crear un módulo de integración con proveedores externos.**| Encapsula la comunicación con proveedores de correo, aerolíneas, hoteles y otros servicios mediante adaptadores específicos. Esto reduce el acoplamiento con las APIs externas y facilita incorporar nuevos proveedores, favoreciendo la interoperabilidad y la evolucionabilidad. |
| **Separar el procesamiento analítico de la persistencia operativa.**| Las consultas analíticas pueden consumir muchos recursos y perjudicar las operaciones habituales. Separar ambos tipos de procesamiento permite ejecutar análisis de tendencias, destinos y cancelaciones sin interferir directamente con la gestión de los viajes, favoreciendo el rendimiento y la escalabilidad. |
| **Incorporar mecanismos de autenticación y autorización.**| Permite controlar el acceso a la información personal, proteger las cuentas de correo conectadas y garantizar que únicamente las personas autorizadas puedan consultar itinerarios compartidos. Esta decisión responde a los requerimientos de seguridad y privacidad. |


