# Paso 2: Establecemos los objetivos de la iteración seleccionando los drivers

El objetivo de esta iteración es diseñar en detalle el subsistema de **Integración con servicios externos** y el **Procesamiento asíncrono**, resolviendo el escaneo automático de correos, la conexión con APIs de proveedores turísticos (aerolíneas, hoteles, agencias) y la protección de los datos de acceso del usuario.

**Drivers seleccionados:**
- **US-01:** Procesamiento de correo electrónico (sondeo y extracción automática de reservas)
- **US-02:** Filtros y lista blanca / *whitelist* (lectura exclusiva de remitentes autorizados)
- **US-03:** Integración de reservas con APIs de terceros (obtener cambios y cancelaciones de aerolíneas/hoteles)
- **US-06:** Resolución de problemas con agencia preferida (conectar con soporte enviando el contexto del viaje)
- **QA-R1:** Propagación de actualizaciones (H,H)
- **QA-I1:** Nuevo proveedor de viajes (H,M)
- **QA-I2:** Nuevo proveedor de correo y red social (M,M)
- **QA-S2:** Compromiso del acceso al correo (H,H)
- **QA-D2:** Falla de un proveedor externo (H,M)

# Paso 3: Elección de elemento/s a refinar

Refinaremos los siguientes componentes identificados en las iteraciones anteriores:
1. **Módulo "Integración con servicios externos"** (Capa 2).
2. **Módulo "Procesamiento asíncrono" y "Bus de eventos"** (Capa 2).
3. **Módulo "Seguridad y control de acceso"** (Capa 2).

# Paso 4: Elección de uno o más conceptos de diseño para satisfacer los drivers seleccionados

## Concepto 1: Capa de adaptadores con modelo canónico de datos

Se implementa el patrón Adaptador para desacoplar al sistema de las especificaciones propietarias de cada aerolínea, hotel o proveedor de correo. Cada servicio externo cuenta con un conector específico que traduce los formatos externos heterogéneos a un **Modelo Canónico de Reserva** interno. Para la integración con la agencia preferida del usuario (US-06), se añade un adaptador de salida que serializa el itinerario en un formato estándar de contingencia.

### Pros:
- **Aislamiento:** Si una aerolínea modifica su API o se agrega un nuevo proveedor, solo se crea o modifica su adaptador correspondiente sin tocar el núcleo del sistema.
- **Estandarización interna:** El motor de reservas y los itinerarios solo conocen el modelo de datos interno de Trotamundos.

### Contras:
- Requiere mantener módulos de traducción específicos y sincronizarlos ante cambios de versiones de APIs de terceros.

### Tácticas aplicadas:
- **Usar un intermediario (*Use an intermediary*):** El adaptador actúa como intermediario para evitar el acoplamiento directo entre sistemas externos y el dominio interno.
- **Encapsular (*Encapsulate*):** Oculta los detalles de comunicación de cada API externa detrás de una interfaz unificada.

### Drivers afectados:
- **US-03 (Integración con terceros):** Estandariza la ingesta de cambios desde aerolíneas y hoteles.
- **US-06 (Agencia preferida):** *Seleccionado.* Facilita enviar el contexto del viaje a la agencia mediante su propio adaptador.
- **QA-I1 y QA-I2 (Interoperabilidad):** Garantiza agregar proveedores en $\le 2\text{ semanas}$ sin modificar el resto de la aplicación.
- **CON-1 (APIs estándar de viajes):** Respeta el uso de interfaces estándares de la industria turística.

---

## Concepto 2: Pipeline de ingesta asíncrona mediante colas de mensajería y trabajadores concurrentes

La recepción de eventos externos (webhooks de aerolíneas o sondeo periódico de casillas) no procesa los datos en el acto. En su lugar, deposita los mensajes en colas de mensajería persistentes dentro del Bus de Eventos. Un grupo de procesos trabajadores (*Workers* de Ingesta) consume los mensajes en paralelo, ejecutando el análisis sintáctico (*parsing*) del correo o actualización, actualizando la base de datos e invalidando la caché correspondiente dentro de la ventana de 5 minutos.

### Pros:
- **Cumplimiento de latencia de propagación:** El procesamiento concurrente asegura procesar las actualizaciones dentro del umbral de 5 minutos (QA-R1).
- **Resiliencia ante picos:** Si una aerolínea envía miles de actualizaciones por mal clima, las colas amortiguan la carga protegiendo al backend.

