# Guía para principiantes: prueba de carga de MadridRumbo con k6

Esta guía explica cómo hacer una prueba breve de la API de MadridRumbo desde Windows y PowerShell. k6 enviará preguntas HTTP a `/ask` como si fueran usuarios; **no abre Streamlit ni prueba la interfaz visual**.

La prueba principal usa el agente simulado para no llamar al LLM. Después se explica cómo hacer una pasada pequeña con el agente real para medir la latencia completa.

## Antes de empezar

- **Preferible:** usar un servicio y una base de datos de staging. Si solo se dispone del servicio actual, hacer la prueba en un periodo sin usuarios. Cada pregunta que termina correctamente crea mensajes en el historial de PostgreSQL.
- La prueba simulada debe indicar `modo: simulado` en `/health`. En staging, ve al Dashboard de Render → Web Service de prueba → **Environment**, añade `MADRIDRUMBO_GRAFO` con valor `falso`, guarda y espera a que termine el redeploy. Cambiar esa variable en producción cambia las respuestas para todas las personas; no lo hagas mientras otras personas dependan del servicio.
- El límite predeterminado de la API es de **30 peticiones protegidas por minuto y por clave**, compartido entre `/ask`, `/approve` e historial. La clave configurada en el front suele ser la misma para todos sus usuarios.
- La prueba real puede consumir tokens de IA y cuotas de APIs externas. La prueba simulada evita esas llamadas.
- No pegues la clave dentro del archivo JavaScript ni la subas a Git.
- `carga.js` lee `BASE_URL` y `API_KEY` desde `__ENV`. Después de definirlas como variables de PowerShell, ejecuta k6 con `--include-system-env-vars` para que el script las reciba. Los argumentos `-e VUS=...` y `-e ITERATIONS_PER_VU=...` solo pasan esos parámetros; no sustituyen las variables de conexión.

## 1. Instalar k6 en Windows

1. Abre **PowerShell**.
2. Instala k6 con Windows Package Manager:

   ```powershell
   winget install k6 --source winget
   ```

3. Cuando termine, cierra PowerShell, abre una ventana nueva y comprueba la instalación:

   ```powershell
   k6 version
   ```

   Debe aparecer la versión instalada. Si `winget` no está disponible, consulta las otras opciones de instalación en la [documentación oficial de k6](https://grafana.com/docs/k6/latest/set-up/install-k6/).

### Si PowerShell no reconoce `k6`

Puede que k6 esté instalado, pero que su carpeta no esté en el `PATH`. En la instalación habitual de Windows, prueba primero la ruta completa:

```powershell
& 'C:\Program Files\k6\k6.exe' version
```

Si muestra la versión, añade la carpeta al `PATH` **solo en esta ventana** para poder continuar:

```powershell
$env:Path += ';C:\Program Files\k6'
k6 version
```

Para que funcione también en futuras ventanas, abre Inicio y busca **Editar las variables de entorno de la cuenta**. En **Variables de usuario**, selecciona `Path` → **Editar** → **Nuevo** y añade la carpeta `C:\Program Files\k6` (la carpeta, no `k6.exe`). Guarda los cambios, cierra todas las ventanas de PowerShell y abre una nueva; después ejecuta `k6 version`.

Si la ruta completa no existe, consulta dónde se instaló k6 o vuelve a ejecutar el comando de instalación de la sección anterior.

## 2. Preparar la carpeta y la URL

En PowerShell, sitúate en la carpeta de entregables del proyecto:

```powershell
Set-Location 'C:\Users\Rubén\Documents\01-Estudios\Bootcamp IA\00 - Repos\PB-3\MadridRumbo-v3\entregables'
```

Indica la URL base real del servicio. Sustituye `<servicio>` por el subdominio de Render. No añadas `/health` ni una barra final:

```powershell
$env:BASE_URL = 'https://<servicio>.onrender.com'
```

Introduce la clave de forma oculta en la sesión actual de PowerShell:

```powershell
$claveSegura = Read-Host 'API_KEY del servicio' -AsSecureString
$credencial = New-Object System.Net.NetworkCredential('', $claveSegura)
$env:API_KEY = $credencial.Password
Remove-Variable claveSegura, credencial
```

Usa la misma clave que está configurada para ese servicio; si no la tienes, pídela a quien gestione los secretos del proyecto. La clave solo se pasa desde una variable de entorno local. No la incluyas en la URL escrita a mano, en el script ni en una captura de pantalla. La API la recibe como parámetro de URL; no compartas una salida de depuración sin comprobar que no contiene la clave.

## 3. Despertar y comprobar el servicio

La URL de salud es pública y no necesita clave. Ejecuta:

```powershell
$salud = Invoke-RestMethod "$($env:BASE_URL.TrimEnd('/'))/health"
$salud | Format-List
```

Comprueba que `estado` sea `ok` y que `modo` sea `simulado`. Si indica `real`, **detente aquí** para la prueba sin coste de IA: usa staging en modo simulado o decide conscientemente hacer una prueba real pequeña. En Render Free, la primera llamada después de un periodo inactivo puede incluir el arranque en frío; no la uses para medir la latencia normal.

## 4. Crear el pequeño script de prueba

Abre un archivo temporal llamado `carga.js` en esta carpeta:

```powershell
notepad .\carga.js
```

Si Notepad pregunta si quieres crear el archivo, acepta. Copia este contenido y guarda el archivo:

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  thresholds: {
    http_req_failed: ['rate<0.01'],
    http_req_duration: ['p(95)<90000'],
  },
};

