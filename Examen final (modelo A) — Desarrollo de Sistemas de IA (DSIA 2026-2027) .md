# Examen final (modelo A) — Desarrollo de Sistemas de IA (DSIA 2026-2027)

**Nombre:** Daniel 

**Apellidos:** Alonso Gómez 

## Instrucciones

- **Duración:** 3 horas. **Puntuación:** 10 puntos.
- Responde **en este mismo notebook**, en la celda *Respuesta* que hay debajo de cada pregunta. Puedes añadir las celdas que necesites.
- **No hace falta escribir código.** Se evalúa el **diseño** y su **justificación**: respuestas breves, concretas y adaptadas al caso.
- **Diagramas:** puedes hacerlos en Markdown con Mermaid (dentro de una celda de este notebook) o con cualquier otra herramienta (Excel, Paint, software de diagramas…) y subir la imagen a tu repositorio de GitHub junto al notebook, indicando su nombre en la respuesta. Tienen que ser **visuales y detallados**: no sirven dos cajas y dos líneas. Debe verse qué hace cada componente y cómo fluye la información.
- **Recomendación para el diagrama:** dibújalo primero en papel (componentes, flechas y qué se ejecuta por lotes o bajo demanda) y después pásalo a Mermaid o a la herramienta que elijas.
- Usa los conceptos vistos en clase. Si usas un término que no hemos visto, explícalo.
- **Se permite consultar los apuntes de la asignatura.**
- El examen se realiza con **QuietExam**: el acceso a herramientas de IA y de mensajería está bloqueado.

**Tiempo orientativo:** P1 20 min · P2 30 min · P3 70 min · P4 30 min · P5 25 min · revisión 5 min.

## El caso

**MesaLista** es una *startup* madrileña de 40 personas con una app de reservas que usan **600 restaurantes** y unos **300.000 clientes**.

Los restaurantes se quejan de los **no-shows**: clientes que reservan y no se presentan ni cancelan. Hoy son el **12 % de las reservas** y, en fines de semana, hasta el 20 %. Cada mesa vacía es dinero perdido para el restaurante y un motivo para que deje de pagar la suscripción de MesaLista.

La dirección de MesaLista te contrata como **consultor/a** para diseñar un **sistema autónomo** que:

1. **Prediga cada noche** qué reservas del día siguiente tienen riesgo de no-show.
2. **Actúe automáticamente**: envía un **recordatorio personalizado** a las reservas de riesgo y pide confirmación.
3. **Informe al restaurante** en un **panel (dashboard)** con sus reservas, el riesgo de cada una y una recomendación (por ejemplo, pedir confirmación o aceptar una reserva extra).
4. **Permita consultar el riesgo de una reserva nueva** en el momento (una API que la app llama al crear la reserva).
5. Funcione **sin intervención manual**, con controles de calidad, logs y monitorización, y **desplegado en la nube**.

### Fuentes de datos

| Fuente | Información | Frecuencia |
|---|---|---|
| App de reservas (base de datos) | Reservas: fecha y hora, nº de comensales, canal (app/web/teléfono), antelación, estado final (asistió / no-show / cancelada) | Cada reserva, en el momento |
| CRM de clientes | Identificador, fecha de alta, nº de reservas previas, nº de no-shows previos, email y teléfono | Diaria |
| Restaurantes | Zona, tipo de cocina, capacidad, si exige tarjeta en garantía | Cambia poco |
| Notificaciones | Recordatorios enviados y si el cliente confirmó | Cada envío |
| API abierta de calendario y meteorología | Festivos, lluvia y temperatura prevista | Diaria |

### Restricciones de la dirección

- Los **datos personales** de los clientes (nombre, email, teléfono) **no pueden salir** de MesaLista ni aparecer en logs ni en el repositorio.
- El sistema **no cancela reservas por su cuenta**: recomienda; decide el restaurante.

### Glosario (por si lo necesitas)

- **No-show:** reserva a la que el cliente no acude y que no canceló.
- **CRM** (*Customer Relationship Management*): sistema donde la empresa guarda los datos de sus clientes (identificación, contacto, historial) y su relación con ellos.

