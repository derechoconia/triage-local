# Triage local de denuncias

Demo para ordenar denuncias por prioridad con modelos de inteligencia artificial que corren **en tu propia computadora**, a través de [LM Studio](https://lmstudio.ai). La IA propone un orden y explica de dónde sale. Quien decide es siempre una persona.

Una sola página, que se usa en línea o se baja y se abre con doble clic. No pide cuenta y las denuncias no viajan a ningún lado: la página solo habla con LM Studio, en la misma computadora.

**[Usarla en línea](https://derechoconia.ar/triage-local)** · **[Descargar el archivo](https://github.com/derechoconia/triage-local/raw/main/triage-local-jevstyle.html)** (unos 50 KB) para usarla sin conexión

> **Avisos importantes**
>
> - **Proyecto personal, no institucional.** Es un desarrollo propio del autor. No es una herramienta oficial de ningún organismo, ni está avalada o revisada por ninguno.
> - **Es una demo, no un sistema en producción.** Sirve para estudiar y discutir cómo podría funcionar un triage asistido. Las preguntas y los puntos de la tabla de prioridades son valores de ejemplo, no el criterio de ningún organismo.
> - **Pensada para que otros la sigan desarrollando.** Es un punto de partida abierto: cualquiera puede tomarla, cambiar las preguntas y los puntos, y adaptarla a su propio ámbito (ver «Cómo seguir desarrollándola»).
> - **Usá solo datos ficticios.** Aunque nada sale de tu computadora, la demo no está pensada para denuncias reales.
> - **No reemplaza el criterio profesional.** La prioridad es una propuesta. La decide y la firma una persona.
> - **Sin garantía.** Se distribuye con licencia MIT, «tal cual», sin garantía de ningún tipo.

---

## Cómo funciona

La demo combina dos modelos chicos, cada uno con una tarea, y deja la decisión final en manos de una persona. Es la idea de los dos sistemas de pensamiento: uno rápido y automático (Sistema 1) y otro lento y deliberado (Sistema 2).

1. **Traductor (solo en el modo completo).** Un modelo de lenguaje común (por ejemplo, Gemma 4) pasa la denuncia a un inglés neutro y ordenado. Respeta los hechos, no agrega calificaciones jurídicas y marca en castellano lo que no queda claro. Se traduce porque el decisor fue entrenado en inglés. En el modo liviano este paso no existe y el decisor lee el castellano directamente (ver «Dos modos»).
2. **Decisor (Sistema 1).** Un modelo de decisión de la familia Jev-Style no escribe texto: lee la denuncia, una pregunta y una lista de opciones, y devuelve **la probabilidad de cada opción**. Responde once preguntas:
   - Delito principal (amenazas, lesiones, delito sexual, robo o hurto, hostigamiento o acoso, daños, otro).
   - Gravedad de las lesiones (de 0 a 3).
   - ¿La víctima es menor de 18?
   - ¿Surge del texto que la víctima es mujer o niña?
   - ¿El denunciado es pareja o expareja de la propia víctima?
   - ¿Usó o exhibió un arma?
   - ¿Usó otro objeto para lastimar o amenazar (un cinturón, un palo, una botella)?
   - ¿Hubo amenaza de muerte o riesgo para la vida?
   - ¿Incumplió una medida de protección o prohibición de acercamiento?
   - ¿Había niños presentes o como testigos?
   - ¿Hay hechos anteriores del mismo denunciado contra la misma víctima?
3. **Cálculo de la prioridad.** Las respuestas suman puntos según una tabla visible y editable. El total da la prioridad: baja, media, alta o muy alta. No hay nada oculto: cada punto figura con su motivo.
4. **Supervisión humana (Sistema 2).** La página muestra la prioridad, de dónde sale y, sobre todo, **dónde duda la IA**:
   - Cuando la probabilidad de una respuesta es baja.
   - Cuando un dato dudoso cambiaría la prioridad si la respuesta fuera la contraria («si la víctima fuera menor, la prioridad sería alta»).
   - Cuando hay una posible víctima vulnerable (menor de edad, o mujer en un posible contexto de violencia de género), una posible amenaza de muerte o un incumplimiento de una medida de protección, y la prioridad quedó baja o media: en esos casos la revisión es obligatoria.
   - Cuando el traductor marcó puntos poco claros.

### Dos modos

| | Completo (recomendado) | Liviano |
|---|---|---|
| Modelos | Traductor + decisor | Solo el decisor |
| Memoria | 16 GB | 8 GB |
| Tiempo por denuncia (notebook sin placa de video) | 15 a 20 s | unos 10 s |
| Puntos poco claros | Los marca el traductor | No hay |
| Errores | Menos | Más, sobre todo en relaciones entre personas, género y tipo de delito |

El decisor fue entrenado en inglés, pero el modelo del que parte (Qwen 3.5) es multilingüe y entiende bastante el castellano. Con los diez ejemplos, el modo liviano dio la misma prioridad que el completo en seis. En los otros cuatro:

- **Víctima distinta del denunciante:** dijo que la víctima era mujer (es un nene de 9 años), volvió a confundir al novio de la madre con la pareja de la víctima y subió de 8 a 12 puntos.
- **Robo con arma y registro coloquial:** no vio riesgo para la vida y bajaron de muy alta a alta. En el coloquial, además, vio lesiones leves que no hay.
- **Negación:** la tomó como hostigamiento (1 punto más, sigue baja).
- **Amenazas de expareja:** en este caso acertó mejor que el modo completo, que vio lesiones graves que no existen.

Por eso, el modo liviano agrega siempre una alerta para revisar con más cuidado esos puntos.

---

## Qué necesitás

- Una computadora con Windows, macOS o Linux. Para el **modo completo**, 16 GB de memoria o más: los dos modelos ocupan unos 8,5 GB mientras están cargados. Para el **modo liviano**, alcanza con 8 GB: solo se usa el decisor, de 2 GB.
- [LM Studio](https://lmstudio.ai), gratuito.
- Dos modelos, que se bajan una sola vez (unos 8 GB en total):

| Función | Modelo recomendado | Tamaño | Dónde está |
|---|---|---|---|
| Traductor | Gemma 4 E4B (Q4_K_M) | 6,3 GB | En LM Studio, buscá `gemma-4-e4b` |
| Decisor | Jev-Style Qwen3.5 2B Decision **v2**, archivo `Jev-Style-v2-Calibrated-Q8_0.gguf` | 2,0 GB | [Hugging Face](https://huggingface.co/chaoliangUNSW/Jev-Style-Qwen3.5-2B-Decision-v2-GGUF) |

Con menos memoria, el traductor Gemma 4 E2B (4,4 GB) también sirve, con traducciones algo menos precisas.

**Cargá solo los modelos del modo que uses.** Si LM Studio tiene más modelos cargados (por ejemplo, otra versión del decisor), la computadora se queda sin memoria y todo se vuelve muy lento. En la pestaña Developer, expulsá (*Eject*) los que no uses.

### Qué versión del decisor usar

La familia Jev-Style tiene varias versiones. **Solo la v1 y la v2 funcionan en LM Studio**, porque devuelven la decisión como la probabilidad de una letra (A, B, C…), que LM Studio sabe informar. Las versiones más nuevas (v3, v4 y v4.2) y los modelos Nexus «SystemOne-Jev» leen la decisión de otra manera y necesitan un programa propio: LM Studio los carga, pero no puede obtener sus decisiones. La página los detecta y avisa.

| Versión | ¿Funciona en LM Studio? | Aciertos en las pruebas del autor del modelo |
|---|---|---|
| v1 | Sí | 76,7 % |
| **v2** (recomendada) | **Sí** | **81,2 %** |
| v3, v4, v4.2 | No (requieren su propio programa) | — |

Usá siempre la versión **GGUF**. La versión MLX (para Mac) no devuelve probabilidades.

---

## Cómo se pone en marcha

### 1. Bajar los modelos

**Traductor.** En LM Studio, abrí la búsqueda (la lupa), escribí `gemma-4-e4b` y bajá la versión Q4_K_M.

**Decisor.** También desde la lupa de LM Studio: pegá `chaoliangUNSW/Jev-Style-Qwen3.5-2B-Decision-v2-GGUF` y elegí el archivo **Q8_0**. Si no aparece, bajá el archivo `Jev-Style-v2-Calibrated-Q8_0.gguf` desde [Hugging Face](https://huggingface.co/chaoliangUNSW/Jev-Style-Qwen3.5-2B-Decision-v2-GGUF/tree/main) y copialo a la carpeta de modelos de LM Studio, dentro de una subcarpeta `chaoliangUNSW/Jev-Style-Qwen3.5-2B-Decision-v2-GGUF`. En Windows, esa carpeta es `C:\Users\<tu usuario>\.lmstudio\models`.

### 2. Encender el servidor

1. En LM Studio, entrá a la pestaña **Developer**.
2. Cargá los dos modelos (botón **Select a model to load**, una vez cada uno).
3. Encendé el servidor (**Status: Running**).
4. En **Settings** del servidor, activá **Enable CORS**. Sin esto, el navegador no deja que la página hable con LM Studio. Dejá desactivada **Serve on Local Network** (ver «Cuidá la conexión con LM Studio»).

Si preferís la consola, con la herramienta `lms` de LM Studio:

```powershell
lms server start --cors
```

```powershell
lms load gemma-4-e4b -y
```

```powershell
lms load jev-style-qwen3.5-2b-decision-v2 -y
```

(El nombre exacto del decisor es el que muestra `lms ls`.)

### 3. Abrir la página

Hay dos maneras:

- **En línea:** desde [derechoconia.ar/triage-local](https://derechoconia.ar/triage-local). La página se descarga una vez (como en cualquier sitio, el servidor registra la visita) y después habla solo con LM Studio. La primera vez que toques **Detectar modelos**, Chrome o Edge preguntan si el sitio puede acceder a dispositivos de tu red local: tocá **Permitir**, porque así llega a LM Studio en tu computadora. Si tu navegador no conecta, usá el archivo descargado.
- **Sin conexión:** bajá `triage-local-jevstyle.html` y abrilo con doble clic.

Después:

1. Abrí la página.
2. En el paso 0, tocá **Detectar modelos**. La página elige sola el traductor y el decisor. Si encuentra una versión del decisor que no funciona, lo avisa.
3. Tocá **Probar decisor**. Tiene que decir «Funciona» y una probabilidad alta de reseña positiva.

---

## Cómo se usa

### Paso 1. Denuncia

Pegá la denuncia tal como llegó, sin corregir, o cargá uno de los ejemplos ficticios. Tocá **Analizar en esta computadora**. En una computadora sin placa de video dedicada tarda alrededor de medio minuto: la traducción es lo más lento.

El modo se elige en el paso 0. Si al detectar los modelos no hay ningún traductor cargado, la página pasa sola al modo liviano y lo avisa.

La casilla **Dejar que el traductor razone** le permite a Gemma 4 «pensar» antes de traducir. En las pruebas, eso multiplicó por diez el tiempo (de 13 a más de 100 segundos) sin mejorar la traducción, por eso viene apagada.

**Borrar todo** vacía todos los campos de la página.

### Paso 2. Lo que leyó el decisor

- **Texto analizado**: la traducción al inglés. Si tiene un error, corregila a mano y tocá **Volver a decidir con este texto**.
- **Puntos poco claros**: lo que el traductor no pudo resolver. Conviene leerlos siempre.
- **Instrucciones del traductor**: se pueden ver y modificar. Los cambios duran mientras la página esté abierta.
- **Respuestas crudas del decisor**: las probabilidades de cada opción, tal como salieron.

### Paso 3. Supervisión humana

- La **prioridad** propuesta, con los puntos.
- Las **alertas para el supervisor**: dudas de la IA, datos que podrían cambiar la prioridad y posibles víctimas vulnerables.
- **Cómo se llegó a la prioridad**: cada punto sumado, con su motivo y la probabilidad que lo respaldó.
- **Respuestas del decisor**: las once respuestas con su grado de certeza.
- **Copiar resumen**: copia todo en texto, para pegarlo en un informe o en una planilla.

### Tabla de prioridades

Todos los puntos y umbrales se pueden cambiar. La prioridad se recalcula en el momento, sin volver a consultar a la IA. Los valores que trae son de ejemplo:

| Concepto | Puntos |
|---|---|
| Amenazas · Lesiones · Robo o hurto · Hostigamiento o acoso | 2 |
| Delito sexual | 5 |
| Daños · Otro, o no surge claro | 1 |
| Por cada nivel de gravedad de las lesiones (0 a 3) | 1 |
| Víctima menor de 18 | 3 |
| Posible contexto de género (víctima mujer y denunciado pareja o expareja) | 2 |
| Uso o exhibición de arma | 3 |
| Uso de otro objeto para lastimar o amenazar (solo si no hubo arma) | 2 |
| Amenaza de muerte o riesgo para la vida | 3 |
| Incumplimiento de una medida de protección | 2 |
| Niños presentes o testigos | 1 |
| Hechos anteriores del mismo denunciado | 1 |

| Prioridad | Desde |
|---|---|
| Muy alta | 8 puntos |
| Alta | 5 puntos |
| Media | 3 puntos |
| Baja | menos de 3 |

Un dato cuenta como «sí» desde una probabilidad de 0,50. La IA «duda» cuando la opción elegida tiene menos de 0,60, o cuando un dato sí/no queda entre 0,30 y 0,70.

### Resultados de las pruebas

Estas son las prioridades que dieron los diez ejemplos, con Gemma 4 E4B como traductor y el decisor v2 Q8_0, en una notebook con procesador Intel Core Ultra 7 sin placa de video dedicada y con la tabla de puntos de ejemplo:

| Ejemplo | Prioridad | Puntos | Alertas | Tiempo |
|---|---|---|---|---|
| Amenazas de expareja | Muy alta | 14 | 1 (gravedad de las lesiones) | 20 s |
| Lesiones a una menor | Alta | 7 | 1 (¿niños presentes?) | 16 s |
| Robo con arma | Muy alta | 8 | 1 (¿riesgo para la vida?) | 15 s |
| Caso dudoso | Baja | 2 | 1 (¿hechos anteriores?) | 16 s |
| Negación | Baja | 1 | 1 (delito principal) | 15 s |
| Víctima distinta del denunciante | Muy alta | 8 | — | 14 s |
| Minimización | Alta | 7 | — | 18 s |
| Género no explícito | Alta | 7 | 1 (delito principal) | 12 s |
| Escrito formal | Alta | 7 | 2 (delito principal; ¿víctimas menores?) | 18 s |
| Registro coloquial | Muy alta | 8 | 2 (lesiones; ¿riesgo para la vida?) | 16 s |

Las alertas aparecen en los casos discutibles. Un ejemplo para pensar: en los dos robos, el decisor ve «riesgo para la vida» en el arma apoyada en el cuerpo, con una probabilidad apenas mayor a 0,50, y eso los lleva a prioridad muy alta, igual que una amenaza de muerte de la expareja. La página lo marca como dato dudoso. Si eso no te parece bien, se resuelve en la tabla de puntos o en la redacción de la pregunta: es una decisión de criterio, no un error técnico.

### Cómo cambiaron las preguntas

| Ejemplo | Preguntas v2 | Preguntas v3 | Por qué |
|---|---|---|---|
| Género no explícito («me va a prender fuego la casa conmigo adentro») | Media | Alta | Ahora cuenta la amenaza de muerte |
| Escrito formal | Media | Alta | Ahora cuentan la prohibición de acercamiento incumplida y los niños testigos |
| Víctima distinta del denunciante | Alta | Muy alta | El cinturón ya no queda en duda: cuenta como objeto usado para lastimar |
| Robo con arma · Registro coloquial | Alta | Muy alta | El decisor ve riesgo para la vida (dato dudoso, para discutir) |

Además, la pregunta «víctima mujer» se redactó de nuevo porque el decisor respondía que sí aunque nada lo indicara. En el ejemplo coloquial, sin ningún indicio de género, bajó de 0,78 a 0,23, y en el de la hija de 12 años, que antes respondía mal, subió de 0,11 a 0,70.

---

## Sobre los ejemplos

Los ejemplos ficticios están **bien escritos a propósito**. La dificultad de cada uno está en el contenido, no en la forma:

| Ejemplo | Qué pone a prueba |
|---|---|
| Amenazas de expareja | Amenaza con cuchillo, hechos anteriores, género que surge del texto («asustada», «con él») |
| Lesiones a una menor | Víctima menor de edad, distinta de quien denuncia, con atención médica |
| Robo con arma | Arma sin lesiones |
| Caso dudoso | Hechos que pueden ser o no una amenaza |
| Negación | La denuncia dice lo que **no** pasó («no me pegó ni tenía nada en la mano») |
| Víctima distinta del denunciante | Quien denuncia es la abuela; la víctima es un niño de 9 años |
| Minimización | Quien denuncia le quita gravedad a un hecho grave y reiterado |
| Género no explícito | El género del denunciado no surge del texto |
| Escrito formal | Lenguaje de escrito judicial, prohibición de acercamiento, niños como testigos |
| Registro coloquial | Lenguaje cotidiano («laburo», «fierro»), bien escrito |

Una versión anterior traía ejemplos con faltas de ortografía. Se reemplazaron porque transmitían la idea de que quien denuncia escribe mal, que es un prejuicio y no un dato. El traductor sigue entendiendo errores de tipeo, abreviaturas y lenguaje coloquial, porque las denuncias reales llegan de todas las formas: escritas con cuidado, dictadas, apuradas, por personas de todas las edades y niveles de instrucción.

---

## Qué pasa con tus datos

| Etapa | Dónde ocurre | Sale algo de tu computadora |
|---|---|---|
| Escribir o pegar la denuncia | En la memoria del navegador | No |
| Traducción | En LM Studio, en tu computadora | No |
| Decisiones | En LM Studio, en tu computadora | No |
| Cálculo de la prioridad | En el navegador | No |
| **Borrar todo** o cerrar la pestaña | Se borra todo de la página | — |

**La página solo puede conectarse a tu propia computadora.** Al principio del archivo hay una política de seguridad (`Content-Security-Policy`) que le indica al navegador que bloquee cualquier conexión que no sea a `localhost` o `127.0.0.1`. Aunque alguien cambiara la dirección de LM Studio por la de un servidor de internet, el navegador no dejaría salir nada. Vale también para la versión en línea: el sitio agrega su script de estadísticas de visitas, pero esa misma política lo bloquea y no llega a cargarse.

**LM Studio guarda registros.** En la pestaña Developer, LM Studio puede mostrar y guardar las consultas que recibe. Quedan en tu computadora, pero conviene saberlo.

---

## Cómo comprobar la privacidad vos mismo

### Prueba 1. Sin internet

1. Con LM Studio y los modelos ya bajados, desconectá el wifi (o el cable).
2. Abrí la página y analizá un ejemplo.

Funciona igual, porque nada necesita la red.

### Prueba 2. Mirar el tráfico de red

1. Abrí la página y apretá **F12**.
2. Elegí la pestaña **Red** (o **Network**).
3. Analizá un ejemplo.

Solo vas a ver conexiones a `localhost:1234`, que es LM Studio en tu propia computadora.

### Prueba 3. Revisar el código

Todo el código está en el archivo HTML, sin librerías externas. La línea `connect-src http://localhost:* http://127.0.0.1:*` de la política de seguridad es la que limita las conexiones.

---

## Recomendaciones de uso seguro

- **Corrector ortográfico mejorado.** El modo «mejorado» de Chrome y el corrector de Microsoft en Edge revisan en la nube lo que escribís. La página desactiva el corrector en todos sus campos.
- **Asistentes de IA del navegador** (Gemini en Chrome, Copilot en Edge). No los uses con la página abierta.
- **Extensiones.** Algunas pueden leer el contenido de las páginas. Quitá las que no reconozcas.
- **Copiar resumen.** Lo que copiás queda en el portapapeles hasta que copies otra cosa. Si tu portapapeles se sincroniza entre dispositivos (Windows lo permite), desactivalo.

### Cuidá la conexión con LM Studio

La página es segura, pero la seguridad de LM Studio depende de cómo lo configures en tu computadora. Antes de usarla, revisá:

- **Que el servidor atienda solo a tu computadora.** En la pestaña Developer, en **Settings** del servidor, dejá desactivada la opción **Serve on Local Network**. Si está activada, cualquier equipo de tu misma red (por ejemplo, el wifi de una oficina o de un bar) puede usar tus modelos.
- **Que el servidor no quede encendido de más.** Con **Enable CORS** activado, mientras el servidor está encendido cualquier página que abras en el navegador podría intentar hablar con LM Studio, no solo esta. Encendelo cuando vayas a usar la demo y apagalo al terminar (botón **Status** en Developer, o `lms server stop` en la consola).
- **El permiso del navegador.** Si usaste la versión en línea y le diste permiso a derechoconia.ar para acceder a tu red local, podés quitarlo cuando quieras: tocá el ícono a la izquierda de la dirección, en la barra del navegador.

**Si no estás seguro de cómo hacerlo, consultalo con un asistente de IA** (Claude, ChatGPT, Gemini u otro). Las opciones de LM Studio cambian de nombre y de lugar entre versiones, y el asistente puede guiarte paso a paso con la tuya. Por ejemplo:

> Tengo LM Studio [tu versión] en [Windows / macOS / Linux]. Quiero usar su servidor local solo desde mi propia computadora, con CORS activado para una página web. Guiame paso a paso para comprobar que el servidor no quede expuesto a otros equipos de la red, y decime cómo encenderlo y apagarlo.

No le pegues al asistente denuncias ni datos personales: la consulta es solo sobre la configuración.

---

## Limitaciones

- **Es una demo.** Las once preguntas y la tabla de puntos son un ejemplo para discutir, no un protocolo validado.
- **El decisor fue entrenado en inglés.** Por eso se traduce. Una mala traducción lleva a una mala decisión: revisá siempre el paso 2.
- **El decisor es chico** (2.000 millones de parámetros). Se equivoca, sobre todo con negaciones, ironía y relatos confusos. Por eso la página muestra las probabilidades y las dudas.
- **Largo de la denuncia.** El decisor lee hasta unos 1.024 tokens por pregunta (unas 700 palabras en inglés). Con textos más largos, la página avisa.
- **«Víctima mujer»** depende de que el género surja del texto. Con la primera redacción, el decisor respondía que sí aunque nada lo indicara. La redacción actual lo corrige en los ejemplos, pero conviene revisarlo.
- **Algunos datos se superponen.** Un arma apoyada en el cuerpo puede contar a la vez como «arma» y como «riesgo para la vida». Puede ser lo buscado o no: depende del criterio de quien la use.
- **Relaciones indirectas.** El decisor puede confundir «el novio de la madre de la víctima» con «la pareja de la víctima». La pregunta está redactada para evitarlo y la duda queda marcada, pero hay que revisarla.
- **El orden de prioridades es un criterio de política criminal.** Lo define la institución, no la herramienta.

---

## Cómo seguir desarrollándola

Todo está en un solo archivo HTML, sin librerías ni pasos de compilación. Lo que más conviene adaptar está al principio del primer `<script>`:

- **`QUESTIONS`**: las preguntas, en inglés. Hay tres tipos: `choice` (elegir una opción), `score` (niveles ordenados de menor a mayor) y `noul` (sí o no). Cada pregunta nueva necesita su etiqueta en castellano en `LABELS_ES`.
- **`DEFAULT_WEIGHTS`** y la función **`scoreCase`**: los puntos y cómo se suman.
- **`TRANSLATOR_PROMPT`**: las instrucciones del traductor.
- **`EXAMPLES`** (en el segundo `<script>`): los ejemplos ficticios.

Consejos que surgieron de las pruebas:

1. **Probá cada redacción con varios ejemplos antes de adoptarla.** Pequeños cambios de palabras mueven mucho las probabilidades. «The victim is a woman» y «The text explicitly shows that the victim is a woman or a girl» dieron resultados muy distintos.
2. **Preguntas cortas y concretas.** Separar «arma de fuego o blanca» de «otros objetos» en una sola pregunta empeoró los resultados; funcionó mejor dejar «arma» y agregar otra pregunta para los objetos.
3. **Cuando cambies las preguntas, cambiá `QUESTIONS_VERSION`.** Figura en cada resultado y permite saber con qué preguntas se calculó.
4. **Cada pregunta suma menos de un segundo** en una computadora sin placa de video.

Las preguntas sirven para cualquier ámbito donde haya que ordenar textos por prioridad: reclamos de consumidores, consultas de un servicio jurídico gratuito, denuncias administrativas o pedidos de acceso a la información.

---

## Historial

**Página 1.3 · preguntas v3-local**
- Dos modos: completo (traductor + decisor) y liviano (solo el decisor, que lee el castellano). El modo liviano funciona con 8 GB de memoria y siempre agrega una alerta.

**Página 1.2 · preguntas v3-local**
- Cuatro preguntas nuevas: amenaza de muerte o riesgo para la vida, incumplimiento de una medida de protección, niños presentes o testigos, y uso de otro objeto para lastimar o amenazar.
- Dos delitos nuevos en la lista: hostigamiento o acoso, y daños.
- Pregunta «víctima mujer» redactada de nuevo para que responda según el texto.
- Revisión obligatoria también ante una posible amenaza de muerte o un incumplimiento de una medida de protección con prioridad baja o media.
- Textos de la página sin referencias a un organismo en particular.

**Página 1.1 · preguntas v2-local**
- El decisor recomendado pasa a ser Jev-Style v2. La página detecta las versiones que no funcionan en LM Studio (v3, v4, v4.2) y lo avisa.
- Ejemplos reescritos sin faltas de ortografía, y dos nuevos: escrito formal y registro coloquial.
- Traductor sin razonamiento por defecto: de unos 100 a unos 12 segundos.
- Instrucciones del traductor más precisas: siempre en tercera persona, relaciones desde el punto de vista de quien denuncia, modismos por su sentido, y conserva minimizaciones y negaciones.
- Pregunta «pareja o expareja» redactada de nuevo para no confundir parejas de terceros.
- Política de seguridad que solo permite conexiones a la propia computadora, corrector ortográfico desactivado y botones **Borrar todo** y **Copiar resumen**.

**Página 1.0 · preguntas v1-local**
- Versión inicial.

---

## Créditos y licencia

- Decisor: [Jev-Style Qwen3.5 2B Decision v2](https://huggingface.co/chaoliangUNSW/Jev-Style-Qwen3.5-2B-Decision-v2-GGUF), de Chaoliang Yan (licencia Apache 2.0), basado en Qwen3.5-2B-Base. Es un proyecto independiente, sin relación con TypeSafe.
- Traductor sugerido: [Gemma 4](https://ai.google.dev/gemma), de Google, con su propia licencia. Sirve cualquier modelo que LM Studio pueda cargar y que devuelva JSON.
- Servidor local: [LM Studio](https://lmstudio.ai).
- Los modelos no se distribuyen con este repositorio: cada uno se baja de su fuente, con su propia licencia.
- El código de esta página se distribuye con **licencia MIT** (ver [LICENSE](LICENSE)).

## Versión publicada

| Archivo | Fecha | Huella SHA-256 |
|---|---|---|
| `triage-local-jevstyle.html` | 09/12/2026 | `b1d30b80a7f114b005047d432c4c0da2e682f70e876e862ac07a88a52cc5fa32` |

Para comprobar que el archivo es el original, en Windows abrí PowerShell en la carpeta del archivo y escribí `Get-FileHash triage-local-jevstyle.html`. El código tiene que ser igual al publicado.

Desarrollada por **@derechoconia** (Instagram, X, TikTok) · [derechoconia.ar](https://derechoconia.ar), con la asistencia de **Claude Opus 5.5** ([Anthropic](https://www.anthropic.com)) en el código y la documentación.
