# 2.8 Propuesta de rediseño e iteración

Versión de referencia de lo que quedó escrito en el informe.

La propuesta de rediseño toma los hallazgos que encabezan la priorización del apartado 2.7 y define para cada uno un cambio concreto en el prototipo. Los cuatro que se desarrollan acá son los de severidad 3, el valor más alto que alcanzó esta evaluación, y provienen de la evaluación heurística y de la revisión de accesibilidad. La pauta pide al menos tres.

Dos de ellos, HE-01 y HE-02, comparten la misma causa: cuando la voz o el micrófono no están disponibles, el prototipo simula que la función respondió en vez de avisar que falló. Los otros dos, AC-01 y AC-02, dejan fuera a quien navega solo con teclado. En los cuatro casos el problema afecta a las funciones que sostienen la propuesta, no a detalles de presentación.

| ID | Hallazgo | Cambio propuesto | Justificación |
| --- | --- | --- | --- |
| R1 | HE-01. Sin voz en español instalada, el reproductor indica "Leyendo..." y avanza el resaltado, pero no se escucha nada ni aparece aviso. | Comprobar las voces disponibles al abrir el panel. Si no hay ninguna en español, el botón Escuchar queda desactivado con un mensaje que explica la causa y ofrece seguir con la lectura visual. | Visibilidad del estado del sistema y recuperación de errores (Nielsen, 1994). El usuario cree que está escuchando el contenido cuando no hay sonido, y la lectura en voz alta es la función central de la solución. |
| R2 | HE-02. Si se niega el permiso del micrófono o este falla, el campo se llena con un texto de ejemplo y el estado dice "Listo", como si se hubiera dictado. | Separar la demostración del uso real. Ante un error de permiso o de micrófono, mostrar qué pasó y dejar el teclado como alternativa. El texto de ejemplo solo se inserta desde un botón que lo anuncia como tal. | La misma heurística de recuperación de errores. Además, el dictado es la vía de entrada prevista para el perfil con una mano o un brazo lesionado, que no tiene cómo verificar el resultado si el sistema le dice que funcionó. |
| R3 | AC-01. Al activar Escuchar con el teclado, el panel se cierra y el foco queda en el cuerpo de la página. Para pausar hay que tabular hasta el reproductor. | Mover el foco al botón Pausar cuando empieza la lectura, y devolverlo al botón Aa cuando el panel se cierra con Esc. | Criterio 2.4.3 de WCAG 2.2, nivel A (W3C, 2024). Quien navega con teclado puede iniciar la lectura pero no detenerla sin recorrer la página entera. |
| R4 | AC-02. En la clase en vivo, la diapositiva ampliada solo se desplaza arrastrando. Al 225 % las flechas del teclado no mueven la vista. | Que las flechas desplacen la vista ampliada y agregar botones de dirección junto a los controles de zoom que ya existen. | Criterios 2.1.1, nivel A, y 2.5.7 sobre movimientos de arrastre, nivel AA (W3C, 2024). Sin esto, ampliar la diapositiva sirve de poco porque no hay forma de recorrerla. |

*Tabla 12: "Propuestas de rediseño para los hallazgos de severidad 3" (Elaboración propia).*

## 2.8.1. Alcance de los cambios

R1 y R2 se resuelven juntos, porque los dos nacen de la misma decisión de diseño del prototipo: cuando una función del navegador no está disponible, continuar con un reemplazo silencioso. Ese reemplazo tiene sentido mientras el prototipo se usa para mostrar el flujo, pero no cuando alguien lo está probando para decidir si la solución sirve. El cambio consiste en que el modo de demostración sea explícito y quede separado del comportamiento real.

R3 y R4 no cambian la interfaz visible: agregan el manejo del foco y el desplazamiento con teclado que hoy no existen. Son los cambios de menor costo de los cuatro y los que más amplían a quiénes puede servir el prototipo, porque habilitan la tarea completa sin mouse ni pantalla táctil.

## 2.8.2. Qué queda para la siguiente iteración

Los hallazgos de severidad 2 no entran en esta propuesta, pero conviene dejarlos anotados porque tres de ellos se arreglan en el mismo trabajo. HE-07, AC-06 y AC-11 vienen de que el prototipo no aplicó las decisiones del apartado 7 de la Unidad 2: el modo oscuro quedó en un gris casi negro en vez del gris medio que se había especificado, los interruptores no muestran el texto de estado comprometido y el tamaño de letra llega al 150 % y no al 200 % que exige el criterio 1.4.4. Alinear el prototipo con esa especificación cierra los tres de una vez.

Queda pendiente también probar el prototipo con un lector de pantalla, que no alcanzó a hacerse en esta evaluación, y revisar los tamaños de los controles del panel, que no llegan a los 44 por 44 píxeles que el propio grupo fijó como requisito.

## Nota sobre la numeración

Las tablas quedaron como Tabla 12 y Tabla 13 asumiendo que los apartados 2.2 y 2.5 aportan siete tablas antes de estas. Si el grupo decide otro criterio de numeración, hay que corregirlas.
