# Paso 2: Establecemos los objetivos de la iteración seleccionando los drivers

El objetivo de esta iteración es definir la arquitectura de infraestructura, el despliegue multirregión para alta disponibilidad y los mecanismos de escalabilidad ante eventos masivos.

- **US-07:** Analítica de datos y monetización (consultas pesadas sin degradar la operación).
- **QA-D1:** Caída de una región (H,H)
- **QA-E1:** Pico por disrupción masiva (H,H)
- **QA-S1:** Acceso indebido a itinerarios compartidos (H,M)
- **QA-U2:** Nueva región o idioma (M,M)
- **CON-3:** Sistema preparado arquitectónicamente para operar en el mercado internacional (multirregión).

# Paso 3: Elección de elemento/s a refinar

En esta iteración se refina la infraestructura global y la persistencia del sistema:
1. **Estructura física de despliegue** (incorporación de la Vista de Despliegue con múltiples regiones geográficas).
2. **Capa 3: Datos** (segregación entre base de datos transaccional y almacén analítico).
3. **Módulo "Seguridad y control de acceso"** (reglas de autorización para la compartición social de itinerarios).
4. **Clientes y API** (estrategia de internacionalización y localización).

# Paso 4: Elección de uno o más conceptos de diseño para satisfacer los drivers seleccionados

## Concepto 1: Despliegue multirregión con redundancia activa y conmutación por DNS geográfico

Para tolerar la caída total de un centro de datos o región en la nube (QA-D1), el sistema se despliega en dos regiones geográficas independientes (Región Primaria y Región Secundaria). Un servicio de enrutamiento global (*Global Traffic Manager / GeoDNS*) monitorea la salud del sistema mediante chequeos continuos (*heartbeats*). Si la región activa deja de responder, el tráfico se redirige automáticamente a la región secundaria en menos de 1 minuto, cumpliendo el límite estricto de 5 minutos de inactividad mensual.

### Pros:
- **Tolerancia a desastres:** Garantiza la continuidad total del servicio ante fallas catastróficas regionales de infraestructura.
- **Acceso global eficiente:** Permite dirigir a los usuarios a la región más cercana para reducir la latencia de red (CON-3).

### Contras:
- Incrementa significativamente los costos de infraestructura al duplicar componentes.
- Requiere sincronización continua entre las bases de datos de ambas regiones.

### Tácticas aplicadas:
- **Redundancia activa (*Active redundancy*):** Mantiene instancias operativas en múltiples ubicaciones físicas listas para procesar tráfico.
- **Monitoreo y chequeo de salud (*Heartbeat* / *Ping/Echo*):** Monitorea periódicamente la disponibilidad de cada región para detectar fallos de inmediato.
- **Retiro de servicio / Reconfiguración (*Removal from service*):** Aísla la región dañada redirigiendo las peticiones a la región sana.

### Drivers afectados:
- **QA-D1 (Caída de una región):** Garantiza menos de 5 min/mes de indisponibilidad.
- **CON-3 (Operación multirregión):** Da cumplimiento formal al soporte de infraestructura global.

---

## Concepto 2: Escalado horizontal y balanceo de carga

Para absorber los picos abruptos del domingo-lunes y las disrupciones por tormentas climáticas (+300% de peticiones concurrentes, QA-E1), los componentes del Servidor de Aplicaciones y los *Workers* de ingesta se configuran como servicios sin estado (*stateless*). Se implementan políticas de autoescalado horizontal basadas en umbrales de uso de CPU, memoria y longitud de colas en el bus de eventos, distribuyendo la carga mediante balanceadores (*Load Balancers*).

### Pros:
- **Flexibilidad financiera y técnica:** El sistema escala dinámicamente durante los picos y reduce recursos en horarios de baja demanda.
- **Estabilidad bajo estrés:** Mantiene la tasa de fallos por debajo del 0.1% y la latencia web en menos de 1.5 s durante la crisis.

### Contras:
- Pequeño retardo (1 a 2 minutos) mientras las nuevas instancias virtuales se inicializan y entran al grupo de balanceo.

### Tácticas aplicadas:
- **Aumentar los recursos (*Increase resources*):** Escala automáticamente el número de servidores y contenedores ante incrementos de demanda.
- **Introducir concurrencia (*Introduce concurrency*):** Multiplica los hilos y procesos en ejecución distribuidos a través de balanceadores.