### Contras:
- Introduce consistencia eventual: los cambios externos tardan algunos segundos o minutos en reflejarse en la base operativa.

### Tácticas aplicadas:
- **Encolar solicitudes (*Queue requests*):** Desacopla la recepción del evento del tiempo que toma su procesamiento y extracción.
- **Introducir concurrencia (*Introduce concurrency*):** Permite procesar múltiples correos y actualizaciones externas en paralelo mediante un grupo de trabajadores (*worker pool*).

### Drivers afectados:
- **US-01 (Procesamiento de correos):** Procesa de forma automatizada y en segundo plano los mensajes detectados.
- **QA-R1 (Propagación de actualizaciones):** Garantiza el tiempo de entrega y renderizado de la actualización externa.
- **QA-E1 (Picos masivos):** *No seleccionado para esta iteración.* Se ve favorecido porque las colas evitan el desbordamiento de la base de datos durante cancelaciones masivas.

---

## Concepto 3: Filtrado previo por Whitelist y gestión de credenciales con mínimo privilegio

Para garantizar la privacidad y la seguridad en el acceso a las casillas de correo, el sistema se conecta mediante el protocolo OAuth 2.0 solicitando únicamente alcance de solo lectura (*read-only*). Las credenciales y tokens de acceso se almacenan cifrados en reposo. Durante el escaneo, el sistema evalúa en primer término una lista blanca (*whitelist*) configurable por el usuario (US-02); los correos cuyo remitente no coincida con un dominio autorizado se descartan de inmediato sin examinar su asunto ni su cuerpo.

### Pros:
- **Protección estricta de la privacidad:** Ningún correo personal fuera de los remitentes autorizados es analizado ni almacenado.
- **Seguridad ante robo de credenciales:** Si un token es interceptado, su impacto es nulo para acciones de escritura o borrado en la casilla del usuario.

### Contras:
- Dependencia del correcto consentimiento OAuth por parte del usuario y de la correcta configuración de los filtros de remitentes.

### Tácticas aplicadas:
- **Limitar acceso (*Limit access*):** Aplica el principio de mínimo privilegio restringiendo los alcances (*scopes*) de los tokens OAuth a lectura exclusiva.
- **Autorizar actores (*Authorize actors*):** Comprueba mediante la lista blanca si el remitente externo tiene autorización para suministrar datos de viaje.
- **Cifrar datos (*Encrypt data*):** Protege los tokens de acceso almacenados en la base de datos mediante cifrado fuerte en reposo.

### Drivers afectados:
- **US-02 (Filtros y Whitelist):** Otorga al usuario control sobre qué correos procesar.
- **QA-S2 (Compromiso del acceso al correo):** Limita el alcance a solo lectura y resguarda los tokens de acceso ante accesos no autorizados.

---

## Concepto 4: Tolerancia a fallas de proveedores externos mediante reintentos y almacenamiento del último estado conocido

Cuando un proveedor externo (API de aerolínea, hotel o correo) no responde o arroja un error de comunicación, el conector captura la excepción, mantiene intacta la última información confirmada del viaje en el panel y encola un evento de reintento controlado con retroceso exponencial (*exponential backoff*). Al recuperarse el proveedor externo, el sistema reconcilia la información sin haber provocado caídas en el servicio.

### Pros:
- **Continuidad operativa:** La indisponibilidad de un tercero no interrumpe el uso del panel ni bloquea al usuario.
- **Reconciliación transparente:** La actualización pendiente se aplica automáticamente al restablecerse el canal externo.

### Contras:
- El usuario puede ver datos que no reflejan el último cambio en tiempo real durante el lapso en que el proveedor externo esté caído.

### Tácticas aplicadas:
- **Detección de excepciones (*Exception detection*):** Captura fallas de conectividad y respuestas anómalas de las APIs externas.
- **Reintento (*Retry*):** Reprograma los intentos de consulta a la API externa espaciándolos en el tiempo para no sobrecargar el enlace.

### Drivers afectados:
- **QA-D2 (Falla de proveedor externo):** Asegura 0 minutos de inactividad en el panel ante caídas de proveedores turísticos.
- **QA-R1 (Propagación de actualizaciones):** Facilita la reconciliación rápida una vez recuperada la conexión externa.

---

# Paso 5: registrar decisiones de diseño



# Paso 6: Vistas e instanciación de elementos y responsabilidaes



# Paso 7: Revisión de los drivers atacados y del logro del objetivo de la iteración

