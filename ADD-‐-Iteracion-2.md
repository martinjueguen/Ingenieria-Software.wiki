# Paso 2: Establecemos los objetivos de la iteración seleccionando los drivers

En esta iteración vamos a atacar los requerimientos funcionales principales del sistema, que consiste en la gestión de reservas, la organización por viaje y las interfaces web y movil, teniendo en cuenta también atributos de calidad para que el sistema responda rápido, organize las reservas correctamente y soporte millones de usuarios, por lo tanto, los drivers seleccionados son:

- US-04: Gestión manual de reservas  
- US-05: Ciclo de vida del viaje (agrupación y archivado)  
- QA-R1: Propagación de actualizaciones (H,H)  
- QA-R2: Latencia Web (H,M)  
- QA-R3: Primer despliegue móvil (M,M)  
- QA-D1: Caída de una región (H,H)  
- QA-D2: Falla de un proveedor externo (H,M)  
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