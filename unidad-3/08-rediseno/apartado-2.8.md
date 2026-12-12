# 2.8 Propuesta de rediseño e iteración

Versión de referencia de lo que quedó escrito en el informe.

La propuesta de rediseño toma el orden de atención que dejó el apartado 2.7 y define, para cada problema de la cabeza de esa lista, un cambio concreto en el prototipo. Son seis: los cuatro de Prioridad 1 (G1, G2, G3 y G4) y los dos de Prioridad 2 (G5 y G6). La pauta pide al menos tres, pero con estos seis quedan cubiertos los cinco problemas de severidad 3, que es el nivel más alto que alcanzó esta evaluación, y el único de frecuencia alta.

Los cuatro de Prioridad 1 son los que explican los resultados más bajos del apartado 2.4 y se reparten entre las dos tareas que quedaron peor. G1 y G2 están en el foro, la tarea T2, que terminó con 60 % de éxito sin ayuda, el único fracaso de la prueba y un SEQ de 4,4, la única meta de la planificación que no se cumplió. G3 y G4 están en la tarea principal, T1, y afectaron sobre todo a P2, el participante de 45 años con poca experiencia digital que fue el único que necesitó ayuda y el que puntuó 45 en el SUS.

Ninguno de los seis cambios agrega funciones nuevas. Todos corrigen el comportamiento de algo que el prototipo ya tiene, que es lo que corresponde en una iteración sobre un prototipo ya evaluado: si cambia el alcance, los resultados de los apartados 2.2 a 2.5 dejan de ser comparables con los de la siguiente ronda.

| ID | Problema | Cambio propuesto | Justificación |
| --- | --- | --- | --- |
| R1 | G1. Publicar en el foro no da ninguna confirmación. | Al pulsar Publicar, la respuesta se agrega al hilo sobre el campo de texto, el campo queda vacío y un aviso en una región aria-live dice que se publicó. Si el envío falla, lo escrito no se borra y el aviso explica qué pasó. | Visibilidad del estado del sistema (Nielsen, 1994). Hoy el botón no produce ningún cambio visible, así que nadie tiene cómo saber si su respuesta quedó registrada. Poner el aviso en una región aria-live hace que llegue también a quien navega con lector de pantalla, criterio 4.1.3, nivel AA (W3C, 2023). |
| R2 | G2. Con el micrófono bloqueado, el dictado escribe un texto de ejemplo sin avisar del error. | Separar la demostración del uso real. Si el permiso se niega o el reconocimiento falla, el campo de texto no se toca y el estado dice qué ocurrió y ofrece seguir con el teclado. El texto de ejemplo queda detrás de un botón aparte que lo anuncia como ejemplo. | Recuperación de errores y visibilidad del estado (Nielsen, 1994). El dictado es la vía de entrada prevista para el perfil con una mano o un brazo lesionado, que no tiene cómo verificar el resultado si el sistema le responde que quedó listo. Es el problema detrás del único fracaso de la prueba. |
| R3 | G3. El resaltado de lectura casi no se distingue. | Dejar de confiar solo en el fondo amarillo. La oración que se está leyendo lleva además una barra a la izquierda y un subrayado de 3 px en el color de acento: #2b59c3 en modo claro y #8fb0ff en modo oscuro. | El relleno amarillo mide 1,14:1 contra el blanco y 1,66:1 contra la superficie oscura, bajo los 3:1 que pide el criterio 1.4.11 de contraste no textual, nivel AA. El apartado 2.5 midió 13,61:1 para el texto sobre ese relleno, que es otra cosa: el texto se lee bien, lo que no se distingue es cuál oración está resaltada. Los colores de acento dan 6,33:1 y 7,73:1 sobre esas mismas superficies, y el subrayado deja de hacer que la indicación dependa del color, criterio 1.4.1, nivel A (W3C, 2023). |
| R4 | G4. Al cerrar el panel no se encuentra dónde cambiar la velocidad. | El reproductor deja de usar un botón que va rotando entre velocidades. En su lugar muestra el texto Velocidad 1x y, al pulsarlo, despliega las mismas opciones que ofrece el panel. | Reconocer antes que recordar (Nielsen, 1994). El control ya existe, pero su texto visible es solo 1x y no se lee como velocidad, así que dos participantes volvieron a buscarlo en el panel que acababan de cerrar. El cambio corrige de paso que el nombre accesible del botón, Cambiar velocidad, no contenga su texto visible, criterio 2.5.3, nivel A (W3C, 2023). |
| R5 | G5. Con el navegador al 400 %, el botón Aa queda fuera de la pantalla. | Permitir que la barra superior se reparta en más de una línea en vez de mantener una fila única de alto fijo, de modo que el botón Aa baje a la línea siguiente en lugar de salirse por la derecha. | Criterio 1.4.10 de reajuste, nivel AA (W3C, 2023). Quien amplía al 400 % es justamente el perfil que el panel busca atender, y sin ese botón pierde el acceso a todo el panel. No apareció en la prueba porque nadie amplió tanto, pero quedó en severidad 3 por lo que deja sin acceso. |
| R6 | G6. Al detener y retomar, la lectura vuelve al inicio de la página. | Guardar la oración en que quedó la lectura al detenerla. Si se vuelve a pulsar Escuchar en la misma pantalla, el reproductor ofrece continuar desde ahí o partir de nuevo. | Control y libertad del usuario (Nielsen, 1994). Detener es hoy la única manera de interrumpir la lectura para hacer otra cosa, y hacerlo obliga a escuchar de nuevo todo lo anterior. Lo registraron la revisión heurística y P4 en la prueba. |

