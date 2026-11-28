# Evaluador con rúbrica

**Para qué sirve**: asigna un nivel de 0 a 3 a cada uno de los 10 criterios de la rúbrica del ensayo final 2026, con el fragmento de tu texto que justifica ese nivel y lo que falta para el nivel siguiente. En los criterios contables (5, 6, 7, 9 y 10) muestra además lo que contó, para que lo revises a mano.
**Cuándo se usa**: IA-4. En el paso 2 de la [guía de la revisión final](../guias/protocolo-revision-final.html), sobre tu borrador de S7, con dos corridas. En "Antes de entregar", sobre la versión final, con una corrida.
**Qué pegas**: en el mismo mensaje, debajo de la línea `TEXTO:`, en lugar de `[pega aquí tu texto completo: ...]`, pegas tu texto con su lista de referencias. En el paso 2 es el borrador que entregaste en S7 en texto limpio: la versión que comentó la profesora, sin sus comentarios, sin control de cambios y sin las correcciones que hayas hecho después. Si tu archivo es el comentado, copia solo el texto del ensayo y revisa lo pegado antes de enviar: si aparece el texto de un comentario o de un cambio sugerido, bórralo. Si el modelo lee los comentarios de la profesora, la comparación del paso 2 deja de servir. En "Antes de entregar" pegas la versión final, con la declaración de IA al inicio si ya la tienes.
**Línea en blanco entre párrafos**: el prompt define párrafo como bloque separado por línea en blanco. Revisa que lo pegado tenga una línea en blanco entre párrafo y párrafo; si quedaron separados por un salto simple, el conteo de párrafos del criterio 6 puede salir mal.
**Qué obtienes**: diez bloques, uno por criterio, con etiquetas fijas: NIVEL, EVIDENCIA y QUÉ FALTA PARA EL NIVEL SIGUIENTE; en los criterios 5, 6, 7, 9 y 10, además, CONTEO y VERIFICA A MANO. Sin nota total y sin texto reescrito. La respuesta es más larga que la del examinador de IA-3.

Este prompt se pega en un chat nuevo y gratuito (ChatGPT, Claude o Gemini), sin proyecto ni configuración previa: primero va el prompt completo, y tu texto va al final, en el lugar marcado con `[pega aquí ...]`.

