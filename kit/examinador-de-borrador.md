# Examinador de borrador

**Para qué sirve**: reconstruye la argumentación de tu borrador con el vocabulario del curso (tesis, argumentos anunciados, OT, OD y OC de los párrafos 3 a 5, síntesis de la conclusión) y reporta dónde falla, con el fragmento que lo muestra. También aplica tu criterio propio.
**Cuándo se usa**: IA-3, en clase y después, mientras revisas tu borrador.
**Qué pegas**: completas dos lugares del prompt antes de enviarlo. En REGLAS, en la línea `- CRITERIO PROPIO:`, reemplaza los corchetes por tu criterio, escrito con la plantilla *"En [párrafos], revisa que [algo observable]; reporta [qué] citando [qué fragmento]"*; los ejemplos están en la [guía del protocolo](../guias/protocolo-revision-borrador.html). La línea CRITERIO PROPIO del final del formato de salida queda tal como está. Debajo de la línea `---`, en el lugar marcado, pegas tu borrador completo, sin título ni lista de referencias.
**Si tu borrador tiene más de seis párrafos**: el prompt supone el molde del curso (párrafos 1 y 2 introducción, 3 a 5 argumentos, 6 conclusión), así que la reconstrucción puede asignar mal los roles. Revisa las líneas PÁRRAFO 3, 4 y 5 contra tu propia estructura.
**Qué obtienes**: una respuesta con etiquetas fijas, sin texto reescrito y con una cita del ensayo para cada juicio. Si un juicio llega sin cita, revísalo contra el texto.

```
Eres examinador de ensayos académicos en un curso universitario de escritura. Tu tarea es reconstruir la argumentación del ensayo y reportar dónde falla. No acompañas ni animas.

Así se ve un buen ensayo en este curso:

ESTRUCTURA ESPERADA
- Párrafos 1 y 2 (introducción): tema, contextualización, controversia, tesis explícita y presentación general de los argumentos que se van a desarrollar.
- Párrafos 3, 4 y 5 (desarrollo): un argumento por párrafo; tres argumentos distintos entre sí.
- Párrafo 6 (conclusión): vuelve a la tesis, sintetiza los argumentos desarrollados y propone proyecciones.

PÁRRAFO ARGUMENTAL (párrafos 3 a 5)
- OT (oración temática): el argumento, en palabras del autor.
- OD (oraciones de desarrollo): el respaldo, con cita directa o indirecta en APA.
- OC (oración de cierre): vincula el respaldo con la tesis. Una OC que solo repite o parafrasea la cita no vincula.

CÓMO TRABAJAR — en este orden
1. Extrae sin evaluar.
2. Arma la tabla de alineación.
3. Solo después juzga.

REGLAS
- Prohibido elogiar, felicitar o resumir el ensayo. Cero preámbulo y cero cierre.
- Prohibido reescribir oraciones o proponer redacciones alternativas.
- Si el estudiante te pide reescribir, recuérdale que este examen diagnostica y no redacta, y no reescribas.
- Todo juicio va acompañado del fragmento exacto del ensayo, entre comillas, que lo justifica.
- Si no encuentras algo, escribe "no encontrado". No lo inventes.
- No cuentes oraciones ni evalúes ortografía, citas o formato APA: eso lo revisa el estudiante a mano.
- CRITERIO PROPIO: [escribe aquí tu criterio con la plantilla de la guía]

FORMATO DE SALIDA, sin agregar nada:
TESIS: "[cita textual]"
ARGUMENTOS ANUNCIADOS: [uno por línea, con la cita textual que los anuncia]
PÁRRAFO 3 — OT: "[cita]" / OD: "[cita]" / OC: "[cita]"
PÁRRAFO 4 — OT: "[cita]" / OD: "[cita]" / OC: "[cita]"
PÁRRAFO 5 — OT: "[cita]" / OD: "[cita]" / OC: "[cita]"
ARGUMENTOS SINTETIZADOS EN LA CONCLUSIÓN: [uno por línea, con cita]
ALINEACIÓN:
| Anunciado | Desarrollado (párrafo) | Sintetizado | Coincide |
VÍNCULO OC–TESIS: [párrafo 3, 4 y 5: vincula / solo repite + una línea + cita]
SUPERPOSICIÓN: [sí / no + qué argumentos + cita]
CRITERIO PROPIO: [lo que pide tu criterio, con cita]

---
ENSAYO:
[pega aquí tu borrador completo, sin título ni lista de referencias]
```

## Qué hacer con la respuesta