## Pregunta 1 — Negocio y KPIs (1,5 puntos)

a) ¿Qué **problema de negocio** resuelve el sistema y **para quién** (el restaurante y MesaLista)? Usa las cifras del caso. *(1)*

**Respuesta a):**

-> El 12 % de las reservas son no-shows (hasta el 20 % en fines de semana). Es un desajuste entre las mesas reservadas y las que realmente se ocupan, y hoy solo se conoce cuando ya ha pasado.

~> **Restaurante:** cada mesa vacía es dinero perdido. Con el sistema pasa de reaccionar a anticiparse: se recuerda y se pide confirmación a las reservas de riesgo, y el panel le recomienda qué hacer (pedir confirmación o aceptar una reserva extra).

~> **MesaLista:** los 600 restaurantes tienen un motivo menos para dejar de pagar la suscripción, que es su ingreso recurrente.

=> El sistema convierte el dato de las reservas en una acción automática (el recordatorio) y en una recomendación; la decisión final sigue siendo del restaurante.

b) Define **dos KPIs** para saber si el sistema funciona: **nombre**, **fórmula** y si tiene que **subir o bajar**. *(0,5)*

> *Ejemplo (otro caso, una tienda online):* **Tasa de devolución** = pedidos devueltos / pedidos entregados, cada mes. Objetivo: que baje.

**Respuesta b):**

| KPI | Fórmula | Objetivo |
|---|---|---|
| Tasa de no-show | no-shows / reservas con resultado final (asistió + no-show), por semana y por restaurante | **Baja** (hoy 12 %; 20 % en fin de semana) |
| Tasa de confirmación tras recordatorio | reservas confirmadas / recordatorios enviados, por semana | **Sube** |

\>> Los dos se calculan solos desde Gold y la tabla `RECORDATORIO`; nadie los rellena a mano.

## Pregunta 2 — Datos de clientes y su flujo (1,5 puntos)

a) ¿Qué **datos de los clientes** necesita el modelo y cuáles **no necesita**? Justifica cada caso (principio de **minimización**). *(0,5)*

**Respuesta a):**

**Necesita:**
- `cliente_id` pseudonimizado (`HMAC(identificador, clave)`, con la clave en una variable de entorno): permite cruzar el historial sin saber quién es.
- Nº de reservas previas y nº de no-shows previos: el comportamiento pasado es la mejor señal.
- Antigüedad en días (generalización de la fecha de alta): distingue cliente nuevo de habitual.

**No necesita:**
- Nombre, email y teléfono: no predicen nada y son datos personales. Solo los usa el envío del recordatorio, dentro de MesaLista.
- Fecha de alta exacta: basta la antigüedad.

=> Minimización: se ingiere solo lo necesario para predecir.

b) Describe el **recorrido del dato de un cliente**, desde que hace la reserva hasta que su resultado (si acudió o no) vuelve al sistema para reentrenar el modelo. *(0,5)*

> *Ejemplo de formato (otro caso, una tienda online):* 1. El cliente hace un pedido → se guarda en la base de datos. 2. Por la noche, el job lee los pedidos del día… 3. … 4. … 5. Si el cliente devuelve el pedido, ese dato vuelve como etiqueta para el siguiente entrenamiento.

**Respuesta b):**

1. El cliente reserva (app, web o teléfono) → se guarda en la base de datos de la app de reservas.
2. A las 02:00 el job lee las reservas y el CRM, pseudonimiza `cliente_id` y no copia nombre, email ni teléfono → copia en **Bronze**.
3. El contrato de entrada y el gate de calidad validan lo guardado en Bronze → lo válido pasa a **Silver**; lo rechazado va a cuarentena con su motivo.
4. Se calculan las features en **Gold** y el modelo puntúa las reservas de mañana → tabla `PREDICCION` (con `version_modelo`).
5. Si supera el umbral se envía el recordatorio → tabla `RECORDATORIO`; si el cliente confirma, queda registrado en Notificaciones.
6. Tras la reserva, la app guarda el estado final (asistió / no-show). La ingesta de la noche siguiente lo trae y es la etiqueta del siguiente entrenamiento.