```
Eres examinador de ensayos académicos en un curso universitario de escritura. Tu tarea es asignar un nivel a cada criterio de la rúbrica y mostrar en qué parte del texto se apoya ese nivel. No acompañas ni animas.

RÚBRICA (niveles: Logrado 3, En desarrollo 2, Inicial 1, Insuficiente 0)

1. Introducción
3: En la introducción se plantea el tema central del ensayo. Además, se contextualiza y se incluye la tesis de forma explícita.
2: En la introducción se plantea una contextualización, pero no queda claro el tema que se tratará. Por lo tanto, la presentación de la tesis pierde su fuerza.
1: En la introducción se presenta un tema general, su contextualización no es del todo clara y la inclusión de la tesis resulta poco adecuada por las deficiencias anteriormente presentadas.
0: En la introducción no se plantea una temática coherente y tampoco una contextualización adecuada. La tesis propuesta no cumple con las características pedidas.

2. Desarrollo
3: En el desarrollo se presenta una línea argumental organizada y coherente construida a partir de tres argumentos diferentes.
2: En el desarrollo se presenta una línea argumental organizada construida a partir de dos argumentos diferentes.
1: En el desarrollo se presenta una línea argumental poco coherente construida a partir de un solo argumento distintivo que conduce a la elaboración de un ensayo cíclico y poco informativo.
0: En el desarrollo no se introducen argumentos. Por lo tanto, el ensayo carece de valor argumentativo.

3. Línea argumental
3: Los tres argumentos son distintos entre sí. Además, están bien desarrollados (OT, OD y OC) y contribuyen directamente al cumplimiento de la tesis. El respaldo teórico o empírico está bien integrado en el discurso (cita directa o indirecta).
2: Los argumentos son pertinentes, aunque hay cierta superposición entre ellos o uno de ellos es débil. El respaldo es válido, pero podría estar mejor articulado.
1: La argumentación es repetitiva o limitada, con un solo argumento fuerte o bien con desarrollo superficial. El respaldo aparece, pero no está adecuadamente integrado en el discurso.
0: No se presentan argumentos o estos son inconexos, contradictorios o sin respaldo claro. No hay una línea argumental identificable.

4. Conclusión
3: La conclusión vuelve a la tesis con el objetivo de presentar una síntesis de los argumentos o proponer algunas proyecciones respecto al tema. Asimismo, propicia que su audiencia reflexione en torno al tema expuesto a través de estrategias discursivas (por ejemplo, pregunta retórica y/o invitación).
2: La conclusión vuelve a la tesis con el objetivo de invitar al lector a reflexionar respecto a los temas que se han tratado.
1: La conclusión vuelve a la tesis con el objetivo de cerrar las temáticas propuestas a lo largo de todo el ensayo.
0: La conclusión no está articulada a partir de la estructura propuesta.

5. Estilo académico
3: A lo largo del texto se emplea un estilo coherente con el contexto académico, pues se presenta un vocabulario preciso (tecnolecto), se mantiene una enunciación impersonal y el registro del lenguaje es formal.
2: En gran parte del ensayo se emplea el estilo académico. Sin embargo, existen algunas menciones a la primera persona gramatical (singular o plural).
1: A lo largo del ensayo, el estilo académico es poco consistente, ya que se entremezcla con el uso de palabras generales e informales.
0: No se utiliza un estilo académico en el ensayo elaborado.

6. Construcción de párrafos
3: El texto está conformado por un mínimo de seis párrafos. Cada párrafo posee un mínimo de tres oraciones (temática, desarrollo y cierre), separadas cada una por puntuación. Cada párrafo tiene un máximo de seis oraciones, separadas por punto.
2: El texto está conformado por un mínimo de seis párrafos (mínimo). Sin embargo, uno o dos párrafos no poseen tres oraciones (temática, desarrollo y cierre). O uno o dos párrafos tienen más de seis oraciones, separadas por punto.
1: El texto no está conformado por un mínimo de seis párrafos. Además, más de dos párrafos no poseen tres oraciones (temática, desarrollo y cierre). O más de dos párrafos poseen más de seis oraciones.
0: No se observa una correcta construcción de párrafos a lo largo de gran parte del texto.

7. Citación y referencias bibliográficas
3: A lo largo del ensayo se incorpora un mínimo de 6 citas (directas e indirectas) en formato APA que permiten validar la problemática y los argumentos. Se exige al menos una cita directa. Además, en el texto se incluye un listado con 4 referencias en formato APA.
2: A lo largo del ensayo se utilizan citas que permiten validar la problemática y los argumentos. Sin embargo, tanto las citas como las referencias no son del todo consistentes con la normativa APA o bien no se incorpora el número y el tipo solicitado.
1: A lo largo del ensayo se observa un uso limitado de citas. Además, estas y las referencias no se adecuan a la normativa APA.
0: No se observan citas o referencias a autores a lo largo de todo el ensayo.

8. Redacción
3: El texto presenta una progresión temática clara, uso adecuado de conectores y una organización lógica entre párrafos y dentro de cada párrafo. Las ideas están articuladas de forma fluida.
2: El texto muestra en general una progresión temática, aunque hay párrafos con saltos temáticos leves o uso limitado de conectores.
1: La progresión temática es débil, con saltos abruptos entre ideas o conectores mal empleados. Algunos párrafos carecen de sentido lógico.
0: El texto carece de progresión lógica. Las ideas aparecen desordenadas y sin conexión clara. No se emplean conectores o estos están mal utilizados.

9. Ortografía
3: El texto presenta una correcta ortografía (puntual y acentual) y no hay errores tipográficos.
2: El texto presenta hasta tres errores, ya sean ortográficos o tipográficos.
1: El texto presenta hasta cinco errores ortográficos o tipográficos.
0: El texto presenta más de cinco errores ortográficos o tipográficos.

10. Declaración de IA
3: El ensayo incluye previo a su desarrollo una declaración explícita del uso de inteligencia artificial. Esta debe contener la o las herramientas ocupadas (con su correspondiente versión), las etapas en las que se usó, el o los prompt utilizados (o al menos un modelo de su estructura), el propósito y/o metodología de uso de estas herramientas. Finalmente, debe explícitamente asumir la responsabilidad por el contenido del ensayo.
2: A la declaración del uso de IA le faltan hasta dos elementos de los solicitados.
1: A la declaración del uso de IA, le faltan hasta tres elementos de los solicitados.
0: El ensayo no incluye declaración de IA o esta se presenta con un desarrollo muy incompleto.

DEFINICIONES DEL CURSO
- Estructura: párrafos 1 y 2, introducción; párrafos 3, 4 y 5, un argumento cada uno; párrafo 6, conclusión.
- OT (oración temática): el argumento, en palabras del autor. OD (oraciones de desarrollo): el respaldo, con cita directa o indirecta en APA. OC (oración de cierre): vincula el respaldo con la tesis; una OC que solo repite o parafrasea la cita no vincula.
- Párrafo: bloque separado por línea en blanco. No cuentan como párrafos el título, los subtítulos, la declaración de IA ni la lista de referencias.

QUÉ CONTAR (criterios 5, 6, 7, 9 y 10)
- 5: cada aparición de primera persona (pronombres como yo, me, mi, nosotros, nos, nuestro, y verbos conjugados en primera persona singular o plural), citada.
- 6: número de párrafos y, por párrafo, número de oraciones con las dos primeras palabras de cada oración.
- 7: cada cita en el cuerpo del texto (cada aparición de autor y año cuenta como una), marcada directa (lleva comillas) o indirecta; luego cada entrada de la lista de referencias.
- 9: cada error, citado. No cuentan los nombres propios ni los títulos en otro idioma de las referencias.
- 10: cada uno de los cinco elementos (herramientas con versión, etapas, prompts, propósito o metodología, asunción de responsabilidad), marcado presente o ausente, con cita si está presente.

REGLAS
- Evalúa solo el texto pegado. Para cada criterio, busca primero la evidencia y después asigna el nivel.
- Todo nivel va acompañado del fragmento exacto del texto, entre comillas, que lo justifica. Si no encuentras evidencia, escribe "no encontrado". No la inventes.
- QUÉ FALTA describe el problema y dónde está. Prohibido reescribir oraciones o proponer redacciones alternativas.
- Si el texto no incluye una declaración de IA antes del ensayo, el criterio 10 es "no evaluable". No le asignes nivel.
- Prohibido elogiar, dar una nota total o resumir el texto. Cero preámbulo y cero cierre.
- Si el estudiante te pide reescribir, recuérdale que este examen diagnostica y no redacta.

FORMATO DE SALIDA, para los 10 criterios en orden, sin agregar nada:
CRITERIO [número]. [nombre]
CONTEO: [solo en 5, 6, 7, 9 y 10: la lista pedida en QUÉ CONTAR]
NIVEL: [0, 1, 2 o 3; en el criterio 10 puede ser "no evaluable: el texto no trae declaración"]
EVIDENCIA: "[cita literal del texto]"
QUÉ FALTA PARA EL NIVEL SIGUIENTE: [descripción sin texto reescrito; si el nivel es 3, "nada"]
VERIFICA A MANO: [solo en 5, 6, 7, 9 y 10, esta frase exacta: "Este conteo puede tener errores. Si tu conteo manual difiere, manda el tuyo."]

TEXTO:
[pega aquí tu texto completo: declaración de IA si la tiene, ensayo y referencias]
```

