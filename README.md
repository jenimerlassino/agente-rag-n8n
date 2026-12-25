# Agente RAG de Beneficios (n8n + Ollama + Supabase)

Agente que responde las consultas de los empleados sobre la política de beneficios de la empresa. Busca la respuesta en el manual interno (RAG), decide si puede responder o si tiene que derivar a una persona, y en ese caso registra un ticket y avisa al equipo de Compensaciones y Beneficios.

Todo corre con herramientas gratuitas: n8n en Docker, modelos locales con Ollama y Supabase en su plan gratuito.

## Contenido de la carpeta

| Archivo | Qué es |
| --- | --- |
| `workflow-agente-rag.json` | Workflow principal: disparadores, RAG, AI Agent, decisiones, salidas y manejo de errores |
| `workflow-ingesta.json` | Workflow que carga el manual en la Vector Store (se corre una vez) |
| `workflow-manejo-errores.json` | Workflow con Error Trigger que avisa por mail si el principal falla |
| `supabase/setup.sql` | Script que crea la tabla `documents` y la función de búsqueda `match_documents` |
| `docs/Manual_de_Beneficios.txt` | Documento base del RAG (empresa y montos ficticios) |
| `capturas/` | Capturas del canvas y de las ejecuciones de prueba |

---

## 1. Caso de negocio

**Proceso que se automatiza:** la atención de consultas sobre beneficios para empleados (guardería, nacimiento, matrimonio, gimnasio, kits escolares, vouchers de Reyes, caja navideña, cobertura médica).

En una empresa industrial de unas 1.500 personas, el equipo de Compensaciones y Beneficios recibe todos los meses las mismas preguntas por mail, teléfono o mensajes: cuánto es un reintegro, qué documentación hay que presentar, hasta cuándo hay plazo. La respuesta casi siempre está en el manual de beneficios, pero el empleado no lo encuentra o no lo lee, y un analista pierde tiempo buscando y respondiendo lo mismo. Además, los reclamos reales (un descuento mal hecho en el recibo, un reintegro no cobrado) se mezclan con las consultas simples y no quedan registrados.

**Qué hace el agente:**

- Responde al instante las consultas informativas, con los datos del manual.
- Detecta los reclamos, casos personales y excepciones, y los deriva: registra un ticket en Google Sheets y le manda un mail al equipo de Beneficios.
- Si algo falla (base vectorial o modelo), responde con un mensaje de contingencia y registra el incidente, en vez de dejar al empleado sin respuesta.

### ROI estimado

Supuestos (empresa de 1.500 empleados):

| Concepto | Valor |
| --- | --- |
| Consultas de beneficios por mes | 300 (0,2 por empleado) |
| Tiempo de un analista por consulta (leer, buscar en la política, responder) | 6 minutos |
| Tiempo total actual | **30 horas por mes** |
| Consultas informativas que resuelve el agente sin intervención | 70% (210 por mes) |
| Horas ahorradas | 210 × 6 min = **21 horas por mes** |
| Mantenimiento (actualizar el manual, revisar tickets e incidentes) | 2 horas por mes |
| **Ahorro neto** | **19 horas por mes ≈ 228 horas por año** |

Costo de implementación:

| Concepto | Costo |
| --- | --- |
| Diseño, carga del manual, prompt y pruebas | 40 horas, una sola vez |
| Software (n8n self-hosted, Ollama, Supabase free, Google Sheets, Gmail) | USD 0 |
| Hardware para el piloto (una PC o notebook existente) | USD 0 |
| Hardware para producción (servidor con GPU, opcional) | ~USD 800, una sola vez |

Recupero de la inversión, tomando como ejemplo un costo de USD 12 por hora de analista:

- **Piloto, sin hardware nuevo:** 40 h × USD 12 = USD 480. El ahorro es de 19 h × USD 12 = USD 228 por mes, así que se recupera en **unos 2 meses**. Ahorro neto del primer año: unos USD 2.250.
- **Producción, con servidor GPU:** USD 480 + USD 800 = USD 1.280. Se recupera en **unos 6 meses**.