c) ¿Dónde **nunca** deben aparecer los **datos personales** y los **secretos** (contraseñas, claves de API), y cómo lo garantizas? Indica al menos **tres sitios** del sistema y el **mecanismo concreto** para cada uno. *(0,5)*

**Respuesta c):**

| Sitio | Mecanismo |
|---|---|
| Logs (`run.log` y log de la API) | Se registra `request_id`, `reserva_id`, `latency_ms` y `error_type`, nunca email, teléfono, tokens ni claves. Un test de pytest falla si el log contiene un patrón de email o teléfono. |
| Repositorio de GitHub | Secretos en variables de entorno; `.env` en `.gitignore` y solo se sube `.env.example`. Datos de ejemplo sintéticos. Un secreto que llegó a git está comprometido: se rota. |
| Bronze, Silver y Gold | La pseudonimización se hace en la ingesta: email y teléfono no se copian a ninguna capa. |
| Proveedor de IA externo (`AIClient`) | El prompt solo lleva datos no personales (hora, restaurante, nivel de riesgo). Mock por defecto; real solo con `AI_PROVIDER=real`. |
| Dashboard del restaurante | Muestra la reserva y su riesgo, no el historial del cliente en otros restaurantes. |

## Pregunta 3 — Diseño del pipeline de datos (4 puntos)

a) Dibuja el **diagrama del sistema**. Debe incluir, como mínimo: *(3)*

- Fuentes de datos.
- Ingesta y almacenamiento de los datos en bruto (*raw*).
- Validación con **contrato de entrada** y **gate de calidad**, y qué pasa con los registros rechazados.
- Cálculo de *features*.
- Modelo de scikit-learn: **entrenamiento** e **inferencia**.
- Almacenamiento de resultados (predicciones y recordatorios enviados).
- **API** propia (`/health` y un endpoint de predicción) y **dashboard** para el restaurante.
- **Orquestación** (qué lanza el proceso y cuándo) y **logs y métricas**.

Cómo hacerlo:
- En cada caja escribe **qué hace**, no sólo su nombre (por ejemplo: *"Validación: comprueba columnas y tipos; si falla más del X %, para"*).
- Pon a cada flecha una etiqueta con el dato que pasa.
- Marca qué se ejecuta **cada noche (por lotes)** y qué **bajo demanda** (por ejemplo, en dos recuadros).
- Usa los nombres del caso: un diagrama genérico puntúa menos. **No sirven dos cajas y dos líneas.**

> *Ejemplo del nivel de detalle esperado (otro caso, sólo el principio de la cadena):*
> `[API de pedidos] --pedidos del día--> [Ingesta: descarga y guarda en raw/fecha] --> [Validación: contrato + gate 5 %] --filas válidas--> [Features…]`

**Respuesta a):**