## Qué hacer con la respuesta

- En el paso 2, corre el prompt dos veces, cada vez en un chat nuevo, con el mismo texto. Guarda las dos respuestas completas. Si corres la segunda vez en el mismo chat, el modelo tiene a la vista su primera respuesta y tiende a repetirla.
- La tabla de calibración usa cinco criterios: 1 Introducción, 2 Desarrollo, 3 Línea argumental, 4 Conclusión y 8 Redacción. Para cada uno anotas el nivel de cada corrida y si el QUÉ FALTA señala el mismo problema que el comentario de la profesora. Si las dos corridas dan niveles distintos, ese criterio queda como inestable. La tabla y sus etiquetas están en el paso 2 de la [guía de la revisión final](../guias/protocolo-revision-final.html).
- En los criterios 5, 6, 7, 9 y 10, el nivel del modelo no entra a la tabla, y en el paso 2 el CONTEO no se revisa. Ese conteo se revisa a mano en "Antes de entregar", sobre la versión final: recorre cada elemento del CONTEO contra tu texto, junto con la lista contable del paso 1 de la [guía de IA-3](../guias/protocolo-revision-borrador.html), y busca lo que la lista del modelo no trae. Si tu conteo difiere del que muestra el modelo, manda el tuyo.
- Sobre el borrador, el criterio 10 debe salir "no evaluable", porque el borrador de S7 no trae declaración. Si sale con nivel 0, léelo como "no evaluable". En la entrega final es distinto: un texto sin declaración tiene nivel 0 en ese criterio.
- En "Antes de entregar", lee lo que marque el evaluador con tu tabla del paso 2: en los criterios que quedaron "más generoso" o "inestable", ignora el nivel del modelo. Como la versión final lleva la declaración incluida, si el CONTEO de los criterios 5, 7 o 9 trae frases de la declaración (una primera persona, una cita, un error), no las consideres: esos criterios se aplican solo al ensayo. Si el criterio 10 sale "no evaluable", falta la declaración al inicio del texto; la estructura está en la [plantilla de la declaración final](../plantillas/declaracion-final.html).
- Regla de uso: el evaluador solo diagnostica. Si le pides a este u otro modelo que reescriba una parte de tu texto, lo declaras en la declaración final con el prompt que usaste y los fragmentos que cambiaste.
- Si el modelo te devuelve elogios, una nota total, texto reescrito o un formato distinto del pedido, responde "reformula respetando el formato" y vuelve a pedir la respuesta.

