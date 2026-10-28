# Paso 1: Análisis de los inputs del sistema

Nos encontramos en un contexto greenfield de dominio maduro, en el que consideraremos que nuestros drivers serán los descriptos en la wiki, visitando:  
[[Atributos de Calidad]]  
[[Requerimientos Funcionales]]  
[[Restricciones]]

# Paso 2: Establecemos los objetivos de la iteración seleccionando los drivers
En esta iteración vamos a definir la arquitecura inicial del sistema, por esto atacaremos la mayoría de los drivers antes descriptos.
Para elegir la aquitectura de referencia o estructura general del sistema vamos a tener en cuenta principalmente los atributos de calidad con mayor prioridad:

<img width="1647" height="1429" alt="arbol-de-utilidad-trotamundos" src="https://github.com/user-attachments/assets/c83d9b69-3424-4140-b43c-47a38c0eb530" />


- 
-
-
-
-
-
-

# Paso 3: Elección de elemento/s a refinar

Dado que nos encontramos desarrollando un sistema greenfield, vamos a refinar el sistema completo
(https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/Imagenes/Diagrama_contexto.jpg)

# Paso 4: Elección de uno o mas conceptos de diseño para satisfacer los drivers seleccionados

### Alternativa 1: Arquitectura cliente-servidor monolítica

Los clientes web y móviles se comunicarían con un único backend, que concentraría la lógica de negocio, el procesamiento de correos y las integraciones con las APIs de terceros. Todos estos módulos formarían parte de una única unidad desplegable.  

### Alternativa 2: Arquitectura cliente-servidor con procesamiento asíncrono orientado a eventos

Los clientes (web/mobile) consumen servicios centralizados, pero los procesos internos (ingesta de Emails, notificaciones de vuelo, analitica) no se comunican de forma sincronica bloqueante, si no a traves de eventos asincronicos.  

Descartamos la alternativa 1 debido a que, a pesar de que es más sencilla de desarrollar y desplegar inicialmente, no cumple con los atributos de calidad mas cíticos para el sistema:  
Falla en la disponibilidad ya que tiene un unico punto de falla por lo tanto en caso de un error critico se puede congelar todo el servidor y se caeeria el servicio.  
Ineficiencia en la escalabilidad ante picos de trafico, un monolito solo se puede escalar de forma "todo o nada". Si se multiplica el volumen de correos de confirmación recibidos habría que replicar instancias completas del monolito, lo que es muy caro.  
Baja interoperabilidad, un monolito acopla fuertemente las dependencias internas, cada cambio en la API de un tercero obligaria a reedesplegar la aplicación completa.  

Tomamos la alternativa 2, ya que esta divide el problema en dos, cliente-servidor que permite aislar la lógica de interfaz de ususario y garantizar respuestas inmediatas para operaciones sincronas. Detras del servidor, se implementa una arquitectura de eventos, ya que de esta forma los componentes no se comunican de forma bloqueante, se comunican publicando y consumiendo eventos a travez de un bus de mensajes asincronos.  
Garantiza la latencia exigida: cuando un usuario abre la aplicación para ver su viaje, el cliente consulta directamente al servidor (Cliente-Servidor) y recibe los datos precomputados en milisegundos, Las tareas pesadas y lentas, como escanear la casilla de correo o consultar la disponibilidad en la API de una aerolínea, no bloquean al cliente, se procesan de forma asincrónica mediante eventos en segundo plano.  
Asegura la Disponibilidad,  si el servidor de una cadena hotelera o de una aerolínea externa cae o responde con demora, el evento queda retenido en el bus de mensajería para reintentarse automáticamente cuando el proveedor se recupere.  
Alta interoperabilidad y evolucionabilidad, sl sistema debe integrarse con emails, proveedores de viajes, redes sociales y permitir la incorporación futura de nuevos medios de transporte. Al usar eventos y contratos bien definidos, agregar una nueva integración no requiere modificar la aplicación cliente ni reiniciar el backend, simplemente se añade un nuevo servicio consumidor que escucha los eventos del sistema.  


<img width="99" height="152" alt="Diagrama_de_modulos_iteracion_1" src="https://github.com/user-attachments/assets/06e6493d-1eae-4426-8af8-1f6174211439" />