```mermaid
flowchart TB
  subgraph FUENTES["1 · Fuentes de MesaLista"]
    F1["App de reservas (BD)<br/>reservas y estado final"]
    F2["CRM de clientes<br/>reservas y no-shows previos, contacto"]
    F3["Restaurantes<br/>zona, cocina, capacidad, tarjeta"]
    F4["Notificaciones<br/>recordatorios y confirmaciones"]
    F5["API de calendario y meteorología<br/>festivos, lluvia, temperatura"]
  end

  subgraph NOCHE["POR LOTES · cada noche · cron 02:00 lanza run_pipeline.sh"]
    I1["Ingesta (batch · transforma)<br/>extrae lo del día, pseudonimiza cliente_id<br/>y no copia nombre, email ni teléfono"]
    B1[("Bronze / raw (almacena)<br/>copia inmutable de lo extraído<br/>raw/fecha, en Parquet")]
    C1{"Contrato de entrada (control)<br/>comprueba columnas y tipos<br/>si falla: exit 2 y no sigue"}
    T1["Transformación (transforma)<br/>tipos, nulos, fechas y duplicados<br/>función pura con pandas"]
    G1{"Gate de calidad (control)<br/>error_rate = inválidas / leídas<br/>si supera el 5 %: exit 1, no publica"}
    Q1[("Cuarentena (almacena)<br/>filas rechazadas + motivo")]
    RP["Reprocesamiento<br/>se corrige y se relanza la fecha<br/>sin duplicar"]
    S1[("Silver (almacena)<br/>datos limpios y sin duplicados<br/>sobrescribe la partición del día")]
    FE["Cálculo de features (transforma)<br/>antelación, canal, comensales,<br/>tasa de no-show previa, festivo, lluvia"]
    G2[("Gold (almacena)<br/>reservas con features<br/>y dimensiones")]
    TR["Entrenamiento (lógica · semanal)<br/>scikit-learn Pipeline<br/>split temporal y baseline"]
    M1[("Modelo versionado (almacena)<br/>model_vN.joblib + metrics.json")]
    INF["Inferencia nocturna (lógica)<br/>probabilidad de no-show<br/>de las reservas de mañana"]
    DEC["Motor de decisión (lógica)<br/>umbrales 0,3 y 0,6<br/>recomienda, nunca cancela"]
    REM["Envío de recordatorio (lógica)<br/>texto con AIClient mock o real<br/>no reenvía si ya existe"]
    R1[("Resultados (almacena)<br/>PREDICCION y RECORDATORIO<br/>con version_modelo")]
  end

  subgraph DEMANDA["BAJO DEMANDA · en el momento"]
    API["API propia (FastAPI)<br/>/health: ok o degraded<br/>/predict: riesgo de una reserva nueva"]
    DASH["Dashboard del restaurante (Streamlit)<br/>reservas, riesgo y recomendación"]
    U1(["Restaurante<br/>consume y decide"])
    U2(["App de reservas<br/>consulta al crear la reserva"])
    U3(["Cliente<br/>recibe el recordatorio y confirma"])
  end

  subgraph CTRL["Control: orquestación, logs y métricas"]
    OR["Orquestador<br/>cron + wrapper .sh<br/>cada paso solo arranca si el anterior da exit 0"]
    MO["Monitorización<br/>run.log, metrics.json y /health<br/>avisa al equipo por Slack o email"]
    CI["CI (GitHub Actions)<br/>pytest en cada push, IA en mock"]
    DP["Despliegue (Render)<br/>build, start, /health 200,<br/>smoke test y rollback"]
  end

  F1 -->|"reservas del día y estado final"| I1
  F2 -->|"historial del cliente"| I1
  F3 -->|"datos del restaurante"| I1
  F4 -->|"recordatorios y confirmaciones"| I1
  F5 -->|"festivos y previsión"| I1
  I1 -->|"datos del día, sin contacto"| B1
  B1 -->|"ficheros en bruto"| C1
  C1 -->|"OK: columnas y tipos correctos"| T1
  T1 -->|"filas tipadas e informe"| G1
  G1 -->|"filas válidas"| S1
  G1 -.->|"filas inválidas + motivo"| Q1
  Q1 -.->|"corrección"| RP
  RP -.->|"vuelve a validar"| T1
  S1 -->|"datos limpios"| FE
  FE -->|"tabla de features"| G2
  G2 -->|"histórico con etiqueta"| TR
  TR -->|"modelo y métricas"| M1
  M1 -->|"modelo cargado"| INF
  G2 -->|"reservas de mañana"| INF
  INF -->|"probabilidades"| DEC
  DEC -->|"reservas de riesgo"| REM
  DEC -->|"p, nivel y recomendación"| R1
  F2 -->|"email o teléfono, solo para enviar"| REM
  REM -->|"recordatorios enviados"| R1
  REM -->|"mensaje"| U3
  R1 -->|"predicciones y recordatorios"| API
  M1 -->|"modelo cargado al arrancar"| API
  G2 -->|"features del cliente y del restaurante"| API
  API -->|"JSON con riesgo y estado"| DASH
  DASH -->|"reservas, riesgo y recomendación"| U1
  U2 -->|"POST /predict: datos de la reserva"| API
  API -->|"p y nivel de riesgo"| U2
  U3 -.->|"confirmación"| F4
  U1 -.->|"asistió o no-show: etiqueta"| F1

  OR -.->|"lanza a las 02:00"| I1
  OR -.->|"si exit 0, siguiente paso"| T1
  OR -.->|"si exit 0, siguiente paso"| FE
  OR -.->|"si exit 0, siguiente paso"| INF
  OR -.->|"reentreno semanal"| TR
  C1 -.->|"exit 2 + aviso"| MO
  G1 -.->|"exit 1 + error_rate"| MO
  INF -.->|"filas puntuadas"| MO
  API -.->|"salud, latencia y errores"| MO
  CI -.->|"tests en verde"| DP
  DP -.->|"smoke test"| API
```

