# Informe de decisiones — MadridRumbo (Project Break 3)

> Grupo 2: Rubén Jiménez Gutiérrez, Guzmán López Barceló, José Manuel Gil Ruiz.

Se ha decidido dividir este documento en dos partes, incluyendo las decisiones relevantes de esta fase del proyecto y a la vez manteniendo las de la anterior, ya que se considera que al tratarse de un proyecto académico este se comprende mejor si se dispone de la imagen completa.

## Decisiones de la fase 3 - MLOps: API, datos y deployment

La fase se trabajó con desarrollo guiado por specs (SDD): requisitos EARS, plan, tareas y validación.

### Arquitectura desplegada

```mermaid
flowchart LR
    F[Front Streamlit<br/>local] -->|HTTPS + api_key| W[Un Web Service Docker en Render<br/>FastAPI + agente LangGraph + RAG/Chroma]
    W --> P[(PostgreSQL gestionado)]
    W --> L[Gemini API<br/>generación y embeddings]
    W --> X[Servicios externos<br/>Google Routes · Nominatim · BiciMAD]
```

### Contrato de la API

- **Públicos:** `GET /health` y `GET /docs`.
- **Protegidos por `api_key`:** `POST /ask`, `POST /approve` y `GET /threads/{thread_id}/messages`. Una clave ausente o incorrecta devuelve 401; si el servicio no tiene `API_KEY` configurada devuelve 503.
- `POST /ask` transmite la pregunta al agente. Si queda un plan HITL pendiente, `POST /approve` lo aprueba o rechaza. Streamlit usa HTTP y no ejecuta ni importa el grafo; la autoaprobación empieza desactivada y no decide automáticamente entre varios planes.
- Operación: límite predeterminado de 30 peticiones/minuto por clave y timeout de `/ask` de 300 s, configurables por entorno. `CORS_ORIGINS` limita orígenes de navegador; no es autenticación. Los logs JSON registran ruta, estado y duración, sin claves ni texto conversacional. `MADRIDRUMBO_GRAFO=falso` permite probar el agente simulado sin llamar al LLM.

### Persistencia y prueba de vida

- PostgreSQL contiene conversaciones y mensajes: `thread_id`, rol (`user` o `assistant`), contenido y orden. La pregunta y la respuesta final se guardan juntas en una transacción; el historial se consulta por `GET /threads/{thread_id}/messages`.
- El checkpoint de LangGraph (`MemorySaver`/`InMemorySaver`) permanece en memoria del proceso. Un reinicio conserva el historial de turnos cerrados, pero pierde un plan HITL pendiente y no reanuda ese estado desde PostgreSQL.
- **Prueba de vida confirmada en producción:** se completó un turno, se redeplegó el Web Service y después el `GET` protegido devolvió de nuevo la pregunta y la respuesta. En este repositorio público se deja el ejemplo `https://<servicio>.onrender.com/health`; el endpoint de historial tiene el formato `https://<servicio>.onrender.com/threads/{thread_id}/messages?api_key=<API_KEY>`. La [guía de despliegue](../docs/guía-despliegue-render.md) documenta el ejemplo.

### Conclusiones de arquitectura y coste