export default function () {
  const baseUrl = __ENV.BASE_URL;
  const apiKey = __ENV.API_KEY;

  if (!baseUrl || !apiKey) {
    throw new Error('Faltan BASE_URL o API_KEY. Configúralas en PowerShell y pásalas a k6.');
  }

  const base = baseUrl.replace(/\/$/, '');
  const url = `${base}/ask?api_key=${encodeURIComponent(apiKey)}`;

  const body = JSON.stringify({
    pregunta: '¿Qué es la Tarjeta Azul?',
    auto_aprobar: false,
  });

  const respuesta = http.post(url, body, {
    headers: { 'Content-Type': 'application/json' },
    timeout: '95s',
  });

  check(respuesta, {
    'la API responde HTTP 200': (r) => r.status === 200,
  });

  // Pausa entre preguntas para representar un uso moderado del chat.
  sleep(10);
}
```

Qué hace este script:

- Cada **VU** (virtual user o usuario virtual) ejecuta el mismo ciclo de pregunta y pausa.
- Cada pregunta crea una conversación nueva porque no se envía `thread_id`.
- La pausa de 10 segundos mantiene el escalón de cuatro VU en un máximo teórico de unas 24 preguntas por minuto, por debajo del límite predeterminado de 30.
- k6 mide el tiempo de respuesta y el porcentaje de peticiones fallidas. El umbral p95 indica que al menos el 95 % debería terminar antes de 90 segundos; el límite de errores es inferior al 1 %.

## 5. Ejecutar los tres escalones

Empieza con un usuario virtual durante un minuto:

```powershell
k6 run --vus 1 --duration 1m .\carga.js
```

Si termina sin errores inesperados, espera algo más de un minuto para que caduque la ventana móvil del rate limit y ejecuta dos VU:

```powershell
Start-Sleep -Seconds 65
k6 run --vus 2 --duration 1m .\carga.js
```

Si el segundo escalón también va bien, repite la espera y prueba cuatro VU:

```powershell
Start-Sleep -Seconds 65
k6 run --vus 4 --duration 1m .\carga.js
```

Cada ejecución dura aproximadamente un minuto, más el tiempo necesario para terminar las peticiones que sigan en curso. Las pausas entre escalones evitan que las peticiones de una ejecución anterior consuman parte de la cuota de la siguiente.

## 6. Leer el resultado

Al terminar, k6 muestra un resumen. Fíjate sobre todo en:

- `http_req_duration`: tiempo de respuesta. `p(95)` es el tiempo por debajo del cual terminó el 95 % de las peticiones.
- `http_req_failed`: porcentaje de peticiones fallidas.
- `checks`: porcentaje que recibió HTTP 200.
- El número de peticiones y de usuarios virtuales ejecutados.

**Si el servicio está en Free:** omite el panel de CPU y memoria. Render reserva las métricas de aplicación (como CPU y RAM) para instancias de pago; el aviso de actualización del Dashboard es esperado. En Free, usa el resumen de k6 para observar duración p50/p95, fallos HTTP y respuestas 429/5xx. Esto permite ver si el endpoint se degrada, pero no revela directamente si la causa es CPU, memoria o base de datos.

**Si el servicio tiene compute de pago:** revisa también CPU y memoria del Web Service en **Metrics**. Algunas métricas HTTP de Render requieren, además, un workspace Pro; k6 sigue siendo la forma de obtener percentiles desde tu propio cliente. La disponibilidad de métricas de PostgreSQL puede depender del plan de esa instancia y de lo que muestre su Dashboard. Render explica las [métricas de servicio](https://render.com/docs/service-metrics) y la disponibilidad de métricas de aplicación en [instancias de pago](https://render.com/changelog/enhanced-service-metrics-in-the-dashboard-and-api). k6 recoge y resume duración, fallos y percentiles; consulta su [documentación de métricas](https://grafana.com/docs/k6/latest/using-k6/metrics/) para más detalle.

Interpreta las señales así:

| Señal | Qué puede indicar |
|---|---|
| HTTP 200, latencia estable y recursos con margen | El escalón parece asumible para esta pregunta simulada. |
| HTTP 429 | Se alcanzó el límite de peticiones por clave; esto no demuestra que CPU o PostgreSQL estén saturados. Espera al menos 60 segundos antes de volver a probar. |
| HTTP 5xx, latencia que aumenta mucho o memoria cerca del máximo | Detén la prueba; el servicio o una dependencia puede estar al límite. |
| El servicio tarda mucho solo en la primera petición | Probable arranque en frío de Render Free; separa ese tiempo de las peticiones siguientes. |

El resumen de k6 sirve como referencia inicial, no como certificación. Guarda los resultados de cada escalón y anota el plan Render, el modo del agente y la hora de la prueba.

## 7. Prueba pequeña con el agente real: 1, 2 y 4 VUs (opcional)

La simulación no mide el LLM, RAG ni las APIs externas. Esta pasada usa el agente real y puede consumir tokens y cuotas externas; cada pregunta correcta también crea historial en PostgreSQL. Preferiblemente usa staging. La pregunta fija consulta información de tarifas; no la cambies por una ruta si no quieres incluir llamadas adicionales a mapas, EMT o clima.

1. Comprueba `/health` y continúa solo si `modo` indica `real`. Asegúrate también de que las dos variables están configuradas en **esta misma ventana** de PowerShell, sin imprimir la clave:

   ```powershell
   [pscustomobject]@{
     BASE_URL_configurada = [bool]$env:BASE_URL
     API_KEY_configurada  = [bool]$env:API_KEY
   }
   ```

2. En `carga.js`, sustituye **solo el bloque `options`** por esta configuración. Mantén los umbrales y el resto del script. `per-vu-iterations` garantiza el número de iteraciones indicado para cada VU.

   ```javascript
   export const options = {
     scenarios: {
       agente: {
         executor: 'per-vu-iterations',
         vus: Number(__ENV.VUS || 1),
         iterations: Number(__ENV.ITERATIONS_PER_VU || 2),
       },
     },
     thresholds: {
       http_req_failed: ['rate<0.01'],
       http_req_duration: ['p(95)<90000'],
     },
   };
   ```

3. Ejecuta dos iteraciones por VU en orden ascendente. Deja 65 segundos entre escalones para que no se solapen con la ventana del límite de peticiones. Si aparecen errores o la latencia aumenta mucho con 2 VU, detente y no lances el de 4 VU.

   ```powershell
   k6 run --include-system-env-vars -e VUS=1 -e ITERATIONS_PER_VU=2 .\carga.js
   Start-Sleep -Seconds 65
   k6 run --include-system-env-vars -e VUS=2 -e ITERATIONS_PER_VU=2 .\carga.js
   Start-Sleep -Seconds 65
   k6 run --include-system-env-vars -e VUS=4 -e ITERATIONS_PER_VU=2 .\carga.js
   ```

   Son 2, 4 y 8 preguntas respectivamente (14 en total si se completan todas). Cada VU espera a que termine su petición antes de iniciar la siguiente, así que el primer envío permite observar hasta 1, 2 o 4 preguntas simultáneas. Mantén igual el valor de `sleep()` en los tres escalones y anótalo con los resultados. No subas `RATE_LIMIT_PER_MINUTE` para esta prueba pequeña.

4. Revisa `http_reqs`, `checks`, `http_req_failed` y p95 en cada resumen. Dos iteraciones por VU sirven como comprobación inicial, no para estimar un p95 estable. Si quieres más muestras y aceptas el consumo, cambia a `ITERATIONS_PER_VU=5`: serían 5, 10 y 20 preguntas en los tres escalones.

**Si aparece `Cannot read property 'replace' of undefined or null`:** k6 no recibió `BASE_URL`. Comprueba también `API_KEY_configurada` y ejecuta con `--include-system-env-vars`; no interpretes un resultado con `0 out of 0` como prueba superada, porque no se envió ninguna petición. k6 documenta el paso de variables del sistema y de `-e` en [Variables de entorno](https://grafana.com/docs/k6/latest/using-k6/environment-variables/).

### Mantener VUs constantes durante un intervalo

Para que cada VU repita preguntas durante un tiempo fijo, sustituye el bloque `options` por este. Es distinto de `per-vu-iterations`: aquí k6 mantiene el número de VUs configurado y repite el ciclo hasta que termine `DURATION`.

```javascript
export const options = {
  scenarios: {
    agente: {
      executor: 'constant-vus',
      vus: Number(__ENV.VUS || 4),
      duration: __ENV.DURATION || '30s',
    },
  },
  thresholds: {
    http_req_failed: ['rate<0.01'],
    http_req_duration: ['p(95)<90000'],
  },
};
```

Si el límite de la aplicación está en 30 peticiones/minuto y quieres probar una tasa mayor, cambia `RATE_LIMIT_PER_MINUTE` temporalmente **solo en staging** (por ejemplo, a 240), espera al redeploy y restáuralo a 30 al acabar. Comprueba también que las cuotas de Gemini permiten la concurrencia elegida.

Ejecuta primero 4 VUs durante 30 segundos. Si el escalón va bien, espera 65 segundos y sube a 6 y después a 8:

```powershell
k6 run --include-system-env-vars -e VUS=4 -e DURATION=30s .\carga.js
Start-Sleep -Seconds 65
k6 run --include-system-env-vars -e VUS=6 -e DURATION=30s .\carga.js
Start-Sleep -Seconds 65
k6 run --include-system-env-vars -e VUS=8 -e DURATION=30s .\carga.js
```

El resumen puede durar hasta 30 segundos más que `DURATION` para terminar las iteraciones en curso. Al terminar, restaura en `carga.js` el bloque `options` de la sección 4 antes de volver a usar los comandos por duración de la sección 5. Restaura también `RATE_LIMIT_PER_MINUTE=30` y espera al redeploy.

## 8. Cerrar la prueba

Cuando termines, borra la clave de la sesión de PowerShell:

```powershell
Remove-Item Env:API_KEY
Remove-Item Env:BASE_URL
```

El historial de pruebas queda en PostgreSQL. Por eso es preferible usar una base de staging. Si se probó el servicio real, restaura cualquier variable de entorno temporal que se haya modificado. El límite debe volver al valor acordado antes de dejar staging disponible.

Si se quiere medir más de 30 peticiones por minuto y descubrir el límite del hardware, hacer una prueba aparte en staging:

1. En **Environment** del Web Service de staging, fija temporalmente `RATE_LIMIT_PER_MINUTE=240`, guarda y espera al redeploy.
2. En `carga.js`, cambia `sleep(10)` por `sleep(2)`. Con cuatro VU, esto genera como máximo unas 120 peticiones por minuto si el agente simulado responde de inmediato.
3. Repite los escalones de 1, 2 y 4 VU. Vigila los recursos y detén la prueba si hay 5xx, latencia que se dispara o memoria cerca del máximo.
4. Al terminar, restaura `RATE_LIMIT_PER_MINUTE=30` y `sleep(10)`, y vuelve a desplegar staging.

La primera prueba de esta guía, con el valor predeterminado, muestra si Render aguanta el uso que permite hoy la API. La variante de staging separa el límite de software del techo del Web Service y PostgreSQL. **No aumentes la cuota de producción para estas pruebas.**

## Fuentes oficiales

- [Instalar k6](https://grafana.com/docs/k6/latest/set-up/install-k6/)
- [Ejecutar k6](https://grafana.com/docs/k6/latest/get-started/running-k6/)
- [Variables de entorno en k6](https://grafana.com/docs/k6/latest/using-k6/environment-variables/)
- [Métricas de k6](https://grafana.com/docs/k6/latest/using-k6/metrics/)
- [Métricas de servicios Render](https://render.com/docs/service-metrics)
- [Métricas de aplicación en instancias de pago de Render](https://render.com/changelog/enhanced-service-metrics-in-the-dashboard-and-api)
- [Límites del plan gratuito de Render](https://render.com/docs/free#monthly-usage-limits)

---

## Resultados de la primera prueba

Resultados incorporados el **28 de noviembre de 2026** a partir de las salidas de k6 compartidas. Las ejecuciones usaron el script `carga.js` y la API respondió HTTP 200 en todas las peticiones.

### Escalones de un minuto

**Modo del agente: simulado.**

| Usuarios virtuales | Peticiones | Duración HTTP media | Mediana HTTP | p95 HTTP | Máxima HTTP | Fallidas | Checks HTTP 200 |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 6 | 77,37 ms | 66,29 ms | 120,88 ms | 136,80 ms | 0 (0 %) | 6/6 |
| 2 | 12 | 73,80 ms | 55,72 ms | 157,36 ms | 201,26 ms | 0 (0 %) | 12/12 |
| 4 | 24 | 80,93 ms | 60,40 ms | 155,19 ms | 163,88 ms | 0 (0 %) | 24/24 |

Las tasas registradas fueron aproximadamente 6, 12 y 24 peticiones por minuto, respectivamente. La ejecución de cuatro usuarios virtuales quedó por debajo del límite configurado de 30 peticiones/minuto por clave.

### Pasada de cinco iteraciones

**Modo del agente: real.** Comando: `k6 run --vus 1 --iterations 5 .\carga.js`.

| Usuarios virtuales | Iteraciones/peticiones | Duración HTTP media | Mediana HTTP | p95 HTTP | Máxima HTTP | Fallidas | Checks HTTP 200 |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 5 | 11,83 s | 4,23 s | 35,38 s | 43,11 s | 0 (0 %) | 5/5 |

La ejecución duró 1 min 49,3 s. `iteration_duration` promedió 21,85 s y su p95 fue 45,44 s; incluye la pausa de 10 segundos que el script añade después de cada petición. La duración HTTP, en cambio, no incluye esa pausa.

### Lectura provisional

- Las cuatro ejecuciones cumplieron el umbral configurado de p95 inferior a 90 segundos y registraron 0 % de peticiones fallidas. En la pasada de cinco iteraciones, el p95 de 35,38 segundos tiene **poca precisión estadística** porque se basa en solo cinco muestras.
- Los escalones 1/2/4 VU confirman que el servicio respondió correctamente hasta unas 24 peticiones/minuto para esta prueba. No miden el máximo de la infraestructura ni permiten escalar esa cifra a un número de usuarios sostenidos.
- La pasada de cinco iteraciones mostró respuestas mucho más lentas y variables. Como usó el agente real y los escalones de 1/2/4 VU usaron el agente simulado, sus latencias no son directamente comparables.
- Al estar el servicio en Free, Render no mostró métricas de CPU/RAM. Estos resultados describen latencia y errores observados desde k6; no permiten atribuir la lentitud a CPU, memoria, PostgreSQL o a una dependencia externa.

---

## Resultados de la segunda prueba: más carga en modo simulado

**Modo del agente:** simulado. **Configuración informada:** `RATE_LIMIT_PER_MINUTE=240` y pausa `sleep(2)` entre preguntas. Cada escalón duró un minuto.

| Usuarios virtuales | Peticiones | Tasa observada aprox. | Duración HTTP media | Mediana HTTP | p95 HTTP | Máxima HTTP | Fallidas | Checks HTTP 200 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 29 | 29/min | 76,70 ms | 62,84 ms | 137,02 ms | 248,61 ms | 0 (0 %) | 29/29 |
| 2 | 59 | 59/min | 64,96 ms | 59,48 ms | 123,99 ms | 159,86 ms | 0 (0 %) | 59/59 |
| 4 | 118 | 118/min | 63,05 ms | 57,49 ms | 82,81 ms | 282,13 ms | 0 (0 %) | 118/118 |
| 8 | 128 | 128/min | 1,77 s | 57,02 ms | 27,14 s | 27,51 s | 0 (0 %) | 128/128 |

Los cuatro escalones pasaron los umbrales de k6 (`p(95)<90s` y tasa de fallos inferior al 1 %). No hubo respuestas distintas de HTTP 200. El escalón de ocho VU completó 128 iteraciones en un minuto, por debajo del límite configurado de 240 peticiones/minuto.

### Lectura provisional

- La tasa aumentó aproximadamente en proporción al número de VU hasta cuatro: 29 → 59 → 118 peticiones por minuto. Al pasar de cuatro a ocho VU subió solo a 128 peticiones/minuto.
- En ocho VU, la mediana siguió baja (57 ms), pero el p95 saltó a 27,14 s y el máximo a 27,51 s. Esto apunta a una cola de respuestas muy lentas en una parte de las peticiones, aunque no hubo fallos HTTP.
- En esta ejecución, cuatro VU es el mayor escalón probado que mantuvo baja la latencia de cola. Ocho VU mostró degradación importante del p95; conviene repetir ese escalón antes de fijar una capacidad estable.
- Los resultados describen esta carga concreta (`sleep(2)`, un minuto por escalón, agente simulado). No se traducen directamente a usuarios reales ni identifican el recurso que causó las respuestas lentas. En Free no hay métricas de CPU/RAM de Render para atribuirlo.

---

## Resultados de la tercera prueba: agente real con 1, 2 y 4 VUs

Resultados incorporados el **29 de noviembre de 2026**. Se configuraron **2 iteraciones por VU** con el ejecutor `per-vu-iterations` y se dejaron 65 segundos entre escalones. El script usó `sleep(2)`. Se registran como prueba con el agente real, según el objetivo de esta ejecución; la salida de k6 no muestra por sí sola el campo `modo` de `/health`.

| VUs | Iteraciones por VU | Peticiones | Duración HTTP media | Mediana HTTP | p95 HTTP | Máxima HTTP | Fallidas | Checks HTTP 200 | Duración total |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 2 | 2 | 6,30 s | 6,30 s | 8,14 s | 8,34 s | 0 (0 %) | 2/2 | 16,7 s |
| 2 | 2 | 4 | 8,29 s | 8,16 s | 14,70 s | 14,90 s | 0 (0 %) | 4/4 | 20,9 s |
| 4 | 2 | 8 | 6,12 s | 6,16 s | 10,87 s | 11,16 s | 0 (0 %) | 8/8 | 16,7 s |

Las tres ejecuciones pasaron los umbrales configurados (`p(95)<90s` y fallos inferiores al 1 %). Se completaron **14 de 14 peticiones con HTTP 200**, sin iteraciones interrumpidas. La duración de iteración incluye la pausa de dos segundos del script; `http_req_duration` no la incluye.

### Lectura provisional

- En esta ejecución breve, el endpoint completó hasta ocho peticiones con cuatro VUs y no registró errores. El p95 más alto fue 14,70 s con dos VUs; con cuatro VUs fue 10,87 s, así que la latencia no aumentó de forma monotónica con el número de VUs.
- Son solo 2, 4 y 8 muestras por escalón. Estos percentiles son descriptivos y no permiten estimar con precisión el p95 ni establecer una capacidad sostenida o un máximo.
- El resultado aporta una referencia de latencia para el agente real en Free, pero no identifica un límite de CPU o PostgreSQL ni permite extrapolar a los planes de pago o a un número de usuarios activos.

---

## Resultados de la cuarta prueba: ráfagas y VUs constantes con agente real

Resultados incorporados el **29 de noviembre de 2026**. Las pruebas se ejecutaron en Free con `RATE_LIMIT_PER_MINUTE=240` y `sleep(2)`. Se registran como modo real según el objetivo de la prueba; la salida de k6 no incluye por sí sola el valor de `modo` de `/health`.

### Paso 1: una petición por VU

Cada VU ejecutó una única iteración, generando una ráfaga inicial de peticiones concurrentes.

| VUs | Peticiones | Duración HTTP media | Mediana HTTP | p95 HTTP | Máxima HTTP | Fallidas | Checks HTTP 200 | Duración total |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 6 | 6 | 47,20 s | 46,89 s | 48,80 s | 49,33 s | 0 (0 %) | 6/6 | 51,4 s |
| 8 | 8 | 10,46 s | 10,60 s | 10,90 s | 10,96 s | 0 (0 %) | 8/8 | 13,0 s |

### Paso 2: VUs constantes durante 30 segundos

| VUs | Duración configurada | Peticiones | Tasa observada aprox. | Duración HTTP media | Mediana HTTP | p95 HTTP | Máxima HTTP | Fallidas | Checks HTTP 200 | Duración total |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 4 | 30 s | 20 | 34,8/min | 4,74 s | 4,65 s | 5,64 s | 5,72 s | 0 (0 %) | 20/20 | 34,5 s |
| 6 | 30 s | 24 | 43,3/min | 5,97 s | 5,67 s | 8,00 s | 8,11 s | 0 (0 %) | 24/24 | 33,3 s |
| 8 | 30 s | 24 | 44,2/min | 8,66 s | 8,60 s | 9,64 s | 9,66 s | 0 (0 %) | 24/24 | 32,6 s |

En los cinco escalones se completaron **82 de 82 peticiones con HTTP 200**, sin fallos ni iteraciones interrumpidas. Todos pasaron los umbrales configurados (`p(95)<90s` y fallos inferiores al 1 %). La duración real de cada prueba por tiempo incluye la espera de k6 para cerrar iteraciones pendientes.

### Lectura provisional

- En las pruebas constantes, el caudal pasó de unas 34,8 peticiones/min con 4 VUs a 43,3 con 6, pero apenas subió a 44,2 con 8. Al mismo tiempo, la media y el p95 aumentaron de 6 a 8 VUs. Es una señal de rendimiento marginal decreciente, no una confirmación de saturación.
- Las ráfagas muestran variabilidad elevada: el p95 fue 48,8 s con 6 VUs y 10,9 s con 8. Como no hubo errores y el comportamiento no es monotónico, no se puede atribuir la diferencia a CPU o PostgreSQL; pueden influir Gemini u otras dependencias.
- Free completó una carga constante de 8 VUs durante 30 segundos y 24 peticiones, con p95 de 9,64 s y sin errores. Es el mayor nivel probado, no el límite máximo ni una garantía de capacidad sostenida.
- `RATE_LIMIT_PER_MINUTE=240` quitó el límite normal de la aplicación de esta prueba. Los resultados no representan el caudal efectivo cuando se restaura el valor predeterminado de 30 peticiones/minuto. No se midieron CPU ni RAM en Render Free.
