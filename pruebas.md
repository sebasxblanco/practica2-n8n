# Plan de pruebas

Entorno: n8n 2.46.4 en Docker, con Google Sheets y SMTP reales. Horas de España, salvo las marcadas como UTC en las salidas.

Las pruebas T3, T4 y T12 son del 28/11/2026. El 30/11/2026 se cambiaron los enlaces a Google Sheets y se añadió el código 503; con esa versión se repitieron T5 y T6 (30/11/2026) y T1, T2 y T7-T11 (08/12/2026).



| Nº | Caso | Resultado obtenido | Evidencia |
|---|---|---|---|
| T1 | Ciclo completo | Ejecución manual 62: 6 filas en `checks`, 2 OK, 1 DEGRADADO y 3 CAÍDO | [salida](evidencias/salidas/t1-ciclo-completo.txt), [ejecución 62](evidencias/capturas/t1-ejecucion-62.png), [hoja checks](evidencias/capturas/t1-hoja-checks.png) |
| T2 | Reintentos | Ejecución 62. `dominio-roto`: 2015 ms y salida de error (3 intentos). `api-503`: 285 ms y salida de éxito (sin reintento) | [salida](evidencias/salidas/t2-reintentos.txt), [error de dominio-roto](evidencias/capturas/t2-ejecucion-62-dominio-roto.png) |
| T3 | Anti-spam | 4, 0 y 0 avisos en tres ciclos seguidos (15:00, 15:05 y 15:10) | [salida](evidencias/salidas/t3-anti-spam.txt), [ciclo 1](evidencias/capturas/t1-t3-ejecucion-38-ciclo-1.png), [ciclo 2](evidencias/capturas/t3-ejecucion-40-ciclo-2.png), [0 avisos](evidencias/capturas/t3-ejecucion-40-avisos-0.png), [ciclo 3](evidencias/capturas/t3-ejecucion-42-ciclo-3.png), [0 avisos](evidencias/capturas/t3-ejecucion-42-avisos-0.png), [correo CRÍTICO](evidencias/capturas/correo-t3-critico-dominio-roto.png), [correo AVISO](evidencias/capturas/correo-t3-aviso-api-lenta.png) |
| T4 | Recuperación | Con `api-503` apuntando a `/status/200`: 1 aviso, CAÍDO → OK. Después se restauró la URL | [salida](evidencias/salidas/t4-recuperacion.txt), [ejecución 44](evidencias/capturas/t4-ejecucion-44.png), [1 aviso](evidencias/capturas/t4-ejecucion-44-avisos-1.png), [correo](evidencias/capturas/correo-t4-recuperado-api-503.png) |
| T5 | API sin clave | 403 | [salida](evidencias/salidas/t5.txt) |
| T6 | Datos inválidos | 400 con 2 errores | [salida](evidencias/salidas/t6.txt) |
| T7 | Usuario inexistente | 422 que indica `reportado_por` (id 99) | [salida](evidencias/salidas/t7.txt), [ejecución 59](evidencias/capturas/t7-ejecucion-59.png) |
| T8 | Válida, media | 201, vence a las +24 h y no llama al notificador | [salida](evidencias/salidas/t8.txt), [ejecución 58](evidencias/capturas/t8-ejecucion-58.png), [hoja incidencias](evidencias/capturas/t8-t9-hoja-incidencias.png) |
| T9 | Válida, crítica | 201, vence a las +4 h, el 02 se ejecuta (ejecución 61) y llega el correo | [salida](evidencias/salidas/t9.txt), [hoja incidencias](evidencias/capturas/t8-t9-hoja-incidencias.png), [correo](evidencias/capturas/correo-t9-incidencia-critica.png) |
| T10 | Informe con datos | Ejecución 70: 6 servicios con 3 checks cada uno, 2 incidencias abiertas y CSV con los mismos valores. Estado global: CAÍDO | [métricas](evidencias/salidas/t10-metricas.txt), [CSV](evidencias/informe_2026-12-08.csv), [correo](evidencias/capturas/correo-t10-informe.png) |
| T11 | Informe sin datos | Ejecución 71 sobre un libro con las hojas vacías (solo cabeceras): estado SIN DATOS, correo recibido y sin errores | [salida](evidencias/salidas/t11-sin-datos.txt), [correo](evidencias/capturas/correo-t11-informe-sin-datos.png) |
| T12 | Error global | 05 identifica `03-api-incidencias` y `Fallo de prueba` y el correo llegó. El nodo temporal ya está quitado | [salida](evidencias/salidas/t12-error-global.txt), [fallo en 03](evidencias/capturas/t12-ejecucion-49-fallo.png), [ejecución 50](evidencias/capturas/t12-ejecucion-50-manejador.png), [contexto](evidencias/capturas/t12-ejecucion-50-contexto.png), [correo](evidencias/capturas/correo-t12-error-n8n.png) |
| Extra | Servicio de usuarios caído | 503 con un usuario válido (30/11/2026) | [salida](evidencias/salidas/extra-503.txt) |

## Notas

- **T1**: los 2 avisos son recuperaciones (CAÍDO → OK y DEGRADADO → OK) respecto al último estado guardado, del 30/11/2026, cuando la red no llegaba a los servicios.
- **T10**: incluye la ejecución 62 y dos ciclos más lanzados por CLI (64 y 66), sin avisos nuevos.
- **T11**: el informe se lanzó con `P2_SHEET_ID` apuntando a un libro de prueba con solo las cabeceras; el libro real no se vació.
- **T12**: el fallo se provocó con una petición al webhook de producción. El cliente recibió un 500.

## Importación en un n8n limpio

El 30/11/2026 se importaron los 5 JSON en un contenedor nuevo de n8n 2.46.4, sin datos previos:

- 5 workflows importados con sus IDs.
- Nodos y conexiones idénticos a los JSON entregados.
- Error Workflow de 01-04 enlazado a `p2ManejadorErr05`.

En esta prueba no se configuraron credenciales ni se ejecutaron los workflows.
