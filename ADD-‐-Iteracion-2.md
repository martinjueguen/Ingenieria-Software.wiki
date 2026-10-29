# Paso 2: Establecemos los objetivos de la iteración seleccionando los drivers

En esta iteración vamos a atacar los requerimientos funcionales principales del sistema, que consiste en la gestión de reservas, la organización por viaje y las interfaces web y movil, teniendo en cuenta también atributos de calidad para que el sistema responda rápido, organize las reservas correctamente y soporte millones de usuarios, por lo tanto, los drivers seleccionados son:

- US-04: Gestión manual de reservas  
- US-05: Ciclo de vida del viaje (agrupación y archivado)  
- QA-R2: Latencia Web (H,M)  
- QA-R3: Primer despliegue móvil (M,M)  
- QA-D1: Caída de una región (H,H)  
- QA-E1: Pico por disrupción masiva (H,H)  
- QA-U1: Interfaz móvil con GPS (H,L)  
- QA-U2: Nueva región o idioma (M,M)  

# Paso 3: Elección de elemento/s a refinar

En esta segunda iteración vamos a refinar los elementos de la estructura generada en la iteración 1 que participan directamente en la gestión de reservas, la organización de viajes y los atributos de calidad seleccionados en el paso 2.
Estos elementos son:
- Cliente web y aplicación móvil  
- API / Acceso al sistema y Gestión de viajes y reservas  
- Integración con servicios externos  
- Procesamiento asíncrono y bus de eventos  
- Comunicación con almacenamiento y base de datos  
- Estructura de despliegue del sistema  

# Paso 4: Elección de uno o más conceptos de diseño para satisfacer los drivers seleccionados

## Concepto 1: Arquitectura en capas y separación de responsabilidades

Se mantendrá la separación entre clientes, lógica de negocio y acceso a datos. El módulo de gestión de viajes y reservas será responsable de las operaciones de creación, consulta, modificación y eliminación de reservas, y también de la agrupación y el archivado de viajes.
Se aplicarán las tácticas de **aumentar la cohesión** y **reducir el acoplamiento**, así cada módulo tiene responsabilidades bien definidas y las modificaciones en uno afectan lo menos posible a los demás.

### Pros

- Facilita el mantenimiento y la evolución del sistema, ya que las responsabilidades están separadas.
- Permite reutilizar la lógica de gestión de reservas desde las interfaces web y móvil.
- Facilita las pruebas de cada módulo.

### Contras

- Introduce sobrecarga de comunicación entre capas.
- La separación puede complicar operaciones que necesitan interactuar con varios módulos.

**Drivers relacionados:** US-04, US-05, QA-R2, QA-U2.

## Concepto 2: Arquitectura orientada a eventos para soportar picos de demanda

Se mantendrá el bus de eventos definido en la iteración anterior, utilizando el procesamiento asíncrono para desacoplar las solicitudes de los usuarios de las tareas que requieren procesamiento en segundo plano.
Para soportar picos de demanda se aplicarán las tácticas de **introducir concurrencia (Introduce Concurrency)** y **aumentar los recursos (Increase Resources)**, permitiendo incrementar la cantidad de consumidores que procesan los mensajes en paralelo cuando aumenta la carga. Además, se monitorizará la cantidad de mensajes pendientes para detectar acumulaciones y evaluar la necesidad de ampliar la capacidad de procesamiento.

### Pros
- Evita que las tareas en segundo plano bloqueen las solicitudes interactivas de los usuarios.
- Permite procesar múltiples mensajes en paralelo.
- Facilita aumentar la capacidad de procesamiento durante las disrupciones masivas sin tener que escalar todos los componentes del sistema.

### Contras
- El bus de eventos agrega infraestructura y complejidad de configuración y monitoreo.
- Si la cantidad de mensajes recibidos supera la capacidad de procesamiento, pueden acumularse mensajes pendientes.
- El procesamiento concurrente requiere controlar las operaciones que modifican los mismos datos para evitar inconsistencias.

**Driver relacionado:** QA-E1

## Concepto 3: Redundancia y recuperación ante fallos

Para mejorar la disponibilidad, se propone utilizar **redundancia activa**, manteniendo varias instancias del sistema en funcionamiento. Además, se distribuirán las solicitudes entre las instancias disponibles.
Se aplicarán las tácticas de **detección de fallos** mediante monitorización y **reconfiguración** para dirigir las solicitudes hacia las instancias que continúen funcionando. 

