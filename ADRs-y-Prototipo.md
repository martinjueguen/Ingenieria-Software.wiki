# ADRs y Prototipo

Las decisiones de arquitectura tomadas en el Paso 5 de cada iteración del ADD están registradas como **ADRs en formato MADR** en el repositorio. El prototipo que implementa la arquitectura, sus contratos (spec-driven) y sus tests también viven en el repositorio.

## Architecture Decision Records

| N.º | Título | Iteración ADD | Estado | Drivers |
|---|---|:---:|---|---|
| [0001](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/01-arquitectura-cliente-servidor-con-procesamiento-asincrono-orientado-a-eventos.md) | Arquitectura cliente-servidor con procesamiento asíncrono orientado a eventos | 1 | Aceptado | CRN-1, QA-R1, QA-D1, QA-E1, QA-S2 |
| [0002](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/02-separar-clientes-web-movil-del-backend-detras-de-una-api.md) | Separar clientes web/móvil del backend detrás de una API | 1 | Aceptado | CRN-1, CON-2, QA-R2, QA-R3 |
| [0003](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/03-descomponer-gestion-de-viajes-en-reservas-itinerarios-y-ciclo-de-vida.md) | Descomponer gestión de viajes en Servicio de Reservas, Servicio de Itinerarios y Gestor de Ciclo de Vida | 2 | Aceptado | US-04, US-05, QA-M1 |
| [0004](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/04-cache-en-memoria-para-itinerarios-activos-con-invalidacion.md) | Caché en memoria para itinerarios activos con invalidación ante modificaciones | 2 | Aceptado | QA-R2, QA-E1, US-04 |
| [0005](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/05-endpoint-de-resumen-ligero-para-movil.md) | Endpoint de resumen ligero para móvil (Trip Summary) | 2 | Aceptado | QA-R3, QA-U1, CON-2 |
| [0006](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/06-archivado-automatico-mediante-proceso-programado.md) | Archivado automático mediante proceso programado en segundo plano | 2 | Aceptado | US-05, QA-R2 |
| [0007](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/07-adaptadores-desacoplados-con-modelo-canonico-de-reserva.md) | Adaptadores desacoplados con modelo canónico de reserva | 3 | Aceptado | US-03, QA-I1, QA-I2, CON-1, QA-M1 |
| [0008](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/08-colas-persistentes-y-trabajadores-concurrentes-para-ingesta.md) | Colas de mensajería persistentes y trabajadores concurrentes para ingesta | 3 | Aceptado | US-01, QA-R1, QA-E1 |
| [0009](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/09-filtrado-por-whitelist-oauth-solo-lectura-y-tokens-cifrados.md) | Filtrado previo por whitelist, OAuth de solo lectura y tokens cifrados en reposo | 3 | Aceptado | US-02, QA-S2, US-01 |
| [0010](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/10-deteccion-de-excepciones-y-reintentos-con-backoff-exponencial.md) | Detección de excepciones y reintentos con backoff exponencial, manteniendo el último estado conocido | 3 | Aceptado | QA-D2, QA-R1 |
| [0011](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/11-adaptador-de-salida-hacia-la-agencia-de-viajes-preferida.md) | Adaptador de salida hacia la agencia de viajes preferida | 3 | Aceptado | US-06, QA-I1, CON-1 |
| [0012](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/12-despliegue-multirregion-activo-pasivo-caliente-con-geodns.md) | Despliegue multirregión activo-pasivo caliente con GeoDNS y heartbeat | 4 | Aceptado | QA-D1, CON-3 |
| [0013](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/13-servicios-sin-estado-con-autoescalado-horizontal.md) | Servicios sin estado con autoescalado horizontal de API y workers | 4 | Aceptado | QA-E1 |
| [0014](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/14-almacen-analitico-olap-segregado-con-sincronizacion-asincrona.md) | Almacén analítico (OLAP) segregado con sincronización asíncrona | 4 | Aceptado | US-07, QA-R2 |
| [0015](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/15-listas-de-control-de-acceso-por-itinerario-y-auditoria.md) | Listas de control de acceso por itinerario compartido y registro de auditoría | 4 | Aceptado | QA-S1 |
| [0016](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/16-almacenamiento-en-utc-y-paquetes-de-localizacion-externos.md) | Almacenamiento en UTC y paquetes de localización externos | 4 | Aceptado | QA-U2, CON-3 |
| [0017](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/17-stack-tecnologico-del-prototipo.md) | Stack tecnológico del prototipo: Python + FastAPI + SQLite, infraestructura en proceso detrás de interfaces | Prototipo | Aceptado | CRN-1, QA-M1, QA-I1 |
| [0018](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/18-spec-driven-contratos-openapi-y-json-schema.md) | Desarrollo guiado por especificaciones: contrato OpenAPI y JSON Schema de eventos | Prototipo | Aceptado | QA-M1, QA-I1, QA-I2 |
| [0019](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/19-modulo-de-recomendacion-con-precalculo-asincrono-dirigido-por-eventos.md) | Módulo de recomendación en la Capa 2 con precálculo asíncrono dirigido por eventos | 5 | Aceptado | US-08, QA-R4, QA-R2 |
| [0020](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/20-estrategia-de-puntuacion-intercambiable-con-modelo-hibrido.md) | Estrategia de puntuación intercambiable (Strategy) con un modelo híbrido inicial | 5 | Aceptado | QA-M2, US-08 |
| [0021](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/21-human-in-the-loop-con-feedback-como-evento-y-aprendizaje-online.md) | Optimización human-in-the-loop: feedback como evento y aprendizaje online de pesos | 5 | Aceptado | US-08, QA-R4 |
| [0022](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/22-puerto-de-catalogo-de-ofertas-separado-con-modelo-canonico.md) | Puerto de catálogo de ofertas separado, con modelo canónico de Oferta | 5 | Aceptado | QA-M2, QA-I1, CON-1 |
| [0023](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/23-recomendaciones-como-funcion-no-critica-con-degradacion-controlada.md) | Recomendaciones como función no crítica, con degradación controlada | 5 | Aceptado | QA-D3, QA-E1 |
| [0024](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/24-privacidad-en-el-aprendizaje-de-preferencias.md) | Privacidad en el aprendizaje de preferencias: historial propio y agregados anonimizados | 5 | Aceptado | QA-S3, US-07 |

Índice y convenciones: [docs/adr/README.md](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/adr/README.md).

## Del ADD al código

| Qué | Dónde |
|---|---|
| Vistas implementadas (módulos, componentes y conectores, secuencia, despliegue) | [docs/arquitectura.md](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/arquitectura.md) |
| Matriz de trazabilidad driver → ADR → spec → código → test | [docs/trazabilidad.md](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/docs/trazabilidad.md) |
| Contratos: OpenAPI y JSON Schema de eventos | [specs/](https://github.com/martinjueguen/Ingenieria-Software/tree/Trabajo-Final/specs) |
| Código del prototipo | [trotamundos/](https://github.com/martinjueguen/Ingenieria-Software/tree/Trabajo-Final/trotamundos) |
| Tests por iteración y driver | [tests/](https://github.com/martinjueguen/Ingenieria-Software/tree/Trabajo-Final/tests) |
| Cómo instalar, ejecutar (Windows y Linux) y probar | [README](https://github.com/martinjueguen/Ingenieria-Software/blob/Trabajo-Final/README.md) |

## Requerimiento avanzado (2da entrega)

Se eligió la **Opción A: Sistema de Recomendación** con optimización *human-in-the-loop*. Diseño en [[ADD ‐ Iteración 5]] y ADRs 0019 a 0024.
