# Revisión final: protocolo de la semana

IN3143 Escritura académica para las ingenierías y las ciencias, 2026-2. Parte de IA, sesión IA-4 (asíncrona).

**Para qué sirve**: medir cuánto confiar en un evaluador automático comparándolo con la evaluación de la profesora sobre tu borrador, y decidir con ese dato qué hallazgos atiendes. Competencia de la sesión: Discernment y Diligence.
**Cuánto toma**: 90 minutos en una sola sentada, el sábado 28 o el domingo 29 de noviembre.
**Entrega**: texto final con su declaración de IA, **viernes 4 de diciembre, 23:59**; lo que sale de esta guía va en ella.

**Qué necesitas**:

- Tu borrador de S7 en **texto limpio**: la versión que comentó la profesora, sin comentarios, control de cambios ni correcciones, con una línea en blanco entre párrafos. Si ya corregiste tu archivo, descarga de U-Cursos el que entregaste; si solo tienes el comentado, copia el texto a un documento nuevo. Con comentarios, el paso 2 no sirve.
- Los niveles (0 a 3) y los comentarios de la profesora por criterio, y la rúbrica del ensayo final 2026.
- Los prompts [Evaluador con rúbrica](../kit/evaluador-con-rubrica.html) y [Chequeo de cobertura](../kit/chequeo-de-cobertura.html), la [lista contable](protocolo-revision-borrador.html#paso-1) y la [plantilla de verificación de fuente](../plantillas/verificacion-de-fuente.html).
- Una cuenta de Gemini (la institucional), ChatGPT o Claude. El plan gratuito basta.

**La tabla que vas a armar mide al modelo y no se usa para discutir las notas del borrador.** La evaluación de la profesora es la referencia del curso, porque con esa lectura de la rúbrica se califica el texto final.

## Paso 1. Plan de revisión a mano (15 min)

Sin abrir el modelo. Copia la tabla en un documento, con una fila por cada comentario de la profesora. Cada comentario recibe una acción concreta, que dice dónde y qué ("párrafo 4: agregar una oración de cierre que vincule la cita con la tesis"), o "no atiendo" con la razón. Numera 1, 2 y 3 las tres acciones que harás primero. Contra él mides lo que agregue el modelo.

| Comentario de la profesora | Criterio | Nivel | Acción concreta, o "no atiendo" y la razón | Prioridad |
|---|---|---|---|---|
| | | | | |
| | | | | |

**Sale con**: una línea por comentario y tres prioridades.

## Paso 2. Calibración del evaluador (25 min)

1. Copia el prompt [Evaluador con rúbrica](../kit/evaluador-con-rubrica.html) en un chat nuevo y, en el mismo mensaje, pega donde indica el prompt el texto limpio de tu borrador, con sus referencias y una línea en blanco entre párrafos.
2. Repite en otro chat nuevo con el mismo prompt y el mismo texto, y guarda las dos respuestas. Si el envío se corta, pega todo en otro chat; si el modelo agrega elogios, nota total o texto reescrito, responde "reformula respetando el formato".
3. Completa la tabla; los niveles del modelo salen de la línea NIVEL. En la columna del problema, lee el comentario de la profesora junto al QUÉ FALTA de las dos corridas: *sí* si las dos lo señalan (si además señalan otro, sigue siendo *sí* y ese otro puede entrar al paso 3); *no* si ninguna o solo una lo señala; *otro* si señalan un problema distinto. Si la profesora no marcó problema, es *sí* si el modelo escribe "nada" y *otro* si marca uno.

| Criterio | Nivel profesora | Modelo, corrida 1 | Modelo, corrida 2 | ¿Señala el mismo problema que la profesora? | Etiqueta |
|---|---|---|---|---|---|
| 1. Introducción | | | | | |
| 2. Desarrollo | | | | | |
| 3. Línea argumental | | | | | |
| 4. Conclusión | | | | | |
| 8. Redacción | | | | | |

**Etiqueta**: (1) si las corridas dan niveles distintos, la fila es **inestable**: pon "—" en la columna del problema y no sigas con ella; (2) si no, la fila **coincide** (nivel igual al de la profesora), es **más generoso** (más alto) o **más severo** (más bajo).

Los criterios contables (5, 6, 7, 9 y 10) no entran a la tabla. No revises el CONTEO ahora; eso va en "Antes de entregar". El criterio 10 sale "no evaluable" porque el borrador no trae declaración; es lo esperado.

Responde tres preguntas. ¿En cuántas filas señala el modelo el mismo problema? Cuenta los *sí*: las filas inestables no suman y el total sigue siendo 5. ¿Cuáles quedaron "más generoso"? Ahí el modelo no vio lo que la profesora vio: su nivel alto en tu versión final no dice nada. ¿Cuáles quedaron "inestable"? Su nivel es ruido.

**Sale con**: la tabla y una frase tuya sobre en qué criterios le crees a este evaluador y en cuáles no.

## Paso 3. Decisión sobre los hallazgos del modelo (20 min)

Elige hasta cuatro hallazgos: el QUÉ FALTA de las filas "más severo" y de las filas con *otro*, en lo que señala algo que la profesora no marcó. Si tienes menos de dos, toma el QUÉ FALTA de cualquier criterio (incluidas filas inestables y criterios contables) o un hallazgo que apareció en una sola corrida (da un rechazo por la prueba 2). Aplica tres pruebas en orden:

1. **¿El lugar que señala QUÉ FALTA tiene ese problema?** Búscalo en tu borrador y léelo en su párrafo (si EVIDENCIA lo cita, úsala). Si no lo tiene, descarta el hallazgo.
2. **¿Apareció en las dos corridas?** Es el mismo hallazgo si está en el mismo criterio y apunta al mismo párrafo, aunque cambien las palabras. Si aparece una sola vez, descártalo, salvo que lo confirmes leyendo tu borrador.
3. **¿Atenderlo cambia cómo lo dices o cambia lo que sostienes?** Si cambia la forma, acéptalo. Si cambia la tesis o un argumento, decides tú, con tu tesis escrita al lado.

Decide **acepto** (es real y lo corriges), **modifico** (lo resuelves de otra forma que la que insinúa el modelo) o **rechazo**. Un rechazo es válido si el hallazgo no pasa la prueba 1 o la 2, o si atenderlo debilita tu tesis; en este último caso, la razón cita la tesis. Agrega al plan lo aceptado y lo modificado, con "modelo" como comentario. Aparte, copia textual una aceptación y un rechazo: la frase del modelo (máximo dos líneas), el fragmento de tu borrador y tu razón (una o dos oraciones).

**Sale con**: hasta cuatro decisiones, dos de ellas copiadas textuales para la declaración.

## Paso 4. Chequeo de cobertura (5 min)

Copia el prompt [Chequeo de cobertura](../kit/chequeo-de-cobertura.html) en un chat nuevo y pega donde indica los comentarios de la profesora (lista A) y tu plan (lista B). Es mecánico y fácil de verificar: por eso se delega. Agrega al plan una línea por cada comentario de COMENTARIOS SIN ACCIÓN. ACCIONES SIN COMENTARIO no es un error: son tus decisiones del paso 3; no las borres.

**Sale con**: un plan donde cada comentario tiene su línea.

## Paso 5. Verificación de citas (10 min)

A mano, con la [plantilla de verificación de fuente](../plantillas/verificacion-de-fuente.html), revisa la cita directa contra el original (palabras y página); las citas nuevas desde la planificación o cuya fuente no abriste en IA-2 (existe y dice lo que le atribuyes), y las cuatro referencias (coinciden con las citas y siguen APA). Si tu borrador no tiene cita directa, la rúbrica exige una: agrégala desde una fuente que ya abriste y verifícala aquí. Ninguna fuente entra al ensayo sin que la hayas abierto. Anota qué encontraste.

**Sale con**: citas verificadas y, si corresponde, corregidas.

## Paso 6. Declaración (15 min)

Completa la plantilla de declaración final ([HTML](../plantillas/declaracion-final.html) · [Word](../plantillas/declaracion-final.docx)). Las partes 1 y 2 salen de tus declaraciones 1 y 2, más la etapa de revisión final. En la Parte 3, (b) lleva dos líneas: la calibración (en cuántas de las 5 filas señaló el mismo problema, qué criterios quedaron más generosos y cuáles inestables, o "ninguno") y el resultado del paso 5; (c), la aceptación y el rechazo del paso 3. Si no usaste ningún hallazgo, dilo en (a) y completa (b) y (c) igual. Si pediste reescritura, el prompt va en la Parte 2.

**Sale con**: la declaración lista, salvo ajustes después de revisar el texto.

> **Transferencia.** El procedimiento sirve para cualquier revisor automático, sea de código, de informes o un clasificador. Antes de usarlo en trabajo nuevo, córrelo sobre un caso que ya revisó una persona y mira dónde difieren.

## Antes de entregar (opcional, 10 min, otro día)

Con el texto revisado, pasa a mano la [lista contable](protocolo-revision-borrador.html#paso-1) y comprueba que ningún párrafo pase de seis oraciones. Corre una vez el [Evaluador con rúbrica](../kit/evaluador-con-rubrica.html) sobre la versión final, con declaración. Revisa a mano cada CONTEO: si difiere del tuyo, manda el tuyo; si el de 5, 7 o 9 incluye frases de la declaración, ignóralas: esos criterios se aplican al ensayo. Lee el resto con tu tabla: en las filas "más generoso" o "inestable", ignora su nivel. Si el criterio 10 sale "no evaluable", el modelo no encontró la declaración, y sin ella ese criterio tiene nivel 0.