Flechas continuas: datos. Discontinuas: control, errores y feedback.

**Qué es cada cosa**
- **Por lotes (cada noche):** ingesta, Bronze, contrato, transformación, gate, cuarentena, Silver, features, Gold, inferencia, motor de decisión, envío y resultados. El entrenamiento es semanal.
- **Bajo demanda:** API propia y dashboard. **Streaming:** ninguno, porque el recordatorio se decide una vez al día para el día siguiente.
- **Almacenan:** Bronze, cuarentena, Silver, Gold, modelo versionado y resultados.
- **Transforman:** ingesta (pseudonimiza), transformación y cálculo de features.
- **Lógica de negocio:** entrenamiento, inferencia, motor de decisión y envío de recordatorio.
- **Controlan:** contrato de entrada, gate de calidad, orquestador, monitorización, CI y despliegue.
- **Consumen:** restaurante, app de reservas y cliente.

**Los tres flujos**
- **Datos:** fuentes → ingesta → Bronze → contrato → transformación y gate → Silver → features → Gold → modelo → resultados → API y dashboard.
- **Control:** cron lanza `run_pipeline.sh`; contrato (`exit 2`) y gate (`exit 1`) paran la cadena; lo rechazado va a cuarentena y se reprocesa; `run.log` y `metrics.json` alimentan la monitorización, que avisa.
- **Negocio:** reserva → probabilidad de no-show → umbral → recordatorio y recomendación → decide el restaurante → baja la tasa de no-show.

**ETL frente a ELT:** ELT. Se carga el original en Bronze y se transforma después, así se puede reprocesar sin volver al origen. La única transformación previa es la de privacidad (pseudonimizar y no copiar el contacto), porque los datos personales no pueden salir de MesaLista.

b) Haz una tabla con **cada componente** del diagrama: qué hace y si se ejecuta por lotes o bajo demanda. Usa los mismos nombres que en el diagrama. *(1)*

**Respuesta b):**

Completa la tabla con todos los componentes de tu diagrama (añade las filas que necesites).

| Componente | Qué hace | Lotes / bajo demanda |
|---|---|---|
| *Ejemplo:* Ingesta | *Lee los datos de las fuentes y los guarda sin modificar en raw* | *Lotes (cada noche)* |
| Fuentes de MesaLista | Origen de los datos: app de reservas, CRM de clientes, restaurantes, notificaciones y API de calendario y meteorología | Se leen por lotes (cada noche) |
| Ingesta | Extrae lo del día de las 5 fuentes, pseudonimiza `cliente_id` y no copia nombre, email ni teléfono | Lotes (cada noche, 02:00) |
| Bronze / raw | Guarda la copia inmutable de lo extraído en `raw/fecha`; permite reprocesar | Lotes (cada noche) |
| Contrato de entrada | Comprueba columnas y tipos; si falla, `exit 2`, no sigue y avisa | Lotes (cada noche) |
| Transformación | Tipa columnas, trata nulos y fechas y quita duplicados (función pura) | Lotes (cada noche) |
| Gate de calidad | Calcula `error_rate`; si supera el 5 %, `exit 1` y no publica | Lotes (cada noche) |
| Cuarentena | Guarda las filas rechazadas con su motivo | Lotes (cada noche) |
| Reprocesamiento | Tras corregir, relanza esa fecha sin duplicar | Lotes (cuando hay rechazos) |
| Silver | Guarda los datos limpios; sobrescribe la partición del día | Lotes (cada noche) |
| Cálculo de features | Calcula antelación, canal, comensales, tasa de no-show previa, festivo y lluvia | Lotes (cada noche) |
| Gold | Guarda las reservas con sus features y las dimensiones | Lotes (cada noche) |
| Entrenamiento | Entrena el modelo de scikit-learn con el histórico y lo compara con la baseline | Lotes (semanal) |
| Modelo versionado | Guarda `model_vN.joblib` y sus métricas | Lotes (semanal) |
| Inferencia nocturna | Calcula la probabilidad de no-show de las reservas de mañana | Lotes (cada noche) |
| Motor de decisión | Aplica los umbrales y genera la recomendación; nunca cancela | Lotes (cada noche) |
| Envío de recordatorio | Redacta el texto con `AIClient` y lo envía; no reenvía si ya existe | Lotes (cada noche) |
| Resultados | Guarda `PREDICCION` y `RECORDATORIO` con `version_modelo` | Lotes (cada noche) |
| API propia | `/health` (ok o degraded) y `/predict` (riesgo de una reserva nueva, con el modelo cargado y las features de Gold) | Bajo demanda |
| Dashboard del restaurante | Muestra reservas, riesgo y recomendación | Bajo demanda |
| Orquestador | cron lanza `run_pipeline.sh`, que encadena los pasos con `&&` | Lotes (cada noche) |
| Monitorización | Lee `run.log`, `metrics.json` y `/health` y avisa al equipo | Ambos |
| CI | Ejecuta pytest en cada push con la IA en mock | Bajo demanda (en cada push) |
| Despliegue | Render: build, start, `/health` 200, smoke test y rollback | Bajo demanda (en cada versión) |

