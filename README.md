# Práctica 2 · Plataforma de monitorización e incidencias con n8n

Despliegue y Automatización · 4º Ingeniería Informática · UCJC

Cinco workflows de n8n que vigilan servicios, reciben incidencias por una API protegida, avisan por correo solo cuando algo cambia y envían un informe diario. Los datos se comparten en un libro de Google Sheets.

## Arquitectura

```mermaid
flowchart LR
    M[01-monitor-salud] -->|siempre| N[02-notificador]
    A[03-api-incidencias] -->|solo críticas| N
    N --> C[Correo]
    M --> S1[(checks)]
    A --> S2[(incidencias)]
    S1 --> I[04-informe-diario]
    S2 --> I
    I --> C
    M & N & A & I -.->|fallo inesperado| E[05-manejador-errores]
    E --> C
```

| Workflow | ID | Disparo |
|---|---|---|
| 01-monitor-salud | `p2MonitorSalud01` | Cada 5 min o manual |
| 02-notificador | `p2Notificador002` | Lo llaman 01 y 03 |
| 03-api-incidencias | `p2ApiIncident003` | `POST /webhook/incidencias` |
| 04-informe-diario | `p2InformeDiari04` | Cada día a las 08:00 o manual |
| 05-manejador-errores | `p2ManejadorErr05` | Error Trigger |

## Puesta en marcha

Requisitos: Docker con Compose, una cuenta de Google y una cuenta SMTP.

1. Crear en Google Sheets el libro `n8n_practica2` con dos hojas y estas cabeceras en la fila 1:
   - `checks`: timestamp, servicio, url, estado, http_status, latencia_ms, error
   - `incidencias`: id, creada, vence, servicio, severidad, descripcion, reportado_por, responsable, email, sla_horas, estado
2. Configurar y arrancar:
   ```bash
   cp .env.example .env        # rellenar correos e ID del libro
   docker volume create n8n_data
   docker compose up -d
   ```
3. Abrir `http://localhost:5678` y crear el usuario propietario.
4. Importar los workflows. Se usa la CLI porque conserva los IDs, y 01, 03 y los Error Workflow se enlazan por ID:
   ```bash
   docker cp workflows n8n:/tmp/workflows
   docker exec n8n n8n import:workflow --separate --input=/tmp/workflows
   ```
5. Crear estas credenciales y asignarlas en los nodos que las piden:

   | Credencial | Tipo | Nodos |
   |---|---|---|
   | Google Sheets account | Google Sheets OAuth2 | Google Sheets de 01, 03 y 04 |
   | P2 - SMTP Gmail | SMTP | Email Send de 02, 04 y 05 |
   | P2 - X-API-Key incidencias | Header Auth, con nombre `X-API-Key` | Webhook de 03 |

6. Activar los workflows en este orden: 05, 02, 03, 04 y 01. Los llamados van antes que los que los llaman.

Los JSON solo guardan el nombre y el ID interno de cada credencial, nunca su contenido. Los correos y el ID del libro se leen de variables de entorno, por lo que `N8N_BLOCK_ENV_ACCESS_IN_NODE` debe estar en `false`, como ya viene en el compose.

## Workflows

### 01-monitor-salud

![01-monitor-salud](evidencias/capturas/workflow-01-monitor-salud.png)

| Nodo | Función |
|---|---|
| Cada 5 minutos / Ejecución manual | Disparadores; ambos entran en Config |
| Config | Única fuente de servicios, `umbral_ms` (1500) y `timeout_ms` (5000) |
| Recorrer servicios | Bucle de un servicio por vuelta |
| Marcar t0 | Guarda el instante anterior a la petición |
| Comprobar servicio | Petición HTTP con timeout, 3 intentos, Never Error y salida de error |
| Normalizar respuesta / Normalizar error de red | Dejan los mismos campos en las dos salidas y calculan la latencia |
| Unir resultados | Junta ambas salidas |
| Clasificar estado | Switch con CAÍDO, DEGRADADO, OK y fallback |
| Estado CAÍDO / DEGRADADO / OK / no clasificable | Asignan el estado; lo no clasificable se registra como CAÍDO |
| Registrar en checks | Añade la fila en Google Sheets |
| Preparar avisos | Convierte los 6 resultados al contrato del notificador |
| Llamar al notificador | Llama a 02 y espera su respuesta |
| Contar avisos | Cuenta los avisos enviados y lo escribe en el log |

