# Revisión del borrador: protocolo de la semana

IN3143 Escritura académica para las ingenierías y las ciencias, 2026-2. Parte de IA, sesión IA-3.

**Para qué sirve**: revisar tu borrador con el modelo como examinador y tú como quien decide.
**Cuánto toma**: unos 60 a 75 minutos.
**Qué necesitas**: tu borrador, el [Examinador de borrador](../kit/examinador-de-borrador.html) del kit y esta guía.

La clase de IA-3 está grabada, pero no necesitas verla para seguir esta guía.

Competencia de la sesión (Description): describirle a un modelo qué es un buen ensayo para este curso, a partir de la rúbrica, y ajustar esa descripción cuando la respuesta no sirve. El modelo revisa lo que el prompt le describe, y por eso el paso 2 te pide escribir un criterio propio.

Concepto central: los tres tipos de descripción del marco AI Fluency (Dakan y Feller, 2025). Un prompt puede describir el producto (el resultado esperado), el proceso (los pasos que sigue el modelo) y el desempeño (cómo responde el modelo). El Examinador de borrador incluye los tres: la estructura del ensayo según la Clase 7, el orden de trabajo (primero extraer, después armar la tabla, al final evaluar) y las reglas de la respuesta (no elogiar, no reescribir y citar el ensayo). Tu criterio propio agrega una descripción de producto sobre algo que quieres revisar en tu borrador.

## Paso 0. Describe tu intención antes de abrir el modelo

Escribe tu tesis y tus tres argumentos en 3 a 4 líneas, con tus palabras y sin mirar el borrador, en un documento o en papel. Después la comparas con lo que reconstruye el modelo. Va en la primera fila de la tabla del paso 3. En la clase en vivo, va además en tu fila de la planilla de sesión.

## Paso 1. Lista contable, a mano

- [ ] Al menos seis párrafos (en el molde del curso: 1 y 2 introducción, 3 a 5 un argumento cada uno, 6 conclusión).
- [ ] Cada párrafo tiene al menos 3 oraciones: temática, desarrollo y cierre (contar los puntos seguidos).
- [ ] Al menos 6 citas en el texto, directas o indirectas, en APA, y una lista de 4 referencias en APA.
- [ ] Primera persona: Ctrl+F (Cmd+F en Mac) con "yo", "mi ", "creo", "nosotros", "podemos", "debemos", "nuestro". Cada aparición se reescribe con "se", pasiva o nominalización.
- [ ] Ortografía: corrector del procesador, revisando cada subrayado.

Todos los mínimos son los de la rúbrica del ensayo. Lo que encuentres aquí va a la tabla del paso 3.

Por qué a mano: en la prueba del curso, Gemini, plan gratuito (Flash-Lite), contó 5 párrafos donde había 6 y 3 autores citados donde había 6 citas, y presentó "podemos sostener" como ejemplo de estilo impersonal. En otra corrida, el mismo modelo contó las oraciones de cada párrafo y se equivocó en tres de los seis. Con esos conteos le bajó dos criterios que el ensayo cumplía. Por eso el examinador del kit tiene prohibido contar oraciones y revisar ortografía, citas o formato APA.

## Paso 2. Examinador de borrador y criterio propio, dos corridas

**Plantilla del criterio propio**: *"En [párrafos], revisa que [algo observable]; reporta [qué] citando [qué fragmento]."*

- **Ejemplo que dirige**: "En los párrafos 3 a 5, revisa que la primera oración retome con un conector la idea del párrafo anterior; reporta sí o no por párrafo citando esa oración."
- **Ejemplo que no dirige**: "Revisa que mis argumentos sean sólidos y convincentes." No dice dónde mirar ni qué cuenta como sólido, así que el modelo aplica su propia idea de solidez.
- **Ejemplo intermedio**: "Revisa la coherencia del párrafo 4." Le falta lo observable y qué citar.

Con la lista del paso 1 ya hecha, elige un criterio sobre algo que sospechas que falla en tu borrador y que la lista contable no cubre. Por ejemplo, el criterio Redacción de la rúbrica (progresión temática, conectores), que el examinador no revisa.