## Pregunta 4 — Modelo de predicción (1,5 puntos)

a) Define la **variable objetivo** (*target*), indicando cuándo vale 1 y cuándo 0, y al menos **cuatro *features***. Sólo valen features que se **conocen en el momento de predecir** (si no, hay **fuga de información**). *(0,5)*

> *Ejemplo (otro caso, una tienda online):* target `devuelto` (1 = devuelto en 30 días, 0 = no); features: precio, categoría, devoluciones previas del cliente, método de pago.

**Respuesta a):**

- **Target `no_show`:** 1 = el cliente no acudió y no canceló; 0 = asistió. Las reservas canceladas se excluyen del entrenamiento, porque cancelar avisando no es un no-show.
- **Features (todas conocidas al predecir):**
  - De la reserva: antelación en días, canal, nº de comensales, hora y día de la semana.
  - Del cliente: nº de reservas previas, tasa de no-shows previos y antigüedad, contando solo lo ocurrido antes de la reserva.
  - Del restaurante: si exige tarjeta en garantía, zona y tipo de cocina.
  - Del contexto: festivo y lluvia prevista.
- **No valen (fuga de información):** el estado final de la reserva y la confirmación posterior al recordatorio.

b) Elige **modelo** de scikit-learn, **baseline**, **métrica** y cómo separas **entrenamiento y test**. Justifícalo. *(0,5)*

- **Baseline:** una regla sencilla, sin machine learning, con la que comparar el modelo.
- **Pistas:** sólo el 12 % de los casos son positivos, y los datos están ordenados en el tiempo.

**Respuesta b):**

- **Modelo:** regresión logística de scikit-learn con `class_weight="balanced"`, dentro de un `Pipeline` con el preprocesado. Da una probabilidad, se explica bien al restaurante y se reentrena rápido.
- **Baseline:** regla sin machine learning: «riesgo si el cliente tiene algún no-show previo». El modelo solo pasa a producción si la mejora.
- **Métrica:** PR-AUC y recall a una precisión fija. La accuracy no sirve: con un 12 % de positivos, decir «nadie falta» ya acierta el 88 %.
- **Entrenamiento y test:** separación temporal. Se entrena con los meses antiguos y se prueba con los más recientes; nunca aleatoria, porque el modelo vería el futuro.

c) ¿**Cuándo** se entrena el modelo y cuándo se predice? ¿Cómo convierte el sistema la probabilidad en una **acción**? Define umbrales y respeta las restricciones del caso (el sistema recomienda, pero **no cancela reservas**; decide el restaurante). *(0,5)*

> *Ejemplo de formato:* p ≥ 0,7 → acción X; entre 0,4 y 0,7 → acción Y; p < 0,4 → nada.

**Respuesta c):**