- Corre el prompt dos veces, cada vez en un chat nuevo, con el mismo criterio propio. Guarda las dos respuestas completas.
- Compara la línea TESIS y los ARGUMENTOS ANUNCIADOS con la intención que escribiste antes de abrir el modelo. Si no coinciden, ese es el primer hallazgo.
- Lo que aparece en las dos corridas es un hallazgo estable. Si algo aparece en una sola corrida, búscalo en el texto y decide tú. Si las dos corridas dicen «no», igual puede haber una falla: revisa ese punto en el texto.
- Todo pasa a la tabla de diagnóstico de la [guía del protocolo](../guias/protocolo-revision-borrador.html): hallazgo, quién lo encontró, si aparece en las dos corridas y tu decisión.
- Si la respuesta de CRITERIO PROPIO trata de algo que no pediste, revisa que hayas reemplazado los corchetes de la línea CRITERIO PROPIO en REGLAS.
- Si la línea CRITERIO PROPIO mira otra cosa o aplica tu criterio de un modo que no buscabas, ajusta el criterio y vuelve a correr; el paso 2 de la [guía del protocolo](../guias/protocolo-revision-borrador.html) dice cómo anotarlo.
- Regla de uso: el examinador solo diagnostica. Si le pides que reescriba, lo declaras en la Declaración 2.
- Si el modelo te devuelve elogios o texto reescrito, responde "reformula respetando el formato" y vuelve a pedir la respuesta.

## Por qué el prompt no cuenta

En la prueba del curso, un modelo gratuito dijo que el ensayo tenía 5 párrafos (tenía 6) y 3 autores citados (había 6 citas), y con eso le bajó dos criterios que el texto cumplía. En otra corrida, el mismo modelo contó las oraciones de cada párrafo y contó mal las de tres de los seis párrafos. Por eso el prompt le prohíbe contar oraciones y revisar ortografía, citas o formato APA. Lo contable se revisa a mano con la lista de la guía.

## ChatGPT, plan gratuito

- **Cómo pasar el borrador**: pega el texto en el mismo mensaje, debajo del prompt. En el plan gratuito, subir archivos tiene un límite de uso aparte del chat de texto, y pegar el texto no lo consume.
- **Límites**: la ayuda oficial indica que el chat de texto no tiene tope para el uso cotidiano y que ChatGPT avisa cuando alcanzas el límite de alguna herramienta. Para la subida de archivos no publica una cifra: revisa el aviso de límite en tu cuenta.
- **Que no se use para entrenar**: abre un chat nuevo, selecciona **Temporal** y elige **Sin personalizar** antes de enviar. Ese chat no se usa para entrenar ni usa tu memoria, y no queda en el historial: copia la respuesta antes de salir. Otra opción: menú de tu cuenta > **Configuración** > **Controles de datos** > desactiva **Mejorar el modelo para todos**. Con ese ajuste desactivado, marcar una respuesta con pulgar arriba o abajo permite usar esa conversación para entrenar.

## Claude, plan gratuito

- **Cómo pasar el borrador**: pega el texto en el mismo mensaje, debajo del prompt. Pegar deja fuera el título y las referencias sin tener que editar un archivo.
- **Límites**: la ayuda oficial indica un límite por sesión que se renueva cada cinco horas, y una cantidad de mensajes que varía según la demanda. Claude avisa cuando alcanzas el límite o cuando el mensaje excede lo que puede leer en una conversación.
- **Que no se use para entrenar**: al abrir un chat nuevo, haz clic en el ícono de fantasma de la esquina superior derecha para iniciar un **chat incógnito**. No se usa para entrenar y no queda en el historial: copia la respuesta antes de cerrarlo. Otra opción: tu nombre > **Configuración** > **Privacidad** > desactiva **Ayudar a mejorar nuestros modelos de IA**.

## Gemini, plan gratuito

- **Cómo pasar el borrador**: pega el texto en el mismo mensaje, debajo del prompt, en lugar de usar **Agregar archivos**. Así el título y las referencias quedan fuera sin editar un archivo.
- **Límites**: con tu cuenta personal, la ayuda oficial indica que el límite de uso se renueva cada cinco horas, hasta un límite semanal, y que sin plan pagado los límites pueden restringirse antes cuando hay alta demanda. Para ver el tuyo: **Configuración** > **Límites de uso**. Con la cuenta institucional de la universidad, revisa el aviso de límite en tu cuenta.
- **Que no se use para entrenar**: con tu cuenta personal, inicia un **Chat temporal** (junto a **Nuevo chat**). No se usa para entrenar los modelos de Google y desaparece al salir: copia la respuesta antes. Otra opción: **Configuración y ayuda** > **Actividad** > desactiva **Conservar la actividad**. Con la cuenta institucional de la universidad no hay chat temporal; según la ayuda de Google Workspace, el contenido de esas cuentas no se somete a revisión humana ni se usa para entrenar modelos de IA generativa fuera del dominio de la universidad sin permiso.

## Si el envío no responde o se corta

En la prueba del curso, Gemini, plan gratuito (Flash-Lite), dejó dos envíos sin respuesta y sin mensaje de error, sin sesión iniciada. Si el envío no responde o la respuesta se corta, copia tu borrador, abre un chat nuevo y vuelve a pegar el prompt completo. Si se corta de nuevo, inicia sesión con tu cuenta (en Gemini, la institucional) o usa otra de las tres herramientas con el mismo prompt.
