# Acuerdos del grupo

## Unidad 3

### Reparto del trabajo (09-12-2026)

Algunos apartados necesitan el resultado de otros, así que la tabla indica desde cuándo puede partir cada uno.

| Integrante | Apartados | Qué le toca | Depende de |
| --- | --- | --- | --- |
| Daniela Barrientos | 1 y armado del informe | Objetivo, perfil de participantes, tareas y tipo de prueba. Portada, índice, introducción, conclusión, formato y referencias en APA | Puede partir de inmediato |
| Ignacio Tabilo | 2 y 5 | Las 10 heurísticas de Nielsen con mínimo 5 hallazgos y su severidad. Accesibilidad con al menos dos técnicas, indicando cuál se usó en cada hallazgo | Puede partir de inmediato |
| Adolfo Gaete | 3 y 4 | Prueba con 3 a 5 personas, bitácora y evidencia. Una métrica de desempeño y una de actitud, con su interpretación | Apartado 1 |
| Valentina González | 6 y 7 | Hallazgos agrupados por frecuencia y severidad, separando lo cualitativo de lo numérico. Matriz que cruza severidad y frecuencia | Apartados 2, 3 y 5 |
| Demis Palomera | 8 y repositorio | Cambios para al menos 3 hallazgos priorizados, con su justificación. Orden del repositorio y documentación del proceso | Apartado 7 para el 8 |

El informe va entre 10 y 20 hojas sin contar portada, índice ni referencias, así que a cada uno le tocan dos o tres páginas. Quien se atrase avisa a tiempo, porque hay apartados que esperan a otros.

### Criterios de registro de hallazgos

Para que los hallazgos de los tres apartados que los producen se puedan juntar en el análisis:

Los identificadores llevan prefijo según su origen: `HE` para los heurísticos, `AC` para los de accesibilidad y el número de bitácora para los de la prueba con usuarios. Los tres usan la escala de severidad de Nielsen de 0 a 4, y en cada hallazgo se anota la frecuencia, el impacto y la persistencia, que son los factores con que esa escala se calcula.

Cuando un mismo problema aparece en más de un apartado, se agrupa y se cuenta una sola vez en el apartado 6. Esa agrupación le da a cada problema un segundo identificador, de `G1` a `G22`, y es el que usan el apartado 7 para priorizar y el 8 para proponer los cambios. La correspondencia entre los dos conjuntos queda en `unidad-3/06-analisis/analisis.md`.

### Pendiente de confirmar

Si los anexos con la salida de la terminal y el código de las pruebas se sacan del informe y quedan solo en el repositorio. Suman alrededor de ocho páginas y el límite es de veinte.

La numeración de tablas quedó mezclada: los apartados 1, 3 y 4 numeran de corrido (Tabla 1 a Tabla 11), los apartados 2 y 5 numeran por sección (Tabla 2.1, Tabla 5.1) y los apartados 6 a 9 vuelven a la numeración de corrido (Tabla 14 en adelante). Además la matriz del apartado 7 quedó rotulada como Tabla 15, número que ya usa el apartado 6, y debería ser Tabla 17.

## Unidad 2

### Reparto del trabajo (14-11-2026)

| Integrante | Apartados | Qué le toca |
| --- | --- | --- |
| Adolfo Gaete | 1 (parte A) y 3 | Problema de interacción, usuarios y persona, contexto de uso y modelo conceptual con diagrama |
| Daniela Barrientos | 1 (parte B) y 2 | Tarea principal, requisitos, alternativas, tabla comparativa y justificación |
| Ignacio Tabilo | 4 y 5 | Metáfora de interfaz y tabla de tipos de interacción |
| Valentina González | 6 y 7 | Mapa de contenidos, etiquetas, navegación, flujo de usuario y diseño visual y emocional |
| Demis Palomera | 8 y 9 | Prototipo, repositorio y URL para la entrega |

### Lo que decidimos

- El problema es que Blackboard muestra todo de una sola forma y las opciones de accesibilidad (Ally) no se ven.
- Usamos como persona a Camila Rojas, 23 años, que trabaja y estudia de noche. Es inventada.
- Elegimos la alternativa A, el panel integrado. La extensión de navegador no sirve en la app del celular y solo difundir Ally no arregla que haya que descargar los archivos.
- El prototipo es de media fidelidad y se puede navegar, para probar la tarea completa en computador y celular.

## Cómo trabajamos en el repositorio

Esto vale para las dos unidades.

Cada uno sube lo suyo en la carpeta de su apartado. La Unidad 2 está en las carpetas `01-` a `09-` de la raíz y la Unidad 3 en `unidad-3`.

Los cambios que tocan el trabajo de otro entran por rama y pull request, para que quede registrado quién los propuso. Quien trabaje desde un fork tiene que sincronizarlo con el repositorio principal antes de abrir el pull request, porque si no, el pull request revierte lo que se haya subido mientras tanto.

Los commits se escriben en español y dicen qué cambió, por ejemplo: "Apartado 5: tabla de tipos de interacción". Después de subir algo se agrega una fila en el registro de avances. El informe final de cada unidad va en la carpeta `informe`.
