<h1 align="center">Scientific QA Evidence</h1>

<p align="center"><b>Una auditoría independiente, con métodos de QA de software, de las demostraciones en Lean que OpenAI publicó sobre las ecuaciones de Navier–Stokes y de Euler.</b><br>La matemática es de OpenAI. Este repositorio la comprueba y deja esa comprobación lista para que cualquiera la repita.</p>

<p align="center"><a href="https://doi.org/10.5281/zenodo.23925749"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.23925749.svg" alt="DOI"></a> <a href="https://github.com/criguex/scientific-qa-evidence/actions/workflows/verify.yml"><img src="https://github.com/criguex/scientific-qa-evidence/actions/workflows/verify.yml/badge.svg" alt="verify"></a></p>

<p align="center"><img src="docs/assets/mutants-preview.gif" width="540" alt="Animación: seis cambios de un símbolo en el enunciado del desafío de OpenAI, cada uno rechazado por Comparator, y un control de solo comentario que es aceptado"></p>

<p align="center"><sub><b>La idea central en 20 segundos.</b> La prueba de OpenAI nunca se toca. Cambio un símbolo del enunciado que debe demostrar, seis veces, y el verificador rechaza cada cambio; un cambio solo en un comentario es aceptado. La animación se dibuja con los resultados registrados (<a href="evidence/formal/cd-validation/mutants/">diffs y logs de los mutantes</a>). Que rechace solo significa «el enunciado cambió», no «el enunciado cambiado es falso». Los textos de la animación están en inglés.</sub></p>

<p align="center"><b><a href="https://criguex.github.io/scientific-qa-evidence/">Página pública</a></b> · <b><a href="#compruébalo-tú-en-cinco-minutos">Compruébalo en 5 minutos</a></b> · <a href="#la-evidencia-animada">Animaciones</a> · <a href="docs/GLOSSARY.es.md">Glosario</a> · <a href="CLAIMS.es.md">Cada afirmación con su evidencia</a> · <a href="docs/DETAILS.es.md">Informe detallado</a> · <a href="README.md">Read in English</a></p>