### Drivers afectados:
- **QA-E1 (Pico por disrupción masiva):** Sostiene los picos de 2 millones de usuarios activos sin degradar el servicio.

---

## Concepto 3: Separación del almacén analítico usando replicación asíncrona

Para resolver la monetización y análisis de datos (US-07) sin degradar las operaciones en tiempo real de los viajeros, se separa la base de datos transaccional de un **Almacén de Datos Analítico**. Los eventos de cambios de itinerarios y reservas se replican de forma asíncrona hacia el almacén analítico. El equipo de datos ejecuta sus consultas pesadas de tendencias y cancelaciones exclusivamente contra este almacén.

### Pros:
- **Aislamiento de rendimiento:** Las consultas analíticas de larga duración no bloquean las tablas de los usuarios activos.
- **Modelado especializado:** Permite optimizar los datos analíticos para agregaciones y reportes históricos.

### Contras:
- Consistencia eventual en los datos de reportería (los viajes tardan minutos en estar disponibles para analítica).

### Tácticas aplicadas:
- **Mantener múltiples copias de datos (*Maintain multiple copies of data*):** Separa las copias para lectura analítica de la base de datos operativa principal.
- **Gestionar el tamaño de las tareas (*Manage work sizes / Resource allocation*):** Evita la contención de recursos de CPU y disco entre transacciones web y reportería pesada.

### Drivers afectados:
- **US-07 (Analítica de datos y monetización):** Permite consultas masivas sin perjudicar a los usuarios.
- **QA-R2 (Latencia Web):** Evita que la analítica degrade los 800 ms de respuesta.

---

## Concepto 4: Control de acceso basado en listas de compartición autorizadas

Para satisfacer el requerimiento de privacidad al compartir itinerarios (QA-S1), se refina el módulo de seguridad incorporando una **Lista de Control de Acceso por Itinerario**. El propietario del viaje puede invitar explícitamente a personas designadas por correo o identificador de usuario con permisos específicos (solo lectura del viaje). El sistema valida la identidad del actor y sus permisos antes de renderizar los detalles compartidos, bloqueando y auditando cualquier intento no autorizado.

### Pros:
- **Seguridad granular:** Cada viaje tiene su propio control de acceso sin depender de enlaces públicos expuestos.
- **Trazabilidad:** Se auditan todos los intentos denegados y visualizaciones registradas.

### Contras:
- Obliga a los invitados a poseer una cuenta autenticada para validar su designación.

### Tácticas aplicadas:
- **Autorizar actores (*Authorize actors*):** Valida que el usuario solicitante figure en la lista de personas designadas del viaje.
- **Limitar acceso (*Limit access*):** Restringe la visibilidad exclusivamente a los itinerarios para los cuales se otorgó acceso explícito.

### Drivers afectados:
- **QA-S1 (Acceso indebido a itinerarios compartidos):** Garantiza 100% de accesos no autorizados bloqueados.

---

## Concepto 5: Externalización de recursos de localización y husos horarios

Para cumplir con la operación internacional en múltiples idiomas, monedas y formatos horarios (QA-U2), se separan las cadenas de texto, conversiones monetarias y cálculos horarios de la lógica del núcleo del sistema. Se utilizan paquetes de recursos estáticos (*Resource Bundles*) en el cliente y la API normaliza todas las fechas en tiempo universal UTC, delegando la presentación en huso horario local a la interfaz de usuario.

### Pros:
- **Fácil incorporación de mercados:** Agregar un nuevo idioma o moneda no requiere alterar ni recompilar el código fuente del backend.
- **Consistencia temporal:** Almacenar en UTC evita discrepancias horarias en vuelos que cruzan zonas horarias.

### Tácticas aplicadas:
- **Parametrizar el sistema (*Parameterize / Resource Bundles*):** Separa las variables idiomáticas y de formato de la lógica de negocio.
- **Encapsular (*Encapsulate*):** Aísla las funciones de conversión de divisas en utilitarios independientes.

### Drivers afectados:
- **QA-U2 (Nueva región o idioma):** Incorporación de idiomas sin tocar el núcleo.