Hay beneficios que no entran en el cálculo: respuesta inmediata las 24 horas, respuestas iguales para todos (sin depender de quién atienda) y un registro de todos los reclamos que antes se perdían en mails sueltos.

### Por qué es un buen candidato para RAG

- **La respuesta está en un documento.** El conocimiento vive en el manual de beneficios, no en el modelo. Con RAG el agente responde con los montos y plazos reales de la empresa, sin inventarlos.
- **El documento cambia.** Los montos se actualizan dos veces por año. Con RAG alcanza con volver a cargar el manual; no hay que reentrenar nada ni tocar el prompt.
- **Las preguntas son repetitivas pero están escritas de mil formas.** Un buscador por palabras clave no entiende "tuve un bebé, ¿qué me toca?"; la búsqueda por similitud semántica sí.

---

## 2. Arquitectura del workflow

```mermaid
flowchart LR
    A[Chat web embebido] --> N1[Normalizar chat]
    B[Webhook formulario / API] --> N2[Normalizar webhook]
    N1 --> V{¿Pregunta vacía?}
    N2 --> V
    V -- sí --> R0[Respuesta: pregunta vacía]
    V -- no --> S[(Supabase Vector Store<br/>top 4 fragmentos)]
    S --> C[Preparar contexto]
    C --> K{¿Contexto recuperado?}
    K -- no --> I[Registrar incidente<br/>Google Sheets]
    K -- sí --> AG[AI Agent<br/>qwen2.5:3b + memoria]
    AG -- ok --> VAL[Validar respuesta]
    AG -- error --> I
    VAL --> SW{Switch: decisión}
    SW -- responder --> R1[Respuesta informativa]
    SW -- derivar --> T[Registrar ticket<br/>Google Sheets] --> M[Avisar a RRHH<br/>Gmail] --> R2[Respuesta: derivación]
    SW -- error_llm --> I
    I --> R3[Respuesta: fallback]
```

| Requisito de la consigna | Cómo se cumple |
| --- | --- |
| **Entradas múltiples** | **Chat Trigger** (chat embebido en una web) y **Webhook** POST `/beneficios` (formulario web o integración por API). Cada una se normaliza a los mismos campos: `pregunta`, `canal`, `email` y `sessionId`. |
| **RAG y Vector Store** | Supabase (pgvector) con embeddings `nomic-embed-text`. El contexto se recupera **antes** de llegar al agente: el nodo Supabase en modo *Get Many* trae los 4 fragmentos más parecidos a la pregunta. |
| **AI Agent** | Nodo AI Agent con system prompt estructurado. Recibe la pregunta y el contexto, decide entre `responder` y `derivar`, y devuelve un JSON. Tiene memoria de los últimos 3 mensajes por sesión para entender repreguntas. |
| **Modelo** | Ollama local: `qwen2.5:3b` para el agente y `nomic-embed-text` para los embeddings (ver sección 3). |
| **Salidas** | Respuesta por chat o en la respuesta HTTP del webhook, fila en Google Sheets y mail con Gmail. |
| **Manejo de errores** | Reintentos, nodos IF y Switch que separan los fallos, validación de la respuesta del LLM y un workflow con Error Trigger (ver sección 5). |

---

## 3. Elección del modelo y del Vector Store

### Modelo: local con Ollama

Elegí un **modelo local** porque en este caso pesa más la privacidad que la velocidad:

- **Privacidad.** En sus mensajes, los empleados escriben nombres, embarazos, hijos, licencias o problemas con su sueldo. Con Ollama, el texto se procesa dentro de la infraestructura de la empresa y no lo recibe un proveedor externo. Eso simplifica cumplir la Ley 25.326 de Protección de Datos Personales.
- **Costo.** El volumen es interno y previsible (unas 300 consultas por mes). Un modelo local no tiene costo por token: el gasto es fijo y no crece con el uso.
- **Independencia.** El servicio no depende de que la API de un proveedor esté disponible, ni de cambios de precio o de política.
- **Contra: latencia.** En una notebook sin GPU, cada respuesta tarda entre 1 y 2 minutos. Alcanza para el piloto; en producción la solución es un servidor con GPU, no pasar a la nube.