Por **Cristian Guerra Gómez**, ingeniero de QA de software, Medellín, Colombia · [ORCID 0009-0001-7189-5214](https://orcid.org/0009-0001-7189-5214) · [@criguex](https://github.com/criguex)

## En un minuto

**Qué demostró OpenAI.** En 2026 OpenAI publicó demostraciones, verificadas con el asistente de pruebas Lean, de que las ecuaciones de Navier–Stokes **con fuerza externa** pueden romperse: hay datos iniciales y fuerzas suaves para los que no existe una solución suave para todo tiempo. En el problema oficial del Instituto Clay de Matemáticas son las alternativas (C) y (D). OpenAI también demostró una singularidad en tiempo finito para las ecuaciones de Euler.

**Quién lo revisó.** Soy probador de software, no matemático. Revisé esas demostraciones como revisaría una versión importante de un software.

**Explicado para alguien de 10 años.** Las ecuaciones de Navier–Stokes describen cómo se mueven el agua y el aire. Lean es un programa que revisa una demostración paso a paso, como un profesor muy estricto. Mi trabajo fue revisar al profesor y al examen, no resolver el examen.

| Qué hice | En palabras de todos los días |
| --- | --- |
| Recompilé las demostraciones desde una versión fija y las volví a verificar con herramientas independientes. | Pedirles a otros profesores que vuelvan a calificar el mismo examen. |
| Cambié el enunciado a propósito, para confirmar que las comprobaciones lo notan. | Un simulacro de incendio: se activa la alarma a propósito para ver que suena. |
| Escribí en Lean el texto del propio Instituto Clay y demostré que los teoremas de OpenAI lo implican. | Asegurarse de que la respuesta sea a la pregunta que de verdad se hizo. |
| Registré cada comando, versión, hash y código de salida, incluidos mis propios errores. | La caja negra de un avión: cualquiera puede reproducir lo que pasó. |

> [!IMPORTANT]
> **Resultado: no encontré ningún defecto dentro de este alcance.** Eso no es una certificación. Faltan dos cosas: que un experto revise mi transcripción a Lean del texto de Clay, y que alguien distinto a mí recompile las demostraciones en Lean.
>
> **Qué no es.** No es matemática nueva ni una solución del problema del milenio: el problema sin fuerza externa, las alternativas (A) y (B) de Clay, sigue abierto. Todavía no lo ha revisado nadie con formación matemática.

> [!NOTE]
> **Otros revisaron estas demostraciones antes que yo, y eso es bueno.** El 8 de septiembre de 2026, Sebastián Rodrigo compiló el paquete de OpenAI, corrió Comparator y reportó solo los tres axiomas estándar ([Zulip de Lean](https://leanprover.zulipchat.com/#narrow/channel/113488-general/topic/Independent.20verification.20of.20OpenAI.20NavierStokesAndEuler), [repositorio](https://github.com/elmismisimoxhunca/NavierStokes-OpenAI-Verification)). Joachim Breitner contó que con-leche, el revisor de Lean con prueba de consistencia, acepta la prueba de Navier-Stokes ([Zulip de Lean](https://leanprover.zulipchat.com/#narrow/channel/113488-general/topic/con-leche.2C.20a.20lean.20checker.20with.20a.20proof.20of.20consistency)). Bastounis, Circelli y Hansen sostienen que la verificación en Lean no garantiza por sí sola que la prueba siga el artículo escrito ([arXiv:2610.08144](https://arxiv.org/abs/2610.08144)).
>
> Este repositorio empezó el 20 de octubre de 2026 y no da un veredicto nuevo. Lo que aporta es el **método y la reproducibilidad**: cómo revisar una prueba formal como se revisa una entrega de software, y cómo mostrarlo para que cualquiera lo repita. Las pruebas se escriben antes de correrlas, el enunciado se cambia a propósito para demostrar que los controles lo notan, el puente con el texto de Clay se demuestra en Lean, cada corrida deja un recibo sellado, un comando imprime una huella y mis errores quedan en la bitácora.

## Compruébalo tú en cinco minutos

1. Instala [Python](https://www.python.org/downloads/) 3.9 o más reciente.
2. [Descarga este repositorio en ZIP](https://github.com/criguex/scientific-qa-evidence/archive/refs/heads/main.zip) y descomprímelo.
3. Abre una terminal en esa carpeta y ejecuta:

   ```sh
   python verificar.py
   ```

   En Mac o Linux puede ser `python3 verificar.py`. En menos de un minuto corre seis comprobaciones y muestra OK o FALLA en cada una.

   Al final entrega una **huella** corta. Si tu huella coincide con la de otra persona para la misma versión de los datos, a los dos les dio exactamente lo mismo.

   Referencia de la versión actual de los datos (`c8edd482375d`): huella **`5292-A47D-AFA5`**, la misma en mi Mac y en los equipos de GitHub con Ubuntu, macOS y Windows.

4. Cuéntame qué te dio, igual o distinto, con el [formulario de reproducción](https://github.com/criguex/scientific-qa-evidence/issues/new?template=reproduccion.yml). Un resultado distinto es igual de útil. Hasta ahora hay 4 reportes de 3 personas, y las tres me conocen ([reportes](evidence/reproductions/README.md)).

Las mismas comprobaciones corren en cada push en [GitHub Actions](.github/workflows/verify.yml). Los comandos uno por uno, las versiones y qué resultados se recalculan o solo se verifican por hash están en [docs/REPRODUCE.es.md](docs/REPRODUCE.es.md).

## Qué se comprobó

Respuestas cortas, en palabras simples. La respuesta completa de cada fila, con todas sus cifras, está en el [informe detallado](docs/DETAILS.es.md#qué-se-comprobó-completo).

| Pregunta | En palabras simples |
| --- | --- |
| ¿Compilan las demostraciones de OpenAI? | **Sí.** Cinco compilaciones desde la misma versión fijada (`f9e8bc5`). En las dos últimas, todas las dependencias de Lean se compilaron localmente. <br>→ [compilaciones](evidence/formal/cd-validation/README.es.md), [recompilación en la nube](evidence/lean-cloud-2026-10-23/README.md) |
| ¿Las aceptan verificadores independientes? | **Sí.** Tres implementaciones distintas del kernel dijeron que sí: el kernel de Lean, nanoda y lean4lean. Terminaron las 18 pruebas. Que coincidan no descarta errores que nadie conoce todavía. <br>→ [revalidación](evidence/formal/cd-validation/README.es.md), [port de versión](experiments/version-port/RESULTS.es.md) |
| ¿El enunciado verificado es el publicado? | **Sí.** Seis sabotajes de un símbolo fueron rechazados todos; un cambio solo en un comentario pasó, como debe ser. Las 18 declaraciones coinciden tras normalización textual; la resolución de nombres no se verificó. <br>→ [mutantes](evidence/formal/cd-validation/mutants/), [procedencia](evidence/formal/statement-provenance/README.es.md) |
| ¿Coincide con el texto del Instituto Clay? | **Casi.** De 16 cláusulas, 6 coinciden directamente, 9 coinciden mediante hechos estándar y 1 necesita una decisión humana. Mi copia en Lean del texto de Clay no la ha revisado nadie independiente. <br>→ [revisión de riesgos](evidence/formal/clay-lean-risk.es.md), [puentes](bridges/README.es.md) |
| ¿Qué significa que el verificador rechace algo? | Solo **«el enunciado cambió»**, no «el teorema es falso». <br>→ [controles con Mathlib](experiments/mathlib-controls/RESULTS.es.md) |
| ¿El procedimiento publicado revisa sus propios logs? | **No.** Un log cambiado pasó sin que lo notara; una comprobación contra hashes registrados al correr lo detectó. Es práctica estándar, mostrada como estudio de caso. <br>→ [revisión de recibos](experiments/receipt-check/RESULTS.es.md) |
| ¿Las pruebas numéricas detectan errores? | **En modelos de juguete, sí.** 27 PASS · 54 KILLED · 3 SURVIVED en cada equipo; las 54 variantes eliminadas son 51 comportamientos eliminados distintos. Modelos sintéticos: nada de esto es una medición empírica. <br>→ [evidencia numérica](evidence/README.es.md) |

Mis propios errores, encontrados y corregidos en público, están en el [informe detallado](docs/DETAILS.es.md#lo-que-encontramos) y en [FINDINGS.es.md](FINDINGS.es.md). [CLAIMS.es.md](CLAIMS.es.md) presenta cada afirmación con su evidencia y su limitación.

## La evidencia, animada

Trece escenas de evidencia y una escena ilustrativa. Cada una existe como GIF (abajo), como MP4 en 1080p y como página HTML interactiva. Las páginas HTML están en la página pública: [galería interactiva](https://criguex.github.io/scientific-qa-evidence/animations/). También funcionan sin conexión: descarga el repositorio y abre `animations/index.html` en un navegador. Los textos dentro de las animaciones están en inglés. Cómo está hecha cada escena, con sus ecuaciones y fuentes de datos: [guía de animaciones](animations/README.es.md).

<table>
<tr>
<td width="50%" valign="top"><img src="docs/assets/rerun-preview.gif" width="360" alt="Corridas de Comparator sobre cuatro compilaciones, todas aceptadas"><br><b>Recompilar y volver a verificar.</b> Comparator aceptó (C), (D) y Euler en las compilaciones B1 a B4. B3 había recibido en silencio 7 dependencias precompiladas; por eso existe B4 (sin caché). Una quinta compilación, B5, vino después y no está en esta escena.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/rerun.html">Interactiva</a> · <a href="docs/media/rerun.mp4">MP4</a> · <a href="evidence/formal/cd-validation/README.es.md">Evidencia</a></sub></td>
<td width="50%" valign="top"><img src="docs/assets/mutants-preview.gif" width="360" alt="Seis mutantes del enunciado rechazados y un control de solo comentario aceptado"><br><b>Cambiar el enunciado: debe ser rechazado.</b> Seis cambios de un símbolo, todos rechazados; un control de solo comentario, aceptado. Los mutantes con <code>f = 0</code> no dicen nada sobre (A) o (B).<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/mutants.html">Interactiva</a> · <a href="docs/media/mutants.mp4">MP4</a> · <a href="evidence/formal/cd-validation/mutants/">Evidencia</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/assets/replay-preview.gif" width="360" alt="Revisión del kernel desde cero y qué implementaciones del kernel revisaron las pruebas"><br><b>Revisar cada paso desde un entorno vacío.</b> <code>leanchecker --fresh</code> aceptó las dos soluciones; usa el kernel de Lean. <i>Desactualizada:</i> la escena dice que lean4lean no compiló; el 2026-11-24 se recompiló sobre v4.34.0-rc2 y aceptó las dos soluciones.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/replay.html">Interactiva</a> · <a href="docs/media/replay.mp4">MP4</a> · <a href="evidence/formal/cd-validation/logs/">Evidencia</a> · <a href="experiments/version-port/RESULTS.es.md">lean4lean</a></sub></td>
<td width="50%" valign="top"><img src="docs/assets/provenance-preview.gif" width="360" alt="El texto del desafío de OpenAI coincide con el enunciado público de DeepMind"><br><b>De dónde viene el enunciado.</b> Las 18 declaraciones de OpenAI coinciden con el enunciado público de Google DeepMind tras normalización textual; la resolución de nombres no se verificó.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/provenance.html">Interactiva</a> · <a href="docs/media/provenance.mp4">MP4</a> · <a href="evidence/formal/statement-provenance/README.es.md">Evidencia</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/assets/bridges-preview.gif" width="360" alt="Filas puente del teorema de OpenAI al texto de Clay y los cuatro teoremas K1"><br><b>Del teorema de OpenAI al texto de Clay.</b> Cada fila puente y los cuatro teoremas K1, solo con los axiomas estándar de Lean. Vale para mi transcripción literal de Clay, que nadie independiente ha revisado. La presión periódica (S7) sigue abierta y afecta solo a (D).<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/bridges.html">Interactiva</a> · <a href="docs/media/bridges.mp4">MP4</a> · <a href="evidence/formal/clay-lean-bridges.es.md">Evidencia</a></sub></td>
<td width="50%" valign="top"><img src="docs/assets/controls-preview.gif" width="360" alt="Once casos Mathlib: veredictos de Comparator, clases de la segunda vía y la guarda"><br><b>Un rechazo no es una refutación.</b> Con tres teoremas que Mathlib ya demuestra, Comparator rechazó los 8 enunciados cambiados, incluso los equivalentes. Una prueba aparte en Lean clasificó cada uno como equivalente, más débil o falso.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/controls.html">Interactiva</a> · <a href="docs/media/controls.mp4">MP4</a> · <a href="experiments/mathlib-controls/RESULTS.es.md">Evidencia</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/assets/experiment-preview.gif" width="360" alt="Fallos sembrados detectados por cada procedimiento y cuatro rondas de revisión"><br><b>Sembrar fallos a ciegas y ver quién los detecta.</b> El protocolo marca cuatro clases de fallo que una línea base simulada deja pasar. Cuatro rondas de revisión encontraron 17 problemas en el propio experimento. Fallos sembrados, no una tasa de detección del mundo real.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/experiment.html">Interactiva</a> · <a href="docs/media/experiment.mp4">MP4</a> · <a href="experiments/blind-faults/RESULTS.es.md">Evidencia</a></sub></td>
<td width="50%" valign="top"><img src="docs/assets/formal-preview.gif" width="360" alt="Valor de prueba base aceptado y mutación de tipo equivocado rechazada"><br><b>Cambiar el valor de la prueba, no el teorema.</b> Un valor de prueba equivocado a propósito: Lean lo rechaza por tipos que no coinciden. El rechazo de nanoda se deduce de su código fuente fijado; su estado en bruto sigue pendiente.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/formal.html">Interactiva</a> · <a href="docs/media/formal.mp4">MP4</a> · <a href="evidence/formal/kernel-mutation/">Evidencia</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/assets/campaign-preview.gif" width="360" alt="Clasificaciones de la campaña de mutación por máquina"><br><b>Las mismas 84 variantes en dos computadores.</b> 27 PASS · 54 KILLED · 3 SURVIVED por máquina, en macOS arm64 y Linux x86_64. Son 84 variantes pareadas, no 168 distintas.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/campaign.html">Interactiva</a> · <a href="docs/media/campaign.mp4">MP4</a> · <a href="evidence/numerical/paired/">Evidencia</a></sub></td>
<td width="50%" valign="top"><img src="docs/assets/rc-mutation.gif" width="360" alt="Comparación RC base y mutación"><br><b>Circuito RC: una mutación, una diferencia calculada.</b> Con la constante de tiempo duplicada termina en 3,884 V en vez de 4,751 V. Circuito sintético, no una medición de laboratorio.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/rc.html">Interactiva</a> · <a href="docs/media/rc.mp4">MP4</a> · <a href="evidence/numerical/fixtures/rc-tau-double.json">Evidencia</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/assets/chemistry-preview.gif" width="360" alt="Comparación de concentración de segundo orden a volumen fijo"><br><b>Química: tasa de reacción duplicada.</b> El mutante termina en 0,240 mol/L en vez de 0,400 mol/L; el volumen no cambia.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/chemistry.html">Interactiva</a> · <a href="docs/media/chemistry.mp4">MP4</a> · <a href="evidence/numerical/paired/macos-arm64/case_024.json">Evidencia</a></sub></td>
<td width="50%" valign="top"><img src="docs/assets/cooling-preview.gif" width="360" alt="Comparación de enfriamiento base y mutación de la constante"><br><b>Enfriamiento: constante a la mitad.</b> El mutante sigue cumpliendo el invariante de temperatura, pero el oráculo independiente lo detecta (error 0,249, límite 10⁻⁶).<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/cooling.html">Interactiva</a> · <a href="docs/media/cooling.mp4">MP4</a> · <a href="evidence/numerical/paired/macos-arm64/case_015.json">Evidencia</a></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/assets/snell-preview.gif" width="360" alt="Rayos de refracción y barrido del ángulo de incidencia"><br><b>Snell: índices de refracción intercambiados.</b> A 0,4 rad el rayo se dobla a 0,624 rad en vez de 0,263 rad; el oráculo lo detecta.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/snell.html">Interactiva</a> · <a href="docs/media/snell.mp4">MP4</a> · <a href="evidence/numerical/paired/macos-arm64/case_041.json">Evidencia</a></sub></td>
<td width="50%" valign="top"><img src="docs/assets/flow-scene.gif" width="360" alt="Flujo exacto de Taylor–Green en 2D con energía que decae, solo ilustrativo"><br><b>Solo ilustrativa, no es evidencia.</b> El flujo exacto de Taylor–Green en 2D: su energía decae suavemente y nunca explota. No son datos de la campaña ni la construcción de OpenAI.<br><sub><a href="https://criguex.github.io/scientific-qa-evidence/animations/flow.html">Interactiva</a> · <a href="docs/media/flow.mp4">MP4</a> · <a href="animations/README.es.md#14-flujo-de-taylorgreen-no-es-evidencia">Cómo está hecha</a></sub></td>
</tr>
</table>

## La auditoría como historias de usuario

La misma revisión, contada como la cuenta un equipo de QA: seis historias de usuario, 24 criterios de aceptación que se responden con sí o no, escenarios en Gherkin, casos de prueba y ejecuciones con fecha. Cada criterio apunta a su evidencia, y si no hay evidencia, la respuesta es no.

| Historia | La pregunta | Criterios que cumplen |
| --- | --- | --- |
| HU-1 · Las demostraciones compilan | ¿Lean revisó cada paso? | 3 de 3 |
| HU-2 · Otros verificadores dicen lo mismo | ¿Un segundo verificador está de acuerdo? | 4 de 4 |
| HU-3 · El enunciado no deja pasar trampas | ¿Lo verificado es exactamente lo publicado? | 4 de 4 |
| HU-4 · Es la pregunta de Clay | ¿Responde el texto oficial del Instituto Clay? | 2 de 4 |
| HU-5 · Otra persona lo repite sin mí | ¿Alguien más obtiene el mismo resultado? | 2 de 4 |
| HU-6 · La evidencia es trazable | ¿La evidencia está intacta y las herramientas reportan sus fallos? | 5 de 5 |

Así se ve un escenario ([archivo completo](features/03-trampas-al-enunciado.feature)):

```gherkin
# language: es
Esquema del escenario: Cada trampa de un símbolo es rechazada
  Dado que cambio un solo símbolo del enunciado: "<trampa>"
  Cuando corro Comparator con el enunciado cambiado
  Entonces Comparator lo rechaza con "statements do not match"

  Ejemplos:
    | trampa                                    |
    | (C) sin fuerza externa: f = 0             |
    | (C) viscosidad ≥ 0 en vez de > 0          |
    | Euler: tiempo T* ≤ 1/2 en vez de T* ≤ 1   |
```

Los cuatro criterios que todavía dicen no dependen de personas, no de máquinas: una revisión experta de la transcripción de Clay, la lectura de la presión periódica en (D), una recompilación en Lean sin mí y un reporte desde Linux.

- **Versión interactiva con ejemplos visuales, pensada para el seminario de la UNAL:** [criguex.github.io/scientific-qa-evidence/metodologia](https://criguex.github.io/scientific-qa-evidence/metodologia/).
- **Explicación paso a paso, casos, defectos y matriz de trazabilidad:** [docs/METODOLOGIA.md](docs/METODOLOGIA.md).
- **Escenarios completos:** [features/](features/).

## Qué pido

1. **Una revisión de mi transcripción del texto de Clay.** Si sabes Lean o conoces el problema de Navier–Stokes: ¿es [`bridges/ClayLiteral.lean`](bridges/ClayLiteral.lean) fiel al enunciado oficial de Clay? La [hoja de revisión](bridges/K0_REVIEW.es.md) tiene 14 puntos para comparar con el PDF, cada uno con su página, ecuación y línea de Lean. Hay dos dudas principales: qué significa «suave» en el tiempo cero, y si la fe de erratas sobre la presión periódica aplica a las soluciones en (D).
2. **Una recompilación independiente de las demostraciones en Lean.** Todas las corridas en Lean hasta ahora las hice yo o herramientas bajo mi dirección. La [guía de reproducción](docs/INDEPENDENT_REPRODUCTION.es.md) tiene los pasos exactos y una plantilla de reporte.
3. **Que corras `verificar.py` en tu computador** y lo reportes con el formulario de arriba. Todavía falta un reporte desde Linux hecho por una persona.

## Limitaciones principales

- **Sin revisión de un matemático.** La conexión con el texto de Clay depende de una transcripción que nadie independiente ha revisado.
- **No es independiente.** Todas las compilaciones de Lean corrieron en infraestructura que yo escogí (un equipo Linux y un contenedor en la nube operado por un agente de IA), y los reportes de reproducción hasta ahora vienen de personas que conozco.
- **Solo tres implementaciones de kernel, en mis corridas.** El kernel de Lean, nanoda y lean4lean revisaron las demostraciones (el autor de con-leche cuenta que también las acepta; aquí no lo he corrido); lean4lean se recompiló sobre v4.34.0-rc2, no sobre su toolchain upstream, y corrió en mi propio equipo. Que tres verificadores coincidan no dice nada sobre errores que nadie conoce todavía.
- **Atado a una versión de Lean.** Las demostraciones no compilan sin cambios en Lean v4.34.0 ni en v4.35.0: los enunciados siguen compilando, pero el código de las pruebas se rompe por cambios en la API de Mathlib. Está en curso un port de las pruebas ([port de versión](experiments/version-port/RESULTS.es.md)).
- **Fuera de alcance:** si la demostración en Lean sigue el artículo escrito de OpenAI, algo que [arXiv:2610.08144](https://arxiv.org/abs/2610.08144) discute.
- **Pruebas numéricas pequeñas y sintéticas**, con mutantes gruesos, así que no hay una tasa de detección en el mundo real.

La lista completa está en el [informe detallado](docs/DETAILS.es.md#limitaciones-conocidas).

## Para saber más

| Si quieres… | Lee |
| --- | --- |
| Entender un término (Comparator, nanoda, mutante, huella…) | [Glosario](docs/GLOSSARY.es.md) |
| Ver el estudio completo: método, partes A–D, animaciones, todas las limitaciones | [Informe detallado](docs/DETAILS.es.md) |
| Revisar una afirmación contra su evidencia | [CLAIMS.es.md](CLAIMS.es.md) |
| Revisar la transcripción a Lean del texto de Clay | [Hoja de revisión](bridges/K0_REVIEW.es.md) |
| Recompilar tú las demostraciones en Lean | [Guía de reproducción](docs/INDEPENDENT_REPRODUCTION.es.md) |
| Ver las escenas de evidencia | [La evidencia, animada](#la-evidencia-animada) · [galería interactiva](https://criguex.github.io/scientific-qa-evidence/animations/) |
| Saber cómo se usó la IA | [Autoría](docs/AUTHORSHIP.es.md) |
| Encontrar cualquier archivo | [Mapa de la documentación](docs/README.es.md) |

**Todos los documentos están en español y en inglés.** Las traducciones al español están al lado de cada original como `*.es.md`; la bitácora y los reportes de reproducción, escritos en español, tienen su versión en inglés como `*.en.md`; los escenarios Gherkin están en [`features/`](features/) y [`features/en/`](features/en/). Si una traducción difiere de su original, vale el original.

## Citar, licencia y créditos

- **Cómo citar:** Guerra Gómez, C. *Scientific QA Evidence*. Zenodo. [doi:10.5281/zenodo.23925749](https://doi.org/10.5281/zenodo.23925749) (todas las versiones; ver [CITATION.cff](CITATION.cff)).
- **Licencia:** el código bajo [Apache-2.0](LICENSE); los textos, datos y medios bajo [CC BY 4.0](LICENSE-CC-BY-4.0.txt). Puedes reutilizarlo dando crédito ([detalles](LICENSE_STATUS.es.md)).
- **Demostraciones originales:** OpenAI, [openai/NavierStokesAndEuler](https://github.com/openai/NavierStokesAndEuler) en `f9e8bc5` (Apache-2.0). **Enunciado del problema:** C. L. Fefferman, [Existence and smoothness of the Navier–Stokes equation](https://www.claymath.org/wp-content/uploads/2022/06/navierstokes.pdf), Instituto Clay de Matemáticas. **Enunciado del desafío:** Google DeepMind, [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures). Las herramientas y sus versiones están en el [informe detallado](docs/DETAILS.es.md#créditos-derechos-y-estado).
- **Uso de IA:** hice este trabajo con asistentes de IA (OpenAI Codex y Anthropic Claude Code) bajo mi dirección. Yo escogí las preguntas, decidí qué cuenta como evidencia y respondo por cada afirmación ([detalles](docs/AUTHORSHIP.es.md)).
- **Versiones:** [todas las versiones](https://github.com/criguex/scientific-qa-evidence/releases), cada una archivada en Zenodo.