### 02-notificador

![02-notificador](evidencias/capturas/workflow-02-notificador.png)

| Nodo | Función |
|---|---|
| Entrada del notificador | Recibe `tipo`, `clave`, `estado` y `detalle` |
| Detectar cambio | Compara con el último estado guardado en Static Data |
| ¿Hay que avisar? | Separa lo que se notifica de lo que no |
| Tipo de aviso | Switch: crítico, aviso o recuperado |
| Asunto CRÍTICO / AVISO / RECUPERADO | Fijan el prefijo del asunto |
| Unir tipos de aviso | Junta las tres ramas |
| Construir mensaje HTML | Monta la tabla con el estado anterior y el nuevo, el detalle y la fecha |
| Enviar correo | Envío por SMTP |
| Respuesta: avisado / Respuesta: sin aviso | Preparan `notificado` y `motivo`, además de la clave |
| Respuesta al llamador | Une las respuestas y las devuelve |

### 03-api-incidencias

![03-api-incidencias](evidencias/capturas/workflow-03-api-incidencias.png)

| Nodo | Función |
|---|---|
| POST /incidencias | Webhook con Header Auth; sin clave válida devuelve 403 |
| Validar petición | Aplica las 4 reglas y acumula todos los errores |
| ¿Petición válida? / Responder 400 | Corta las peticiones inválidas con la lista de errores |
| Obtener usuario | Consulta JSONPlaceholder, con salida de error |
| ¿Usuario inexistente? | Distingue un 404 de un fallo de red o timeout |
| Responder 422 / Responder 503 | El usuario no existe / no se ha podido comprobar |
| SLA por severidad | Switch por severidad |
| SLA 4 h / 8 h / 24 h / 72 h | Asignan las horas |
| Unir ramas SLA | Merge (Append) de las cuatro ramas |
| Construir registro | Genera el id, las fechas, el responsable y el estado `ABIERTA` |
| Registrar incidencia | Añade la fila en Google Sheets |
| Responder 201 | Devuelve `ok`, `id`, `vence` y `responsable` |
| ¿Es crítica? / Avisar al notificador | Si es crítica, llama a 02 sin esperar |

| Código | Caso |
|---|---|
| 201 | Incidencia registrada |
| 400 | Campos inválidos o ausentes |
| 403 | Falta `X-API-Key` o es incorrecta |
| 422 | `reportado_por` no existe |
| 503 | El servicio de usuarios no responde (añadido al contrato) |

### 04-informe-diario

![04-informe-diario](evidencias/capturas/workflow-04-informe-diario.png)

| Nodo | Función |
|---|---|
| Cada día a las 08:00 / Ejecución manual | Disparadores |
| Leer checks / Leer incidencias | Lectura de las dos hojas con Always Output Data |
| Checks últimas 24 h / Incidencias últimas 24 h | Filtro temporal |
| Unir datos | Junta las dos ramas |
| Calcular métricas | Un item por servicio y otro de resumen con el estado global |
| Solo servicios / Columnas del CSV / Generar CSV | Crean `informe_AAAA-MM-DD.csv` |
| Construir informe HTML | Tabla con colores de disponibilidad y bloque de incidencias |
| Enviar informe | Correo HTML con el CSV adjunto |

El p95 usa el rango más cercano: la posición `ceil(0,95 · N)` de la lista ordenada. Los errores de red no cuentan en las latencias porque no tienen respuesta HTTP.

### 05-manejador-errores

![05-manejador-errores](evidencias/capturas/workflow-05-manejador-errores.png)

| Nodo | Función |
|---|---|
| Error en un workflow | Error Trigger |
| Extraer contexto | Workflow, nodo, mensaje, hora y enlace a la ejecución |
| Enviar alerta de error | Correo `[ERROR n8n] <workflow> – <nodo>` |

Para evitar bucles, no llama al notificador ni a Google Sheets.

## Decisiones de diseño