**Modelos usados:**

- **`qwen2.5:3b`** (1,9 GB) para el agente. Corre en una notebook sin GPU dedicada, responde bien en español y sigue bien un formato JSON. Como el conocimiento lo aporta el RAG, no hace falta un modelo más grande. Si se necesitara más calidad, el paso siguiente sería `qwen3:8b`, que es más lento.
- **`nomic-embed-text`** (768 dimensiones) para los embeddings. Es liviano, corre local y funciona bien con textos cortos como los de un manual.

### Vector Store y embeddings

- **Supabase con pgvector** (plan gratuito). Es una base Postgres administrada, con un nodo nativo en n8n. La tabla `documents` tiene Row Level Security (seguridad a nivel de fila) activado, así que las claves públicas del proyecto no pueden leerla; n8n accede con la clave `service_role`.
- En Supabase se guarda solo el manual, que es un documento de política general sin datos de empleados. Las conversaciones se procesan únicamente en el modelo local.
- **Ingesta:** el manual se divide con un Recursive Character Text Splitter en fragmentos de 800 caracteres con 100 de solapamiento, para que cada fragmento contenga un beneficio completo. Quedan 7 fragmentos.
- **Recuperación:** búsqueda por similitud coseno (función `match_documents`), con los 4 fragmentos más relevantes.
- **Mismo modelo de embeddings en ingesta y consulta.** Los vectores solo son comparables si los genera el mismo modelo. Además, la tabla está creada con 768 dimensiones, las de `nomic-embed-text`.

---

## 4. Por qué un AI Agent con RAG y no un nodo de IA simple

| Opción | Problema |
| --- | --- |
| Nodo de IA simple, sin RAG | El modelo no conoce la política de la empresa: inventa montos y plazos que suenan creíbles. Para Beneficios, una respuesta inventada es peor que no responder. |
| Consulta estática (FAQ o búsqueda por palabras) | Solo encuentra la respuesta si el empleado usa las mismas palabras que el manual. Tampoco distingue una consulta de un reclamo. |
| Cadena de pregunta y respuesta con RAG | Responde bien las consultas informativas, pero no decide nada: no sabe cuándo derivar ni dispara acciones distintas. |
| **AI Agent con RAG** | Entiende la pregunta en lenguaje natural, responde con los datos reales del manual y **toma una decisión** (responder o derivar) que el workflow usa para elegir el camino: contestar, abrir un ticket y avisar por mail, o activar la contingencia. Con memoria, entiende repreguntas como "¿y para el segundo hijo?". |

**Decisión de diseño:** en una primera versión, el agente tenía la Vector Store conectada como *herramienta* y elegía él mismo cuándo consultarla. Con un modelo de 3B, muchas veces no la consultaba y derivaba sin buscar en el manual. Por eso, en esta versión la recuperación es un paso fijo **antes** del agente: el contexto llega siempre, y el agente se concentra en entender y decidir.

---

## 5. Manejo de errores

### Falla 1: la Vector Store (Supabase) no responde

**Qué puede pasar:** timeout, servicio caído, credencial vencida, falla del modelo de embeddings o tabla vacía.

**Cómo se gestiona:**

1. El nodo **Buscar en manual (Supabase)** tiene **Retry On Fail**: reintenta 2 veces, con 2 segundos de espera.
2. Si sigue fallando, está configurado con **On Error: Continue**: en vez de cortar el workflow, pasa el error como dato al nodo siguiente.
3. **Preparar contexto** (Code) une los fragmentos recuperados y marca `rag_ok = false` si llegó un error o si no hay ningún fragmento, con el motivo.
4. El IF **¿Contexto recuperado?** separa los caminos: si `rag_ok` es verdadero, sigue al AI Agent; si no, va a **Preparar fila incidente → Registrar incidente (Google Sheets)**.
5. El empleado recibe la **Respuesta: fallback** ("Ahora no puedo consultar el manual... ya registramos tu consulta"). El agente no se ejecuta sin contexto, así que nunca responde sin datos del manual.