1. Abre el [Examinador de borrador](../kit/examinador-de-borrador.html) y copia todo el bloque del prompt en un chat nuevo. En la línea que empieza con "- CRITERIO PROPIO:", dentro de REGLAS, reemplaza el texto entre corchetes por tu criterio. La línea CRITERIO PROPIO del formato de salida, al final, se deja como está.
2. En el mismo mensaje, pega tu borrador completo, sin título ni lista de referencias, debajo de la línea `---`, en lugar de "[pega aquí tu borrador completo, sin título ni lista de referencias]".
3. Corre el prompt una segunda vez en otro chat nuevo, con el mismo criterio y el mismo borrador. Guarda las dos respuestas completas.
4. Si el envío no responde o se corta, copia tu borrador, abre un chat nuevo y vuelve a pegar el prompt completo; el kit trae un recuadro por herramienta. Si se corta de nuevo, inicia sesión con tu cuenta (en Gemini, la institucional) o usa otra de las tres herramientas con el mismo prompt.
5. Si el modelo devuelve elogios o texto reescrito, responde "reformula respetando el formato". Si te ofrece reescribir un párrafo, no aceptes la oferta y sigue con el diagnóstico; si de todos modos le pides reescribir, ese uso se declara en la Declaración 2.
6. Si la línea CRITERIO PROPIO mira otra cosa o aplica tu criterio de un modo que no buscabas, cambia la parte del criterio que la desvió, vuelve a correr y anota el ajuste en la tabla del paso 3.

## Paso 3. Tabla de diagnóstico

Los dos ejemplos son ficticios y corresponden a un ensayo sobre riego automatizado en agricultura. En tu copia, borra las filas de ejemplo. Además de la primera fila, la tabla recibe lo que encontraste en la lista del paso 1 (quién lo encontró: yo) y lo que reportó el modelo.

| Hallazgo | Quién lo encontró (yo / modelo / ambos) | ¿Aparece en las dos corridas? | Decisión (atiendo / no atiendo, y por qué) |
|---|---|---|---|
| **Tu primera fila (obligatoria):** mi intención del paso 0 frente a TESIS y ARGUMENTOS ANUNCIADOS de cada corrida. | (completas tú) | (completas tú) | (completas tú: atiendo / no atiendo, y por qué) |
| Ejemplo ficticio: en el párrafo 4, la oración de cierre repite la cita de Pérez (2022) sobre ahorro de agua y no menciona la tesis. | Ambos | Sí | Atiendo: la oración no vincula el respaldo con la tesis; reviso ese párrafo. |
| Ejemplo ficticio: los párrafos 3 y 5 se superponen, ambos tratan del costo de los sensores. | Modelo | No, solo en la corrida 2 | No atiendo: en el párrafo 3 el costo es de instalación y en el 5 de mantención, y mi tesis los separa. |

Si algo aparece en una sola corrida, búscalo en tu borrador antes de anotarlo como hallazgo del modelo. Si las dos corridas dicen cosas distintas, busca el fragmento que cita cada una, decide tú y anota la decisión. Si las dos dicen «no», igual puede haber una falla: en la prueba del curso, las dos corridas de Flash-Lite dijeron «no» sobre una superposición que el ensayo de demostración sí tiene. Si las dos corridas reconstruyen una TESIS distinta, anótalo en la primera fila. La tabla no lleva texto reescrito.

## Qué guardar

Regla de uso: el examinador solo diagnostica. Si le pides que reescriba, lo declaras en la Declaración 2.

Guarda el prompt con tu criterio, las dos respuestas completas y la tabla: los usas en la Declaración 2, que tiene el mismo formato de la Declaración 1 ([plantilla](../plantillas/declaracion-uso-ia.html)).

## Referencia

Dakan, R., & Feller, J. (2025). *The AI Fluency Framework: A descriptive and normative model of human-AI interaction for higher education*. Higher Education Authority. https://eprints.teachingandlearning.ie/id/eprint/6805