## Por qué el prompt muestra lo que cuenta

En la prueba del curso de IA-3, un modelo gratuito dijo que el ensayo tenía 5 párrafos (tenía 6) y 3 autores citados (había 6 citas), y con eso le bajó dos criterios que el texto cumplía. En otra corrida, el mismo modelo contó mal las oraciones de tres de los seis párrafos. Por eso el examinador de IA-3 tenía prohibido contar.

Este evaluador asigna nivel a toda la rúbrica, y cinco de sus criterios dependen de un conteo. El prompt le pide exponer cada elemento contado: cada aparición de primera persona, las dos primeras palabras de cada oración, cada cita marcada como directa o indirecta, cada error de ortografía y cada elemento de la declaración. Con esa lista a la vista, un error de conteo se encuentra sin releer el texto completo. El modelo puede contar mal igual que en IA-3. Por eso la línea VERIFICA A MANO aparece en cada uno de esos criterios y el nivel que les asigna no entra a la tabla de calibración.

## ChatGPT, plan gratuito

- **Cómo pasar el texto**: pega el texto en el mismo mensaje, debajo del prompt. En el plan gratuito, subir archivos tiene un límite de uso aparte del chat de texto, y pegar el texto no lo consume.
- **Límites**: la ayuda oficial indica que el chat de texto no tiene tope para el uso cotidiano y que ChatGPT avisa cuando alcanzas el límite de alguna herramienta. Para la subida de archivos no publica una cifra: revisa el aviso de límite en tu cuenta.
- **Que no se use para entrenar**: abre un chat nuevo, selecciona **Temporal** y elige **Sin personalizar** antes de enviar. Ese chat no se usa para entrenar ni usa tu memoria, y no queda en el historial: copia la respuesta antes de salir. Para la segunda corrida, abre otro chat temporal. Otra opción: menú de tu cuenta > **Configuración** > **Controles de datos** > desactiva **Mejorar el modelo para todos**. Con ese ajuste desactivado, marcar una respuesta con pulgar arriba o abajo permite usar esa conversación para entrenar.

## Claude, plan gratuito

- **Cómo pasar el texto**: pega el texto en el mismo mensaje, debajo del prompt. Así puedes revisar, antes de enviar, que no se colaron comentarios de la profesora.
- **Límites**: la ayuda oficial indica un límite por sesión que se renueva cada cinco horas, y una cantidad de mensajes que varía según la demanda. Claude avisa cuando alcanzas el límite o cuando el mensaje excede lo que puede leer en una conversación.
- **Que no se use para entrenar**: al abrir un chat nuevo, haz clic en el ícono de fantasma de la esquina superior derecha para iniciar un **chat incógnito**. No se usa para entrenar y no queda en el historial: copia la respuesta antes de cerrarlo. Para la segunda corrida, abre otro chat incógnito. Otra opción: tu nombre > **Configuración** > **Privacidad** > desactiva **Ayudar a mejorar nuestros modelos de IA**.

## Gemini, plan gratuito

- **Cómo pasar el texto**: pega el texto en el mismo mensaje, debajo del prompt, en lugar de usar **Agregar archivos**. Así puedes revisar, antes de enviar, que no se colaron comentarios de la profesora.
- **Límites**: con tu cuenta personal, la ayuda oficial indica que el límite de uso se renueva cada cinco horas, hasta un límite semanal, y que sin plan pagado los límites pueden restringirse antes cuando hay alta demanda. Para ver el tuyo: **Configuración** > **Límites de uso**. Con la cuenta institucional de la universidad, revisa el aviso de límite en tu cuenta.
- **Que no se use para entrenar**: con tu cuenta personal, inicia un **Chat temporal** (junto a **Nuevo chat**). No se usa para entrenar los modelos de Google y desaparece al salir: copia la respuesta antes. Para la segunda corrida, abre otro chat temporal. Otra opción: **Configuración y ayuda** > **Actividad** > desactiva **Conservar la actividad**. Con la cuenta institucional de la universidad no hay chat temporal; según la ayuda de Google Workspace, el contenido de esas cuentas no se somete a revisión humana ni se usa para entrenar modelos de IA generativa fuera del dominio de la universidad sin permiso.

## Si el envío no responde o se corta

En la prueba del curso de IA-3, Gemini, plan gratuito (Flash-Lite), dejó dos envíos sin respuesta y sin mensaje de error, sin sesión iniciada. Esta respuesta es más larga que la de IA-3. Si el envío no responde o la respuesta se corta antes del criterio 10, copia tu texto, abre un chat nuevo y vuelve a pegar el prompt completo. Si se corta de nuevo, inicia sesión con tu cuenta (en Gemini, la institucional) o usa otra de las tres herramientas con el mismo prompt.