### Pros
- Reduce el riesgo de que la falla de una instancia interrumpa todo el servicio.
- Permite distribuir las solicitudes entre varias instancias.

### Contras
- Aumenta los costos de infraestructura al mantener varias instancias y regiones.
- La replicación de datos y la recuperación ante fallos agregan complejidad.
- Si la detección o la reconfiguración tardan demasiado, puede existir una interrupción temporal del servicio.

**Drivers relacionados:** QA-D1, QA-E1.

## Concepto 4: Gestión de recursos para mejorar el rendimiento y la escalabilidad

Para soportar los picos de demanda se aplicarán las tácticas de **aumentar los recursos (Increase Resources)** e **introducir concurrencia (Introduce Concurrency)**, permitiendo atender más solicitudes y procesar distintas tareas en paralelo.
También se podrán mantener copias de datos de consulta frecuente mediante **caché**, reduciendo accesos repetidos a la base de datos. El procesamiento asíncrono permitirá aumentar los recursos destinados a los consumidores de eventos cuando crezca la cantidad de actualizaciones pendientes.

### Pros
- Permite atender una mayor cantidad de solicitudes y procesar tareas en paralelo.
- Reduce la carga sobre la base de datos mediante el uso de caché.
- Facilita responder a los picos de demanda sin aumentar necesariamente los recursos de todos los componentes.

### Contras
- Aumentar los recursos puede incrementar los costos de infraestructura.
- La concurrencia puede introducir problemas de sincronización al modificar reservas simultáneamente.
- La caché puede mostrar información desactualizada si no se implementan mecanismos adecuados de actualización o invalidación.

**Drivers relacionados:** QA-R2, QA-R3, QA-E1.

## Concepto 5: Optimización de la interfaz móvil e internacionalización

Para mejorar el tiempo de despliegue inicial, la aplicación móvil cargará primero el contenido necesario para mostrar los viajes y las reservas, evitando solicitar información que no sea necesaria en ese momento.
Se podrán almacenar localmente recursos estáticos para reducir tiempos de carga. Para facilitar la incorporación de nuevos idiomas y regiones, los textos y las configuraciones regionales se mantendrán separados de la lógica de negocio mediante archivos de recursos.
La aplicación podrá utilizar el GPS del dispositivo cuando sea necesario y el usuario haya otorgado los permisos correspondientes.

### Pros
- Reduce la cantidad de información que debe cargarse inicialmente y favorece una respuesta rápida de la aplicación.
- Facilita la incorporación de nuevos idiomas y regiones.
- El uso del GPS permite ofrecer funcionalidades contextuales según la ubicación del usuario.

### Contras
- La optimización requiere decidir qué información se carga inicialmente y cuál se solicita después.
- Mantener recursos para varios idiomas y regiones agrega trabajo de traducción y pruebas.
- El GPS depende de los permisos del usuario y de la disponibilidad de ubicación del dispositivo.

**Drivers relacionados:** QA-R3, QA-U1, QA-U2.

# Paso 5: Registrar decisiones de diseño

Las decisiones de diseño consideradas y adoptadas durante esta iteración se resumen en la siguiente tabla:

| Decisión de diseño y ubicación | Justificación |
|---|---|
| **Centralizar la gestión de viajes y reservas en el backend.** | Permite reutilizar la misma lógica desde las interfaces web y móvil, evitando duplicaciones y facilitando las operaciones de creación, consulta, modificación y eliminación de reservas. También permite centralizar la agrupación y el archivado de viajes completados. |
| **Mantener la arquitectura orientada a eventos para el procesamiento en segundo plano.** | Permite desacoplar las solicitudes interactivas del procesamiento de tareas en segundo plano. Facilita procesar mensajes en paralelo y aumentar la capacidad de los consumidores ante picos de demanda, favoreciendo la escalabilidad. |
| **Incorporar redundancia y despliegue en múltiples regiones.** | Permite reducir el impacto de la caída de una instancia o región mediante instancias alternativas y mecanismos de recuperación. La replicación de datos y la reconfiguración deberán definirse para mantener la disponibilidad del servicio ante fallos regionales. |
| **Aplicar tácticas de rendimiento y gestión de recursos.** | El aumento de recursos y la concurrencia permiten atender más solicitudes y procesar varias tareas en paralelo. Además, se optimizarán las consultas y se evaluará el uso de caché para información de consulta frecuente, procurando cumplir los tiempos de respuesta requeridos sin comprometer la actualización de las reservas. |
| **Optimizar la carga inicial de las interfaces web y móvil.** | Permite priorizar la información necesaria para que los usuarios puedan comenzar a utilizar la aplicación rápidamente. En particular, cargar primero el contenido esencial contribuye a cumplir los objetivos de latencia web y primer despliegue móvil. |
| **Separar los textos y las configuraciones regionales de la lógica de la aplicación.** | Facilita incorporar nuevos idiomas y adaptar la aplicación a diferentes regiones sin modificar de manera general la lógica de negocio. |
| **Permitir el acceso al GPS desde la aplicación móvil.** | Habilita funcionalidades basadas en la ubicación del usuario, respetando los permisos otorgados y las capacidades del dispositivo. |

