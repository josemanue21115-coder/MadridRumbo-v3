# Estimación de coste y capacidad — MadridRumbo

**Fecha:** 29 de noviembre de 2026  
**Alcance:** alojamiento de la API y PostgreSQL en Render. No se incluye el coste de tokens de IA.

## Referencia del despliegue

La [guía de despliegue en Render](../docs/guía-despliegue-render.md) da como ejemplo la URL `https://<servicio>.onrender.com/health`. `<servicio>` es un marcador que se debe sustituir por el nombre real del Web Service; no es la URL pública concreta de MadridRumbo.

Los precios y recursos de los escenarios siguientes son los indicados para este análisis. Las tarifas publicadas por Render recogen los mismos importes para los planes de pago consultados: [precios de Render](https://render.com/pricing).

## Cómo se estima la capacidad

La capacidad de un servicio no se deduce de forma fiable solo a partir de CPU y RAM: también depende del tiempo de respuesta del agente, las llamadas externas, las cuotas de los proveedores, la memoria por petición y el patrón de uso. Ya hay pruebas exploratorias registradas en [prueba-carga.md](prueba-carga.md), incluidas pruebas breves con el agente real. Todas se ejecutaron en el plan Free; no validan una carga sostenida ni los planes de pago. Por tanto, las cifras de usuarios de este informe siguen siendo **rangos orientativos para planificar**, no resultados medidos ni una garantía de disponibilidad.

Para poder comparar los planes, uso este perfil de referencia:

- Un **usuario activo** envía una pregunta cada cinco minutos mientras está usando el chat.
- Un turno normal tarda entre **30 y 60 segundos**. Es una hipótesis de cálculo, no una latencia medida del servicio.
- Como sobre inicial de concurrencia sostenida para planificar, estimo 1–2 preguntas simultáneas en Free, 2–4 en el plan básico, 4–8 con Web Service de 1 CPU y 8–16 con Web Service de 4 CPU. Los dos perfiles de 1 CPU tienen el mismo sobre; aumentar PostgreSQL da margen a la base de datos, no multiplica la capacidad de cálculo del agente.

Aplico la [ley de Little (Wikipedia, artículo en inglés)](https://en.wikipedia.org/wiki/Little%27s_law) para convertir preguntas simultáneas en usuarios activos aproximados. En este caso, el número medio de preguntas en curso es la tasa de llegada de preguntas multiplicada por el tiempo medio que tarda cada una. La ley relaciona estos promedios en un sistema estable; por sí sola no mide cuántas peticiones soporta un plan ni garantiza una capacidad. Su forma habitual es:

```text
usuarios activos ≈ preguntas simultáneas × intervalo entre preguntas / duración de un turno
                 ≈ preguntas simultáneas × 300 s / (30–60 s)
```

Por ejemplo, 4 preguntas simultáneas equivalen aproximadamente a 20–40 usuarios con este patrón. Esta conversión deja de ser válida si cambian la frecuencia de uso o la latencia. El informe de decisiones registra una ejecución multimodal de 161 segundos; los turnos de rutas y visión pueden quedar muy por debajo de la capacidad de la tabla. Además, `/ask` tiene un timeout de servidor predeterminado de 300 segundos y el cliente Streamlit espera hasta 90 segundos.

## Escenarios de coste y capacidad

Los cinco escenarios combinan los planes facilitados. Incluyo dos opciones de coste medio para distinguir entre escalar solo la API y escalar también la base de datos.

| Escenario | Web Service | PostgreSQL | Total/mes | Preguntas simultáneas estimadas | Usuarios activos por recursos* | Usuarios efectivos con cuota actual** |
|---|---|---|---:|---:|---:|---:|
| **1 · Free** | $0 · 0,1 CPU · 512 MB | $0 · 0,1 CPU · 256 MB | **$0** | 1–2 | **5–20** | **5–20** |
| **2 · Mínimo siempre activo** | $7 · 0,5 CPU · 512 MB | $6 · 0,1 CPU · 256 MB | **$13** | 2–4 | **10–40** | **10–40** |
| **3 · Medio/bajo, API prioritaria** | $25 · 1 CPU · 2 GB | $6 · 0,1 CPU · 256 MB | **$31** | 4–8 | **20–80** | **20–75** |
| **4 · Medio, recursos equilibrados** | $25 · 1 CPU · 2 GB | $19 · 0,5 CPU · 1 GB | **$44** | 4–8 | **20–80** | **20–75** |
| **5 · Alto** | $175 · 4 CPU · 8 GB | $75 · 2 CPU · 4 GB | **$250** | 8–16 | **40–160** | **40–75** |

\* Usuarios activos según el patrón anterior, **antes** de aplicar el límite de peticiones de la API. Los intervalos expresan incertidumbre de latencia y concurrencia; no son usuarios registrados ni sesiones conectadas sin actividad.  
\** Estimación para dos peticiones protegidas por interacción. Si cada usuario solo envía `/ask`, el límite permitiría hasta 150; si una interacción HITL hace tres peticiones, el máximo baja a 50. La columna muestra la intersección entre el rango de recursos y el límite con dos peticiones.

El rango de Free de **1–2 preguntas simultáneas** es una hipótesis conservadora de planificación sostenida, no un máximo medido. En las pruebas recientes el servicio atendió 8 VUs durante 30 segundos; el techo sostenible sigue sin determinarse.

## Conclusiones resumidas de la prueba de carga

Las pruebas registradas se hicieron en el plan Free. En la primera serie simulada, con el límite normal de 30 peticiones/minuto, 1/2/4 VU completaron 6/12/24 peticiones, con p95 de 121/157/155 ms y sin fallos. En la segunda prueba se usó el agente simulado, `RATE_LIMIT_PER_MINUTE=240` y `sleep(2)`; cada escalón duró un minuto. Sus resultados principales fueron:

| Usuarios virtuales (VU) | Peticiones completadas | p95 HTTP | Fallos |
|---:|---:|---:|---:|
| 1 | 29 | 137 ms | 0 % |
| 2 | 59 | 124 ms | 0 % |
| 4 | 118 | 83 ms | 0 % |
| 8 | 128 | 27,14 s | 0 % |

Hasta cuatro VU, la tasa creció aproximadamente de 29 a 118 peticiones por minuto y el p95 se mantuvo por debajo de 140 ms. Con ocho VU, el caudal solo aumentó a 128 peticiones por minuto y el p95 subió a 27,14 segundos, pese a que no hubo errores HTTP. Es una señal de degradación de latencia en ese escalón, no una medida de capacidad estable ni una prueba de saturación atribuible a CPU o PostgreSQL. El escalón duró solo un minuto y en Free no estaban disponibles las métricas de CPU/RAM.

También se registró una pasada anterior con el agente real de cinco peticiones secuenciales: media HTTP de 11,83 s, p95 de 35,38 s y cero fallos. La muestra es demasiado pequeña para estimar capacidad concurrente. En la prueba real más reciente se hicieron dos iteraciones por VU, con `sleep(2)`:

| VUs | Peticiones | Duración HTTP media | p95 HTTP | Fallos |
|---:|---:|---:|---:|---:|
| 1 | 2 | 6,30 s | 8,14 s | 0 % |
| 2 | 4 | 8,29 s | 14,70 s | 0 % |
| 4 | 8 | 6,12 s | 10,87 s | 0 % |

Se completaron las 14 peticiones con HTTP 200. La latencia no aumentó de forma monotónica: el p95 fue menor con cuatro VUs que con dos, pero cada escalón solo produjo 2, 4 u 8 muestras. Los percentiles de esta prueba son descriptivos, no una estimación estable.

En pruebas posteriores con el agente real se ejecutaron ráfagas de 6 y 8 VUs y escalones de VUs constantes durante 30 segundos, con `RATE_LIMIT_PER_MINUTE=240` y `sleep(2)`:

| VUs constantes | Peticiones | Tasa observada aprox. | Duración HTTP media | p95 HTTP | Fallos |
|---:|---:|---:|---:|---:|---:|
| 4 | 20 | 34,8/min | 4,74 s | 5,64 s | 0 % |
| 6 | 24 | 43,3/min | 5,97 s | 8,00 s | 0 % |
| 8 | 24 | 44,2/min | 8,66 s | 9,64 s | 0 % |

Las tres ejecuciones completaron todas las peticiones. El caudal apenas creció de 6 a 8 VUs y la latencia subió, lo que apunta a rendimiento marginal decreciente, pero no hubo errores ni se localizó un punto de fallo. En una ráfaga separada, 6 VUs dieron p95 de 48,8 s y 8 VUs p95 de 10,9 s, señal de variabilidad que impide atribuir esa demora a recursos de Render.

**Impacto en las estimaciones:** no extrapolo capacidad a los tiers de pago ni cambio los rangos de usuarios de la tabla. Para Free ya se ha observado que el servicio completa una carga de 8 VUs durante 30 segundos (24 peticiones; p95 de 9,64 s) y una tasa de aproximadamente 44 peticiones/minuto, pero eso no determina su techo ni demuestra capacidad estable durante horas. El valor de 1–2 VUs de la tabla queda como hipótesis conservadora sostenida, no como límite: la prueba llegó a 8, sin fallos, pero fue breve. Los resultados de 6–8 VUs sugieren menor crecimiento de caudal, aunque no permiten distinguir entre CPU/RAM, PostgreSQL, Gemini u otra dependencia. Además, el límite 240 fue temporal; en la configuración habitual de 30 peticiones/minuto, la cuota de la aplicación vuelve a ser el máximo operativo relevante. Para estimar los tiers siguientes hace falta probarlos con el mismo perfil; no se debe multiplicar la capacidad por el ratio de CPU.

### Límite de la aplicación que afecta a todos los planes

La API configura por defecto `RATE_LIMIT_PER_MINUTE=30`: permite 30 peticiones protegidas por minuto y por clave, compartidas entre `/ask`, `/approve` y el historial. En el front, la clave se configura en el entorno, por lo que varios usuarios del mismo front comparten ese límite. El límite puede ajustarse por entorno, pero no está separado por persona usuaria.

Con una pregunta cada cinco minutos, el límite de 30 peticiones/minuto supone estos máximos teóricos, independientemente del hardware:

| Peticiones protegidas por interacción | Máximo teórico con el límite actual |
|---:|---:|
| 1 (solo `/ask`) | 150 usuarios activos |
| 2 (por ejemplo, pregunta y consulta de historial) | 75 usuarios activos |
| 3 (pregunta, decisión HITL y consulta de historial) | 50 usuarios activos |

Por ello, con dos peticiones por interacción, el plan alto quedaría aproximadamente en **40–75 usuarios activos**; si todas las interacciones usan HITL, en **40–50**. Si la interacción normal solo envía `/ask`, el tope teórico por cuota sería 150 y el rango estimado por recursos sería 40–160. El aumento de recursos por encima del plan medio no elevará el techo de cuota mientras siga configurada la misma limitación. Si se aumenta la cuota, conviene medir carga y latencia y definir límites por usuario o cliente, porque una clave compartida no ofrece cuotas individuales.

## Lectura de los escenarios

- **Free ($0):** adecuado para una demo o uso ocasional. Render suspende un Web Service gratuito tras 15 minutos sin tráfico y el siguiente arranque tarda alrededor de un minuto. Además, concede **750 horas de instancia gratuitas por espacio de trabajo y mes natural**, compartidas entre sus Web Services gratuitos. Solo cuentan las horas en que el servicio está encendido; si se agota el cupo, Render suspende los Web Services gratuitos hasta el siguiente mes. Un único Web Service encendido todo el mes cabe dentro de ese cupo, pero otros servicios gratuitos comparten las mismas horas. También hay cupos mensuales de ancho de banda saliente y minutos de build. PostgreSQL gratuito tiene 1 GB y expira a los 30 días; no debe tratarse como persistencia duradera para producción. Detalles en las [limitaciones y horas gratuitas de Render](https://render.com/docs/free#monthly-usage-limits).
- **Mínimo siempre activo ($13):** elimina la suspensión por inactividad del servicio web y evita depender de una base gratuita que caduca. Es la opción de pago más barata de las indicadas; su límite principal será la capacidad ajustada del Web Service.
- **Medio/bajo API prioritaria ($31):** opción inicial razonable si se busca atender más conversaciones sin sobredimensionar el historial. MadridRumbo escribe dos mensajes por turno cerrado y consulta una tabla sencilla; mientras la carga de lecturas/escrituras sea baja, resulta razonable priorizar CPU y RAM del agente y mantener PostgreSQL en el plan de $6.
- **Medio equilibrado ($44):** mantiene la misma API que el escenario anterior y añade recursos a PostgreSQL. Su beneficio sería reducir la presión de base de datos o dar más margen a conexiones y almacenamiento bajo carga, no duplicar por sí solo el número de turnos del agente.
- **Alto ($250):** ofrece bastante más margen de cómputo y memoria, pero el límite de 30 peticiones/minuto impediría aprovecharlo plenamente en el perfil de uso actual. Conviene llegar a este coste solo después de medir saturación del Web Service o de PostgreSQL y aumentar la cuota de forma controlada.

## Supuestos, límites y siguiente medición

- Los totales son suma de las tarifas mensuales de los dos servicios. Están expresados en USD y no incluyen impuestos, tokens de IA ni posibles cargos o cuotas de APIs externas usadas por las herramientas.
- Las cifras de concurrencia son hipótesis de capacidad conservadoras basadas en los recursos relativos de cada plan. Las pruebas exploratorias en Free descritas arriba no validan una capacidad sostenida para el agente real ni el rendimiento de los planes de pago. Un turno de 161 segundos, por ejemplo, reduce aproximadamente entre 2,7 y 5,4 veces los usuarios simultáneos estimados frente a la hipótesis de 30–60 segundos, si mantiene el mismo número de peticiones en curso.
- El escalado horizontal, más de un proceso de la API o varios clientes con claves distintas cambiarían tanto la concurrencia como el comportamiento del rate limit; no están incluidos en esta comparación.
- Para convertir estos rangos en capacidad defendible, medir p50/p95 de `/ask` y errores 429/5xx con k6 bajo una carga que reproduzca el perfil del equipo. En el plan Free, Render no muestra las métricas de aplicación de CPU y RAM; el Dashboard las reserva para instancias de pago, por lo que una prueba gratuita detecta latencia y errores, pero no atribuye directamente un cuello de botella a CPU o memoria. En planes de pago, consultar las [métricas del servicio de Render](https://render.com/docs/service-metrics); algunas métricas HTTP de Render requieren también un workspace Pro. La disponibilidad de métricas de PostgreSQL depende del plan de base de datos y del acceso que muestre el Dashboard. Render documenta la disponibilidad de [métricas de aplicación en instancias de pago](https://render.com/changelog/enhanced-service-metrics-in-the-dashboard-and-api).

### Prueba rápida recomendada (10–15 minutos)

1. Preferir un servicio de staging con una base de pruebas. Si solo se puede probar en el servicio actual, hacerlo en un periodo sin usuarios y con pocas peticiones: cada `POST /ask` deja datos de historial.
2. Despertar el Web Service con `GET /health` y no contar esa primera petición como latencia normal; en Free puede ser un arranque en frío.
3. Con `k6`, ejecutar escalones de **1, 2 y 4 usuarios virtuales durante 60 segundos cada uno**, enviando una pregunta cada 10 segundos como máximo por usuario. Un agente simulado (`MADRIDRUMBO_GRAFO=falso`) evita llamadas al LLM y sirve para observar API, persistencia y límites del plan. No mide la latencia completa del agente real.
4. Si hace falta representar la experiencia real, repetir solo **5–10 preguntas representativas**, a 1–2 usuarios virtuales y con el agente real. Esto sí puede generar consumo del proveedor LLM y otras APIs externas.
5. Anotar en cada escalón latencia p50/p95 de k6, peticiones completadas, 429/5xx, CPU/RAM del Web Service y conexiones/actividad de PostgreSQL. Detener el escalado si aparecen 5xx, sube mucho la latencia o la memoria se acerca al límite.

El `RATE_LIMIT_PER_MINUTE=30` actual puede hacer que la prueba mida el limitador y no el hardware. Si se necesita encontrar el techo de infraestructura, elevarlo temporalmente solo en staging (por ejemplo, a 120) y volver a 30 al acabar. Si aparecen 429 con la cuota original, ya se ha identificado el límite actual: no conviene seguir generando carga en producción.

**Conclusión de planificación:** Free sirve para la demo con uso esporádico, con el coste de arranque en frío, un cupo compartido de 750 horas mensuales para Web Services gratuitos y la caducidad de la base. El mínimo de pago es **$13/mes**. Para un primer escalado de bajo coste, el perfil **$31/mes** prioriza la API, que ejecuta el agente; el perfil equilibrado de **$44/mes** se reserva para evidencia de presión en PostgreSQL. El plan de **$250/mes** solo se justificaría con una carga medida mayor y tras revisar el tope actual de peticiones.

---

*Este documento se ha generado con inteligencia artificial y ha sido revisado posteriormente por una persona.*