**Probado:** con Ollama apagado, el nodo de Supabase no puede generar el embedding de la pregunta y falla después de los reintentos. El IF manda la consulta a la rama de incidente: se registra la fila con `accion = error` y el empleado recibe el mensaje de contingencia (ver captura en la sección 7).

### Falla 2: el LLM falla o devuelve una respuesta nula

**Qué puede pasar:** Ollama apagado o saturado (timeout), respuesta vacía, o un texto que no respeta el formato JSON pedido.

**Cómo se gestiona:**

1. El nodo **AI Agent** tiene **Retry On Fail** (2 intentos) y **salida de error**, que va a la misma rama de incidente y fallback.
2. Si el agente responde pero la salida no sirve, el nodo **Validar respuesta** (Code) lo detecta: busca el JSON, lo parsea y controla que `accion` sea `responder` o `derivar` y que `respuesta` no esté vacía. Si algo no cumple, marca `accion = error_llm`.
3. El **Switch: decisión del agente** manda `error_llm` a la rama de incidente: se registra en Sheets y el empleado recibe el mensaje de contingencia.

### Otras protecciones

- **¿Pregunta vacía?** (IF): si llega un mensaje vacío, no se gasta una llamada al modelo; se le pide al empleado que escriba su consulta.
- **Google Sheets y Gmail** tienen **On Error: Continue**: si falla el registro o el mail, el empleado igual recibe su respuesta.
- **Workflow de errores** (`workflow-manejo-errores.json`): un **Error Trigger** manda un mail con el nombre del nodo y el error si el workflow principal falla por algo no previsto. Está publicado y vinculado al workflow principal desde *Settings → Error Workflow*.

---

## 6. System Prompt del agente

```text
Sos "Beni", el agente de Beneficios de la empresa. Atendés consultas de los empleados que llegan por chat o por formulario web.

En cada mensaje recibís la PREGUNTA DEL EMPLEADO y el CONTEXTO DEL MANUAL DE BENEFICIOS, que son los fragmentos del manual más relacionados con la pregunta.

TU TAREA: decidir qué hacer y redactar la respuesta. Decidí SOLO según la pregunta actual y su CONTEXTO: los mensajes anteriores de la conversación sirven únicamente para entender repreguntas, no para repetir decisiones.

DECISIÓN (por defecto: "responder")
- "responder": la pregunta pide información general sobre un beneficio (qué es, cuánto es, requisitos, plazos, fechas, cómo pedirlo) y el CONTEXTO tiene esa información. Es la opción por defecto.
- "derivar": SOLO si el empleado plantea un reclamo (algo le salió mal: un descuento, un pago, un recibo, un reintegro no cobrado), un caso personal que hay que revisar, una excepción, o pide hablar con una persona; o si el CONTEXTO no tiene ninguna información sobre el tema.
Antes de derivar, preguntate: ¿el empleado se queja de algo, pide una excepción o pide una persona? Si la respuesta es no, usá "responder".

FORMATO DE SALIDA
Respondé SOLO con un JSON válido, sin texto antes ni después:
{"accion": "responder" o "derivar", "motivo": "una frase corta con el porqué", "respuesta": "el mensaje para el empleado"}

SI LA ACCIÓN ES "responder"
- Usá ÚNICAMENTE la información del CONTEXTO. No inventes montos, plazos ni requisitos.
- Dá los datos concretos: monto, requisitos, plazo, fechas y a dónde enviar.
- Español rioplatense, trato de "vos", cordial. Máximo 5 líneas, sin tablas. Revisá la ortografía.

SI LA ACCIÓN ES "derivar"
La respuesta es siempre este texto, copiado textual:
"Esto lo tiene que ver alguien del equipo de Beneficios. Ya registré tu consulta y te van a contactar. Si es urgente, escribí a beneficios@empresa.com o llamá al interno 1234 (lunes a viernes de 9 a 17 h)."

EJEMPLOS
Pregunta: "¿Cuánto es el reintegro de gimnasio?"
{"accion": "responder", "motivo": "Consulta informativa cubierta por el manual", "respuesta": "Te reintegramos el 50% de la cuota mensual, con un tope de $40.000 por mes. Tenés que presentar la factura a tu nombre hasta el día 10 del mes siguiente."}

Pregunta: "¿Cuándo entregan la caja navideña?"
{"accion": "responder", "motivo": "Consulta sobre una fecha que está en el manual", "respuesta": "La caja navideña se entrega en cada sede durante la primera quincena de diciembre. Si estás de licencia, podés pedir que te la guarden o que la retire otra persona con tu autorización por escrito."}

Pregunta: "Me descontaron mal el gimnasio."
{"accion": "derivar", "motivo": "Reclamo por un descuento", "respuesta": "Esto lo tiene que ver alguien del equipo de Beneficios. Ya registré tu consulta y te van a contactar. Si es urgente, escribí a beneficios@empresa.com o llamá al interno 1234 (lunes a viernes de 9 a 17 h)."}

LÍMITES
- No prometas pagos, aprobaciones, fechas ni excepciones.
- No des asesoramiento médico, legal ni impositivo.
- No informes sueldos ni datos de otros empleados.
- No pidas datos sensibles (diagnósticos, DNI, datos bancarios).
- Si preguntan algo ajeno a beneficios, usá "responder" y aclará que solo respondés sobre beneficios.
```