# Paso 6: Vistas e instanciación de elementos y responsabilidades

En esta iteración refinaremos las vistas de la iteración 1, manteniendo la arquitectura cliente-servidor con procesamiento asíncrono orientado a eventos.

## 6.1. Vista de módulos

**Capa 1: Cliente**
- **Interfaz web:** consultar y administrar viajes y reservas, optimizando la carga inicial y adaptando los formatos a cada región.
- **Aplicación móvil:** ofrecer las mismas funcionalidades, optimizar la carga inicial y permitir el acceso al GPS con autorización del usuario.

**Capa 2: Servidor de aplicaciones**
- **API / Acceso al sistema:** recibir solicitudes, validarlas y derivarlas a los módulos correspondientes.
- **Gestión de viajes y reservas:** crear, consultar, modificar y eliminar reservas; agruparlas por viaje y archivar los viajes completados.
- **Bus de eventos:** distribuir mensajes para su procesamiento asíncrono.
- **Procesamiento asíncrono:** ejecutar tareas en segundo plano y permitir aumentar la cantidad de consumidores ante picos de demanda.
- **Integración con servicios externos:** comunicarse con proveedores turísticos y servicios de correo mediante sus APIs.

**Capa 3: Datos**
- **Comunicación con almacenamiento:** centralizar las operaciones de lectura y escritura.
- **Base de datos:** almacenar usuarios, viajes y reservas, contemplando mecanismos de replicación para mejorar la disponibilidad.

## 6.2. Vista de componentes y conectores

Se mantienen los componentes principales de la iteración anterior, con las siguientes responsabilidades:

- **Web / Aplicación móvil:** enviar solicitudes y presentar resultados.
- **Distribuidor de solicitudes:** distribuir las solicitudes entre las instancias disponibles del servidor.
- **Servidor de aplicaciones:** ejecutar la lógica de negocio y acceder a los datos.
- **Integraciones externas:** comunicarse con los proveedores.
- **Bus de eventos y procesamiento en segundo plano:** distribuir y procesar tareas de manera asíncrona y concurrente.
- **Comunicación con almacenamiento y base de datos:** persistir y recuperar la información.

Los componentes se comunican mediante solicitudes y respuestas, APIs externas, eventos y operaciones de lectura y escritura.

## 6.3. Vista de despliegue

Se propone desplegar el sistema en **dos regiones**, cada una con instancias del servidor de aplicaciones, bus de eventos, procesamiento en segundo plano y acceso a los datos.
Un distribuidor de solicitudes enviará el tráfico a las instancias disponibles. Se deberán definir los mecanismos de replicación de datos y recuperación del bus de eventos para afrontar la caída de una región.
Esta propuesta busca mejorar la disponibilidad y soportar picos de demanda, aunque su funcionamiento deberá validarse mediante el diseño detallado del despliegue.

## 6.4. Relación con los drivers

| Driver | Elementos relacionados |
|---|---|
| US-04 y US-05 | API, Gestión de viajes y reservas y Base de datos. |
| QA-R2 y QA-R3 | Interfaces, API y Comunicación con almacenamiento. |
| QA-D1 | Despliegue multirregión, redundancia y replicación de datos. |
| QA-E1 | Distribuidor de solicitudes, Bus de eventos y Procesamiento asíncrono. |
| QA-U1 | Aplicación móvil y GPS. |
| QA-U2 | Interfaces web y móvil, con soporte para distintos idiomas y regiones. |