*Tabla 18: "Propuestas de rediseño para los problemas de Prioridad 1 y 2" (Elaboración propia).*

## 2.8.1. Alcance de los cambios

R1 y R2 son el mismo problema visto en dos funciones del foro. El prototipo resolvió que, cuando algo no se puede hacer de verdad, se siga adelante con un reemplazo silencioso: el botón Publicar no responde y el dictado escribe un texto preparado de antemano. Ese reemplazo tiene sentido mientras el prototipo sirve para mostrar el flujo en una presentación, y deja de tenerlo cuando alguien lo está probando para decidir si la solución le sirve. El cambio de fondo es que el modo de demostración quede separado del comportamiento real y se anuncie como tal.

R3 y R5 se resuelven en la hoja de estilos y no cambian lo que el prototipo hace. R3 agrega dos propiedades a la regla de la oración activa y R5 reemplaza el alto fijo de la barra superior por un alto mínimo que permite quebrar línea. Son los dos cambios más baratos de los seis y los dos que se pueden verificar con los mismos scripts del apartado 2.5, porque se miden con el cálculo de contraste y con la prueba de reajuste al 400 %.

R4 y R6 tocan el reproductor de lectura. R4 es un cambio de rótulo y de comportamiento del botón de velocidad, y R6 obliga a guardar en qué oración iba la lectura antes de detenerla. Ninguno de los dos modifica el panel ni la forma en que se guardan los ajustes.

Para cerrar la iteración hay que volver a medir. Las tres tareas y las cuatro métricas del apartado 2.1 quedan iguales, se repite la prueba con participantes del mismo perfil y se comparan los resultados con la Tabla 11. Lo que debería moverse es la tasa de éxito de T2, que hoy está en 60 %, su SEQ de 4,4 y el puntaje de los participantes con menos experiencia digital, que es donde el SUS promedio de 73,5 esconde la mayor diferencia. R3 y R5 se vuelven a pasar por los scripts de 05-evaluacion-accesibilidad, que entregan el mismo dato antes y después sin depender de quién lo mire.

## 2.8.2. Qué queda para la siguiente iteración

Dos problemas de Prioridad 3 conviene adelantarlos si hay tiempo, porque cuestan poco y son los que faltan para que las tres tareas se puedan completar sin mouse. G12 es que al cerrar el panel con Escape el foco no vuelve al botón Aa, y G13 es que la diapositiva ampliada de la clase en vivo solo se desplaza arrastrándola. Los dos se resuelven devolviendo el foco y atendiendo las flechas del teclado, sin cambiar nada de lo que se ve.

G14 y G15 vienen del mismo origen: el prototipo no llegó a aplicar las decisiones del apartado 7 de la Unidad 2. El modo oscuro quedó en un gris casi negro en vez del gris medio que se había especificado, el interruptor apagado y el indicador de foco en modo claro quedaron bajo contraste, la letra llega al 150 % y no al 200 % que exige el criterio 1.4.4 y los botones del panel miden menos de los 44 por 44 píxeles que el propio grupo fijó como requisito. Alinear el prototipo con esa especificación cierra los dos grupos de una vez.

Queda pendiente probar el prototipo con un lector de pantalla, que no alcanzó a hacerse en esta evaluación, y confirmar G7 en un celular real: la tarea T1 se hizo en computador, así que por ahora es una hipótesis y no un hallazgo.

Los ajustes cosméticos de Prioridad 4 (G18 a G22) se dejan para el final. Son dudas puntuales y molestias de recorrido que no impidieron terminar ninguna tarea.

## Nota sobre la numeración

La tabla quedó como Tabla 18 siguiendo la numeración del informe hasta la Tabla 16 del apartado 2.6. La matriz del apartado 2.7 está rotulada como Tabla 15 y debería ser Tabla 17.