- Streamlit permanece en local; un único Web Service en Render ejecuta FastAPI, el agente y el índice RAG. Se mantienen juntos porque la API invoca el agente dentro del mismo proceso Python: un contenedor reduce componentes, saltos de red y configuración operativa. PostgreSQL es otro servicio gestionado para separar los datos persistentes del ciclo de vida del contenedor.
- **Límite observado:** en el plan Free, tras inactividad el arranque en frío puede acercarse a un minuto. La primera comprobación o pregunta de la demo se retrasa; conviene abrir `/health` antes de empezar. El PostgreSQL gratuito caduca a los 30 días.
- **Escalado:** si aumenta el uso, el primer paso es salir de Free: el mínimo indicado es $13/mes (Web Service $7 + PostgreSQL $6). Para dar más margen al agente, el siguiente perfil considerado es $31/mes (Web Service $25 + PostgreSQL $6). No se plantean aún varias réplicas ni colas: primero hay que medir el servicio con carga sostenida.
- **Órdenes de magnitud:** la infraestructura actual Free cuesta $0/mes; el mínimo siempre activo cuesta $13/mes (los escenarios están en [informe-coste.md](informe-coste.md)). El código usa `gemini-3.5-flash-lite`. En la tarifa estándar de pago consultada el 29/11/2026, Google publica $0,30 por millón de tokens de entrada y $2,50 por millón de salida; `gemini-embedding-2` cuesta $0,20 por millón de tokens de texto. Como escenario no medido, una consulta sencilla con supervisor, un especialista y sintetizador, que sume 15.000 tokens de entrada + 2.000 de salida y 1.000 tokens de embedding, costaría `15.000 × $0,30 / 1M + 2.000 × $2,50 / 1M + 1.000 × $0,20 / 1M = $0,0097`, aproximadamente **$0,01 por `/ask`**. Dentro de la cuota gratuita de Gemini el coste directo puede ser $0. No se registra todavía `usage_metadata`, así que el consumo real puede variar; la estimación excluye APIs externas. ([Precios de Gemini API](https://ai.google.dev/gemini-api/docs/pricing))

### CI/CD y despliegue

- Antes de cada deploy comprobaríamos `python -m pytest -q tests/test_api_rutas.py::test_health_responde_ok` —no llama al LLM— y `docker build -t madridrumbo-api:local .`. No hay GitHub Actions: el control previo es manual.
- Los secretos viven en `.env` local o en las variables del servicio de Render; no se suben al repositorio ni se escriben en los logs. Los registros JSON incluyen resultado y duración, no claves ni contenido conversacional.
- El flujo actual es push a `main` y redeploy automático en Render. Un rollback consiste en volver a desplegar la versión anterior desde Render y comprobar `/health` y el historial. Desarrollo usa la máquina local y su `.env`; producción usa las variables configuradas en el servicio Render.

### Tres fallos conocidos y siguiente acción

1. **Arranque en frío de Render Free:** retrasa la primera petición tras inactividad. Antes de una demo, despertar el servicio con `/health`; si el uso crece, pasar a un Web Service de pago.
2. **Gemini puede responder 503 bajo demanda:** se observó al probar el modelo de visión anterior; se cambió a `gemini-3.8-flash`. Como mejora, añadir reintento limitado con espera y registrar el resultado sin guardar prompts ni secretos.
3. **Reinicio con HITL pendiente:** `MemorySaver` pierde el checkpoint aunque el historial de turnos cerrados siga en PostgreSQL. Como mejora, usar un checkpointer persistente y probar la recuperación después de un redeploy.

---

## Decisiones de fases anteriores - Grafo multiagente

### 1. Grafo: especialistas y momento HITL

Se decidió crear el grafo con un nodo supervisor, un nodo sintetizador de la respuesta e incluir los siguientes especialistas: auxiliar, rag, tarifas (multimodal) y rutas.

**Momento HITL.** En el grafo la pausa ocurre **solo cuando hay un plan de ruta pendiente**.

### 2. Tools

Todas viven en `src/tools/` y se ejecutan a través de `ejecutar_tool(nombre, args, traza)`, que aplica la allowlist `TOOLS_PERMITIDAS` y registra en la traza el nombre, los argumentos, el estado (ok, error o bloqueada) y un extracto del resultado.

| Tool | Tipo | Qué hace |
|---|---|---|
| `hora_actual` | Auxiliar determinista | Devuelve fecha, hora, día de la semana y tipo de día (laborable, sábado o domingo) en la zona horaria configurada (`Europe/Madrid`). Sin red ni LLM. |
| `calculadora` | Auxiliar determinista | Evalúa `+ - * /`, paréntesis y signo menos con decimales con coma o punto. Usa `ast` y `Decimal`, **sin `eval`**: cualquier otra cosa (funciones, potencias, nombres) da un error controlado. Resultado con máximo 2 decimales. |
| `describir_imagen` | Multimodal | Lee una imagen de `assets/` con Gemini y devuelve en español los textos y cifras visibles, sin inventar. |
| `rag_ask` | RAG | Delega en `rag.responder.rag_ask`. |
| `planificar_ruta` | API externa + RAG | Convierte origen y destino en coordenadas (Nominatim), pide el itinerario en transporte público (Google Routes) y consulta al RAG la zona y el precio. Si procede, añade una alternativa en BiciMAD (EMT) y el tiempo en el origen (Open-Meteo). Si falla la parte de BiciMAD o el clima, la ruta de transporte llega igual con un aviso. |

### 3. HITL: una aprobación y un rechazo

Se decidió que el planificador de rutas, tras la pausa HITL, si se producía rechazo recalculase una nueva ruta. Pendiente de implementación en un futuro evolutivo.

### 4. Multimodal: imagen usada y resultado

**Imagen.** `assets/imagen_demo.jpg` (800 x 260 px): captura de la sección «Billetes de autobuses EMT» de [RedTransporte](https://www.redtransporte.com/madrid/precios-abonos.html), tomada el 2026-10-14. Contiene cuatro precios:

| Concepto | Importe |
|---|---|
| Billete sencillo EMT | 1,50 € |
| Billete sencillo TransBus | 1,80 € |
| Billete Exprés Aeropuerto | 5,00 € |
| Metrobús 10 viajes | 7,30 € |

**Por qué esta imagen.** Se probó antes con el plano nocturno de la EMT, pero no contenía importes y no permitía la demo de cálculo. No se encontró ningún cartel de tarifas ya hecho en imagen (las webs oficiales publican las tarifas como texto), así que se hizo una captura propia. Aviso: es una captura de una web de terceros, no un cartel oficial, y esa página no indica licencia; se usa con fines educativos.

### 5. Clientes CLI y Streamlit

La CLI es cliente directo del grafo y Streamlit lo es de la API (por HTTP, con clave), ambos con la pausa HITL, trazas visibles y nueva conversación.

**Decisiones.**
- **Contrato aislado en un solo archivo.** Adaptar el cliente al grafo real fue cambiar el formato de `plan` y añadir el identificador del plan, no reescribir nada.
- **No llamar al grafo sin elección con varios planes.** El grafo respondería con un aviso que deja `hitl_pendiente=False` aunque el plan siga pendiente, y la pantalla quedaría desincronizada.
- **«Pasos seguidos» es un resumen, no el registro.** Al adoptar el registro estructurado (entradas con la entrada y la salida completas de cada nodo y tool), el desplegable del chat llegó a mostrar unos 9.700 caracteres en una ruta simple. Pasó a resumirse en una línea de flujo, los pasos de control y las tools, y el detalle completo quedó en el panel de depuración. Con el registro estructurado ya se puede mostrar qué nodos actuaron, algo que antes el contrato no permitía.
- **El mensaje se dibuja antes de llamar al grafo.** Streamlit solo pintaba la pregunta al terminar el turno porque el historial se dibuja antes de la llamada; ahora se dibuja la burbuja y un indicador de espera primero.
- **Demo cambiada.** Se sustituyó el pedido de la imagen por una ruta porque la ruta es el único flujo que enseña el HITL. La imagen demo puede seleccionarse mediante su referencia literal, pero no genera una pausa HITL ni habilita subida de archivos.

### 6. Rutas, BiciMAD y clima

**Por qué decide Python.** La bici se ofrece solo si no se pide hora, la distancia en línea recta entre origen y destino está entre 1 y 6 km, la estación de origen tiene bicis, la de destino huecos libres, ambas están a 500 m o menos y son distintas. Un tiempo no apto (lluvia, llovizna, nieve, tormenta, menos de 5 °C, más de 32 °C o viento de más de 30 km/h) evita ofrecerla. Los umbrales están en `config.py`. El clima solo se consulta si la bici es posible.

**Ambigüedad y lugares.** Nominatim devuelve candidatos y solo se conservan los de la Comunidad de Madrid, sin duplicados. Se normalizan prefijos como «Metro X», que Nominatim no encontraba. Si hay varios candidatos, se pregunta con opciones numeradas y se acepta «2», «2 y 1» o «la 2 y la 1». Si no hay ninguno, el especialista propone un texto alternativo con un único reintento por extremo. El mensaje siempre indica qué opción se usó y cómo corregirla. Este último paso está verificado con tests y pendiente de probar en real.

**Bloques literales.** Zona, precio, clima, bici y opción usada se añaden tal cual a la respuesta, porque el LLM los omitía o duplicaba (sección 8).

### 7. Otras decisiones que impactan en el proyecto

Esta sección completa las decisiones que afectan a la arquitectura y al comportamiento global del sistema, más allá de las funcionalidades desarrolladas en las secciones anteriores.

- **RAG: tablas Markdown como unidades de evidencia.** Las tablas Markdown válidas se detectan durante la fragmentación, se conservan con su título como un único chunk indivisible y se marcan con la estrategia `tabla_markdown`. El resto del documento continúa con el fragmentado ordinario. Así se evita separar filas y perder el contexto de una tarifa o condición.
- **Rutas: fuentes, límites y evidencia.** `planificar_ruta` geocodifica con Nominatim dentro del ámbito configurado (Comunidad de Madrid), pide el itinerario de transporte público a Google Routes y consulta el RAG para la zona y el precio. La zona se consulta antes que el precio; el precio se pregunta primero sin la zona y, si el RAG se abstiene, con ella. Ningún tiempo, zona o importe se estima cuando la fuente no aporta evidencia. Las horas de salida y llegada son excluyentes y se validan antes de llamar a servicios externos. Los lugares ambiguos se resuelven en dos capas: opciones numeradas (solo candidatos de la Comunidad de Madrid, sin duplicados) y, si no hay candidatos, un único reintento con un texto alternativo; el mensaje siempre indica qué opción se usó.
- **Grafo: estado y control de la orquestación.** El grafo LangGraph conserva cada conversación mediante un checkpointer por `thread_id`; su fachada pública mantiene las seis claves `respuesta`, `plan`, `log`, `traza`, `hitl_pendiente` y `done`. El supervisor entrega una cola finita de roles admitidos, y Python mantiene los límites transversales de turnos e invocaciones de tools. El HITL solo se activa para planes de ruta válidos.
- **Supervisor: decisiones estructuradas y observabilidad segura.** La respuesta del Supervisor se solicita como JSON y se valida de forma estricta en Python. Si falla el proveedor, el JSON o los roles, se aplica el fallback determinista. El diagnóstico usa solo las categorías `proveedor`, `json_invalido`, `roles_invalidos` y `sin_fallback`, con resúmenes fijos y no sensibles; se expone solo en el resultado del turno, sin persistirlo en el historial, el checkpoint o la traza.
- **Tarifas textuales e imagen demo.** Un catálogo único define roles y restricciones. Una pregunta textual de tarifas sin imagen válida se redirige de `tarifas` a RAG, preservando la allowlist y la evidencia documental. La señal de imagen es efímera y la demo exige la referencia literal aprobada; una corrección semántica se registra en una línea segura adicional de `log`, sin alterar la categoría de fallback ni el contrato público.
- **Alternativa BiciMAD y clima.** La oferta de BiciMAD se decide en Python con reglas configurables de distancia, disponibilidad y estaciones distintas; no la decide el LLM. La disponibilidad procede de EMT y los tiempos de los tramos a pie y bici de Google Routes, sin estimaciones ni alternativas parciales. Sin hora solicitada y solo si la bici es posible por distancia, se consulta el clima actual del origen con Open-Meteo: un tiempo no apto evita ofrecer bici y pide la ruta de transporte con preferencia de menos trayectos a pie; si el clima no está disponible, la bici se ofrece con un aviso. Los campos `bici` y `clima` se añaden de forma aditiva al resultado de ruta, sin cambiar RAG ni el contrato previo.
- **Respuesta final: bloques literales.** La zona, el precio, el clima, la alternativa en bici y la opción de lugar usada se añaden tal cual a la respuesta, porque el LLM los omitía, parafraseaba o duplicaba. El modelo solo redacta el resumen: se le quitan esos bloques del contexto y solo se le pasan los resultados del turno actual.

---

### 8. Fallos conocidos y siguientes pasos

1. **`hora_actual` no conoce los festivos.** Solo distingue laborable, sábado y domingo, así que un festivo se trata como un día laborable y el especialista podría dar un horario equivocado. *Siguiente paso:* incorporar un calendario de festivos como dato (CSV) o consultarlo al RAG.
2. **El bucle depende de que el LLM cumpla el protocolo JSON** (`{"tool","args"}` o `{"final"}`). Si no lo cumple, el especialista devuelve una nota de error controlada, pero la pregunta queda sin responder. *Siguiente paso:* pasar a `bind_tools` de LangChain o validar y reintentar una vez antes de rendirse; en MLOps, medir la tasa de respuestas no interpretables.
3. **El flujo multimodal está limitado a la imagen demo.** Se decidió que la referencia literal `assets/imagen_demo.jpg` seleccione la demo únicamente para ese turno. No hay subida de archivos ni selección de otras rutas; una mención genérica a una imagen se desvía al RAG. Esta restricción evita que una referencia textual active visión sin un archivo autorizado. *Siguiente paso:* si se necesitan imágenes aportadas por la persona usuaria, definir una nueva spec para su validación y transporte seguro, sin ampliar el contrato actual de forma implícita.
4. **La demo de imagen y cálculo no encadena de forma fiable ni es rápida.** `ejecutar_especialista` (`src/agents/base.py`) solo da al modelo el prompt y el mensaje original, no las notas de los especialistas anteriores, así que `auxiliar` no ve los importes que leyó `tarifas`; y el supervisor no siempre incluye `auxiliar`. Una ejecución tardó 161 s. *Siguiente paso:* pasar a cada especialista las notas previas del turno, con un test, y medir la latencia.
5. **El historial no guarda las respuestas del asistente.** Solo guarda los mensajes de la persona, así que el supervisor no sabía a qué respondía un «2 y 2» y lo tomó por una suma. Lo resolví con una regla determinista para elegir opciones, pero cualquier otro seguimiento que dependa de lo mostrado tendrá el mismo problema. *Siguiente paso:* guardar las respuestas en el estado.
6. **El precio por ruta no está resuelto del todo.** El RAG devuelve a veces varias opciones sin etiquetar (por ejemplo 1,50 / 1,80 / 2,00 € para un billete sencillo) y no indica cuál corresponde a la ruta. Además, mi índice local estaba incompleto (313 de 4054 chunks, solo 7 de 3748 paradas), por lo que la zona fallaba, y en los chunks de paradas aparecen caracteres rotos («Descripción»). *Siguiente paso:* Revisar la codificación del CSV en la ingesta.
7. **El checkpointer del grafo es en memoria.** Al reiniciar el proceso no se conserva una conversación ni los planes pendientes.
8. **Las rutas se calculan solo en transporte público y dentro de la Comunidad de Madrid.** La alternativa en bici es una oferta adicional (sin hora pedida, de 1 a 6 km y con buen tiempo) y no sustituye a la ruta. No existe un modo «solo bici»: una petición «en bici» calcula igualmente la ruta de transporte. Si la bici queda fuera del rango de 1 a 6 km, el mensaje no distingue entre trayecto demasiado corto y demasiado largo.
9. **La alternativa en BiciMAD depende de la EMT**, que es lenta: el login tiene un límite de 10 s y las estaciones de 20 s, de modo que en el peor caso añade entre 25 y 30 s. El criterio de «estación activa» es una suposición no verificada con la EMT.
10. **El precio de algunos títulos (por ejemplo el abono joven) depende de que el RAG recupere su tabla**, y a veces no la recupera. Cuando el RAG devuelve varias opciones sin etiquetar, la respuesta las muestra todas sin indicar cuál corresponde a la ruta. Renfe Avant se trata como tren pesado, porque Google no lo distingue de Cercanías.
11. **La web muestra los pasos de cada turno (tools y registro), pero no qué especialista lanzó cada tool:** el contrato público del grafo expone seis claves y no incluye ese dato.
12. **El RAG se ancla al corpus disponible y no garantiza una abstención determinista fuera de él**; la instrucción de abstención se aplica en el prompt.