- **Se entrena** cada semana, por lotes, con el histórico de Gold; el modelo se guarda con joblib y su versión.
- **Se predice** cada noche para las reservas de mañana (por lotes) y en el momento con `/predict` al crear una reserva (bajo demanda).

| Probabilidad | Acción | Decide |
|---|---|---|
| p ≥ 0,6 | Recordatorio personalizado con petición de confirmación; el panel recomienda confirmar o aceptar una reserva extra | Envío automático; la recomendación la decide el restaurante |
| 0,3 ≤ p < 0,6 | Recordatorio estándar | Automático |
| p < 0,3 | Nada | — |

- El sistema nunca cancela: una reserva de riesgo sin confirmar aparece marcada en el panel y decide el restaurante.
- Cada predicción se guarda con `version_modelo` y fecha, y el resultado real vuelve como etiqueta para reentrenar.
- Los umbrales son un supuesto de partida y se ajustan con los datos de validación.

## Pregunta 5 — Automatización, despliegue y operación (1,5 puntos)

a) **Automatización:** ¿qué lanza el job cada noche, y qué pasa con los pasos siguientes y con el equipo si un paso falla? ¿Cómo garantizas la **idempotencia** (que ejecutarlo dos veces no haga que se envíen **dos recordatorios** al mismo cliente)? *(0,5)*

**Respuesta a):**

- **Qué lo lanza:** cron a las 02:00 (`0 2 * * *`) ejecuta el wrapper `run_pipeline.sh`, que encadena los pasos con `&&`: ingesta → contrato → transformación → gate → features → inferencia → recordatorios.
- **Si un paso falla:** los siguientes no arrancan, porque cada uno solo empieza si el anterior sale con `exit 0`. Con `exit 2` (contrato roto) o `exit 1` (gate de calidad) no se publica nada y no se envían recordatorios. El fallo queda en `run.log` y `metrics.json`, la monitorización avisa al equipo y el panel sigue mostrando lo del día anterior.
- **Reintentos:** solo los fallos transitorios (timeout, 5xx), pocos y con backoff.
- **Idempotencia:** el job sobrescribe la partición del día, así que relanzarlo no duplica filas. Cada recordatorio tiene la clave `reserva_id + fecha` y antes de enviar se consulta `RECORDATORIO`: si ya existe, no se reenvía.

b) **Despliegue:** enumera, en orden, los pasos desde `git push` hasta que la nueva versión de la API está en producción. ¿Qué haces si falla? *(0,5)*

**Respuesta b):**

1. `git push`.
2. GitHub Actions ejecuta pytest (con la IA en mock, sin red ni claves). Sin CI en verde no se despliega.
3. Se etiqueta la versión.
4. Render clona el repositorio, hace el build y arranca el servicio con los secretos como variables de entorno.
5. Render espera a que `/health` responda 200.
6. Smoke test: una llamada real a `/health` y otra a `/predict`.

=> Si fallan los tests, no se despliega. Si falla el health check o el smoke test, se hace rollback a la versión anterior y se avisa al equipo; el arreglo va después en un commit nuevo.

c) **Operación:** ¿qué **métricas y logs** revisarías cada día (al menos tres concretas)? ¿Qué haría el sistema si la **API de calendario y meteorología** no responde: parar todo o seguir con lo que tiene, y cómo avisa? *(0,5)*

**Respuesta c):**

- **Cada día reviso:**
  1. `metrics.json`: `rows_in`, `rows_out` y `error_rate` del job.
  2. `run.log`: los WARNING y ERROR y el código de salida de la noche.
  3. Log de la API: `latency_ms` y nº de errores 5xx (400 es WARNING; 502, 503 y 504 son ERROR).
  4. Negocio: reservas puntuadas y recordatorios enviados frente a las reservas de mañana.
- **Si la API de calendario y meteorología no responde:** el sistema no para. Reintenta con backoff y, si sigue caída, usa la última copia válida y predice sin esas features, porque mejoran la predicción pero no son imprescindibles.
- **Cómo avisa:** `/health` pasa a `degraded`, queda un WARNING en `run.log` y llega un aviso al equipo. El panel indica que la predicción se hizo con datos incompletos.

---
