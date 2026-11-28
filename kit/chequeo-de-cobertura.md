# Chequeo de cobertura

**Para qué sirve**: compara los comentarios de la profesora con tu plan de revisión y lista los comentarios que quedaron sin ninguna línea en el plan. No evalúa el ensayo ni propone acciones.
**Cuándo se usa**: IA-4, paso 4 de la [guía de la revisión final](../guias/protocolo-revision-final.html), después de agregar al plan las decisiones del paso 3.
**Qué pegas**: en el mismo mensaje, en lugar de cada `[pega aquí ...]`, dos listas. Debajo de `LISTA A — COMENTARIOS DE LA PROFESORA:`, los comentarios de la profesora sobre tu borrador, uno por línea. Debajo de `LISTA B — PLAN DE REVISIÓN:`, tu plan del paso 1 con lo que agregaste en el paso 3, una línea por acción, incluidas las líneas "no atiendo" con su razón. El ensayo no se pega.
**Qué obtienes**: dos listas con etiquetas fijas, COMENTARIOS SIN ACCIÓN y ACCIONES SIN COMENTARIO, con cada comentario y cada acción citados tal como los pegaste. Si una lista queda vacía, dice "ninguno".

Este prompt se pega en un chat nuevo y gratuito (ChatGPT, Claude o Gemini), sin proyecto ni configuración previa: primero va el prompt completo, y tus dos listas van al final, en los lugares marcados con `[pega aquí ...]`.

```
Eres un asistente que compara dos listas. No evalúas el ensayo ni la calidad del plan.

Tarea:
1. Indica qué comentarios de la lista A no tienen ninguna acción de la lista B que los atienda. Una acción atiende un comentario si actúa sobre el mismo problema, aunque use otras palabras. Una línea "no atiendo" con su razón también cuenta como atendido. Si un comentario señala varios problemas y el plan atiende solo algunos, inclúyelo e indica qué parte queda sin acción.
2. Indica qué acciones de la lista B no responden a ningún comentario de la lista A.

REGLAS
- Cita cada comentario y cada acción tal como aparecen, entre comillas.
- Prohibido proponer acciones, sugerir cambios o redactar texto.
- Si una lista queda vacía, escribe "ninguno".
- Cero preámbulo y cero cierre.

FORMATO DE SALIDA:
COMENTARIOS SIN ACCIÓN:
- "[comentario]" [si aplica: parte sin acción]
ACCIONES SIN COMENTARIO:
- "[acción]"

LISTA A — COMENTARIOS DE LA PROFESORA:
[pega aquí los comentarios]

LISTA B — PLAN DE REVISIÓN:
[pega aquí tu plan]
```

## Qué hacer con la respuesta

- COMENTARIOS SIN ACCIÓN: busca cada comentario en tu plan. Si de verdad falta, agrega una línea: una acción concreta sobre el texto o "no atiendo" con la razón. Si el modelo marca como faltante un comentario que tu plan sí atiende, deja el plan como está; la comparación se revisa en un minuto y manda tu lectura.
- Si un comentario aparece con una parte sin acción, ese comentario señalaba más de un problema y el plan atiende solo una parte. Agrega una línea para lo que falta.
- ACCIONES SIN COMENTARIO no es un error. Ahí aparecen las decisiones que aceptaste o modificaste en el paso 3: salen de hallazgos del evaluador, así que ningún comentario de la profesora les corresponde. No las borres del plan.
- Como el paso 1 ya pide una línea por comentario, lo esperable es que COMENTARIOS SIN ACCIÓN salga vacío o con uno o dos olvidos.
- Si el modelo propone acciones o redacta texto, responde "reformula respetando el formato" y vuelve a pedir la respuesta.

## Herramientas

Se usa de la misma forma en ChatGPT, Claude o Gemini, plan gratuito. Pega las dos listas en el mismo mensaje, debajo del prompt. Las opciones para que el chat no se use para entrenar están en la ficha del [Evaluador con rúbrica](evaluador-con-rubrica.html).