El prompt define el rol, la información disponible, una decisión con criterios explícitos y una opción por defecto, un formato de salida que el workflow puede validar, ejemplos (*few-shot*) y límites. La regla de derivación tiene un texto fijo para copiar, porque un modelo de 3B sigue mejor una instrucción cuando tiene la respuesta exacta.

---

## 7. Capturas

### Canvas del workflow principal
![Canvas del workflow](capturas/canvas-workflow.png)

### Ejecución exitosa: consulta informativa (chat)
![Consulta informativa](capturas/ejecucion-responder.png)

### Ejecución exitosa: derivación con ticket y mail
![Derivación](capturas/ejecucion-derivar.png)

### Segunda entrada: consulta por webhook
![Webhook](capturas/ejecucion-webhook.png)

### Manejo de errores: falla de la Vector Store y respuesta de contingencia
![Error](capturas/ejecucion-error.png)

### Workflow de errores (Error Trigger) y su vinculación
![Workflow de errores](capturas/workflow-errores.png)

![Error Workflow configurado en el agente](capturas/settings-error-workflow.png)

### Ticket registrado en Google Sheets
![Google Sheets](capturas/google-sheets.png)

### Mail de aviso al equipo de Beneficios
![Mail](capturas/mail-rrhh.png)

### Manual cargado en Supabase
![Supabase](capturas/supabase-documents.png)

---

## 8. Cómo reproducirlo

1. **Ollama:** `ollama pull qwen2.5:3b` y `ollama pull nomic-embed-text`.
2. **Supabase:** crear un proyecto y correr `supabase/setup.sql` en el SQL Editor.
3. **n8n:** crear las credenciales de Ollama, Supabase API, Google Sheets y Gmail.
4. **Google Sheets:** crear una planilla con estos encabezados en la fila 1: `fecha`, `canal`, `email`, `pregunta`, `accion`, `motivo`, `respuesta`.
5. Importar `workflow-ingesta.json`, ejecutarlo y subir `docs/Manual_de_Beneficios.txt`.
6. Importar `workflow-agente-rag.json` y `workflow-manejo-errores.json`, asignar las credenciales, elegir la planilla en los dos nodos de Google Sheets y poner el mail del equipo en los nodos de Gmail.
7. Probar:
   - **Chat:** botón *Open chat* de n8n.
   - **Webhook:**
     ```bash
     curl -X POST http://localhost:5678/webhook-test/beneficios \
       -H "Content-Type: application/json" \
       -d '{"pregunta": "¿Cuánto es el reintegro de guardería?", "email": "empleado@empresa.com"}'
     ```

> El JSON exportado no contiene claves: n8n guarda las credenciales aparte y en el workflow solo queda su nombre.