| Decisión | Alternativa | Motivo |
|---|---|---|
| Importar con la CLI y enlazar por ID | Enlazar por nombre o a mano | Los enlaces siguen funcionando tras importar |
| ID del libro en `.env` y hojas por nombre | ID y `gid` en cada nodo | El `gid` cambia en cada libro; así solo se configura una vez |
| `reportado_por` se valida como entero positivo | Limitarlo a 1-10 en la validación | Con el límite, el 99 daría 400 y T7 pide 422. Que exista lo decide la consulta |
| 503 aparte del 422 | Toda salida de error responde 422 | Un timeout no demuestra que el usuario no exista |
| 03 responde sin esperar al notificador | Esperar al correo | La respuesta de la API no depende del SMTP |
| Convert to File | Spreadsheet File | Es el nodo que genera el CSV en la versión de n8n usada |
| Versión de n8n fijada (2.46.4) | `latest` | El entorno se puede reproducir |

## Preguntas

**P1. Con Never Error activado, ¿por qué el 503 no se reintenta y el dominio roto sí?**
Retry On Fail solo actúa cuando el nodo falla. Con Never Error, una respuesta 503 es una respuesta válida: el nodo termina bien y no hay nada que reintentar. El dominio roto ni siquiera obtiene respuesta HTTP (`ENOTFOUND`), así que el nodo falla y agota los 3 intentos antes de usar la salida de error. En la ejecución 62 (T2), `dominio-roto` tardó 2015 ms (dos esperas de 1000 ms) y `api-503`, 285 ms.

**P2. ¿Por qué una ejecución manual siempre parece «notificar todo»?**
Porque n8n no guarda los cambios de Static Data en las ejecuciones manuales. Si la memoria está vacía, cada prueba vuelve a ver todos los servicios por primera vez y notifica de nuevo los que no están en OK. Con ejecuciones de producción, el estado se conserva y solo se notifican los cambios.

**P3. ¿Por qué un usuario inexistente es 422 y no 400?**
Porque la petición está bien formada y cumple las reglas de formato, pero no se puede procesar al referirse a un usuario que no existe.

**P5. ¿Salida de error de un nodo o Error Workflow?**
La salida de error sirve para fallos previstos que forman parte de la lógica: el flujo sigue y decide qué hacer, como marcar un servicio CAÍDO. El Error Workflow es la red de seguridad para lo no previsto: la ejecución ya se ha detenido y solo queda avisar con contexto. Conviene usar la primera cuando hay una respuesta concreta para ese fallo y el segundo para todo lo demás.

## Problemas encontrados

| Problema | Solución |
|---|---|
| Un timeout de JSONPlaceholder devolvía 422 «usuario inexistente», aunque el usuario fuera válido | Nodo `¿Usuario inexistente?`: solo el 404 da 422 y el resto da 503 |
| Las hojas estaban enlazadas por `gid`, que cambia en cada libro | Hojas por nombre e ID del libro en `.env` |
| n8n mostraba «Account connected» con el token de Google caducado | Desconectar la credencial y volver a iniciar sesión |
| Al lanzar el fallo de T12 con `n8n execute`, la ejecución de 05 no terminaba | Provocar el fallo con una petición real al webhook |
| `n8n execute` choca con el puerto del Task Broker del servidor | `docker exec -e N8N_RUNNERS_BROKER_PORT=5690 ...` |
| Con mala conexión, servicios sanos salen como CAÍDO o DEGRADADO | El monitor mide desde su propia red: comprobar la conexión y repetir |
| T11 pide hojas vacías, pero vaciar el libro borraría las evidencias de T1-T10 | Lanzar 04 con `P2_SHEET_ID` apuntando a un libro de prueba con solo las cabeceras |

## Limitaciones

- El notificador guarda el nuevo estado antes de enviar el correo. Si el SMTP falla, 05 recibe el error, pero ese cambio no se vuelve a notificar.
- n8n tiene que estar encendido a las 08:00 para que salga el informe.

## Reparto de trabajo

Práctica individual: Sebastián Blanco.

## Pruebas

Los resultados de T1-T12 están en [pruebas.md](pruebas.md) y las salidas, en [`evidencias/`](evidencias/).
