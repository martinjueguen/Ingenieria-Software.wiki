# Restricciones del sistema "Trotamundos"
 
Una restricción (*constraint*) es una decisión sobre la que el arquitecto tiene poco o ningún control. Las restricciones listadas acá surgen del enunciado del TPE y funcionan como drivers del proceso ADD (paso 1: revisión de inputs).
 
| ID | Restricción | Origen en el enunciado | Atributo de calidad relacionado |
|----|-------------|------------------------|---------------------------------|
| CON-1 | El sistema debe integrarse con sistemas de viajes de terceros (intercambios de aerolíneas, hoteles y rentadoras de autos) mediante APIs estándar, para obtener detalles de reservas, actualizaciones y cancelaciones. | Requerimientos funcionales (Integración con Terceros); Interoperabilidad | Interoperabilidad, Evolucionabilidad |
| CON-2 | El sistema debe obtener las reservas escaneando el correo electrónico de los usuarios a través de proveedores de email existentes, con acceso seguro y autorizado. | Requerimientos funcionales (Procesamiento de Correo); Interoperabilidad; Seguridad | Interoperabilidad, Seguridad y Privacidad |
| CON-3 | El sistema debe integrarse con la agencia de viajes preferida del usuario para facilitar la resolución rápida de problemas. | Requerimientos funcionales (Resolución de Problemas) | Interoperabilidad |
| CON-4 | El sistema debe interoperar con redes sociales para compartir itinerarios. | Interoperabilidad | Interoperabilidad, Seguridad y Privacidad |
| CON-5 | El sistema debe ser accesible tanto desde la web como desde dispositivos móviles, con una interfaz rica que aproveche capacidades nativas como el GPS. | Introducción ("ya sea a través de la web o desde su dispositivo móvil"); Usabilidad | Usabilidad, Rendimiento |
| CON-6 | El sistema debe estar preparado para operar en el mercado internacional (multirregión) y ser accesible globalmente. | Disponibilidad ("uso global"); Usabilidad e Internacionalización | Disponibilidad, Usabilidad, Escalabilidad |
 
## Observaciones
 
- El enunciado no impone tecnologías, proveedor de nube, licencias ni presupuesto. Si el equipo define alguno (por ejemplo, por conocimiento previo), conviene registrarlo como *architectural concern* (CRN-n) o como una nueva restricción, justificándolo.
- Las cifras del enunciado (15 millones de cuentas, 2 millones de usuarios activos por semana, 5 minutos de caída por mes, 800 ms, 1,4 s, 5 minutos de latencia de actualización) son escenarios de atributos de calidad (QA-n), no restricciones.
- CON-6 se solapa con atributos de calidad (disponibilidad e internacionalización). Se la trata como restricción porque determina decisiones de despliegue que el arquitecto no puede evitar, pero el equipo puede reclasificarla como QA o concern si lo prefiere.
 