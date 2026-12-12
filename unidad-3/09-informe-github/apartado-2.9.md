# 2.9 Repositorio GitHub y documentación del proceso

Versión de referencia de lo que quedó escrito en el informe.

El proceso de esta unidad quedó documentado en el mismo repositorio que usamos en la Unidad 2:

https://github.com/hymisx-dotcom/ihc-u2-solucion-interactiva

El repositorio es público y no requiere cuenta para revisarlo. El prototipo evaluado se puede abrir en https://hymisx-dotcom.github.io/ihc-u2-solucion-interactiva/

## 2.9.1. Organización

Mantuvimos la estructura de la Unidad 2 y agregamos la evaluación en una carpeta aparte, para que el diseño y su evaluación se puedan revisar por separado sin perder la continuidad entre los dos. Las carpetas 01 a 09 de la raíz contienen el trabajo de diseño y la carpeta unidad-3 contiene esta evaluación, con una subcarpeta por apartado y el mismo criterio de nombres. Cada carpeta tiene un archivo README que explica qué contiene y quién lo hizo.

El prototipo no se movió ni se duplicó. Sigue en 08-prototipado/prototipo, que es la versión que se evaluó, y los scripts de las pruebas apuntan a esa ruta.

| Carpeta | Apartado | Qué contiene |
| --- | --- | --- |
| 01-planificacion | 2.1 | Guion de moderación, consentimiento informado y los cuestionarios SEQ y SUS |
| 02-evaluacion-heuristica | 2.2 | Los hallazgos de la inspección en formato CSV y las capturas que los respaldan |
| 03-prueba-usabilidad | 2.3 | Bitácora de las sesiones y evidencia anonimizada |
| 04-metricas | 2.4 | Datos por participante y el cálculo de las cuatro métricas |
| 05-evaluacion-accesibilidad | 2.5 | Los hallazgos de accesibilidad, los 32 pares de contraste, los resultados de las dos ejecuciones y los scripts de las pruebas |
| 06-analisis | 2.6 | Los 30 registros agrupados en 22 problemas, por severidad y frecuencia |
| 07-priorizacion | 2.7 | Matriz de priorización y lista ordenada de atención |
| 08-rediseno | 2.8 | Propuestas de cambio con su justificación |
| 09-informe-github | 2.9 | Documentación del repositorio y del proceso |

*Tabla 19: "Correspondencia entre los apartados del informe y las carpetas del repositorio" (Elaboración propia).*

## 2.9.2. Cómo trabajamos

Cada integrante sube su apartado en su propia carpeta. Los cambios que afectan el trabajo de otro entran por rama y pull request, de modo que quede registrado quién los propuso y cuándo se incorporaron. Es el mismo mecanismo de la Unidad 2, donde los apartados 4 a 7 entraron por los pull request 1 al 4. Quien trabaja desde un fork lo sincroniza con el repositorio principal antes de abrir el pull request, para no revertir lo que se haya subido mientras tanto.

Los mensajes de commit van en español y dicen qué cambió. Después de subir algo se agrega una fila en el registro de avances, que está en 09-uso-github/registro-avances.md y cubre las dos unidades. Lo que acordamos como grupo, el reparto del trabajo y los criterios de registro de hallazgos, está en 09-uso-github/acuerdos.md. El historial de commits sirve de respaldo adicional, porque cada cambio queda con el nombre de quien lo hizo y la fecha.

## 2.9.3. Evidencia que queda en el repositorio

La evaluación de accesibilidad generó más material del que cabe en un informe de la extensión que pide la pauta. Para que el documento se mantenga legible, dejamos en el repositorio lo que se revisa mejor en su formato original y citamos la ruta desde el apartado que corresponde.

Los scripts que ejecutaron las pruebas automáticas están en unidad-3/05-evaluacion-accesibilidad/scripts. Son cuatro archivos de Python que usan Playwright y axe-core para recorrer las seis pantallas del prototipo con el teclado, medir el tamaño de los controles, calcular el contraste de los pares de color y comparar los resultados entre ejecuciones.

Los resultados sin procesar están en las carpetas resultados y resultados-mac, una por cada equipo en que se corrieron las pruebas. Ahí quedan los archivos con el recorrido del foco, la salida de axe-core, el escalado del texto y el tamaño de los objetivos táctiles, además del CSV con los 32 pares de contraste. Tenerlas separadas permite revisar cuáles resultados se replicaron y cuáles dependen del equipo. Las capturas que respaldan cada hallazgo están en las carpetas capturas, nombradas por lo que muestran.

Esta separación responde a lo que pide la pauta en este apartado: el informe consolida la evaluación y el repositorio documenta el proceso que la produjo. Quien quiera verificar un dato del informe puede abrir el archivo que lo generó.

## 2.9.4. Trazabilidad de los hallazgos

Cada hallazgo del informe tiene un identificador que también aparece en el repositorio. La evaluación heurística numera los suyos con el prefijo HE, la de accesibilidad con AC y la prueba con usuarios los cita por el número de bitácora. Los tres usan la escala de severidad de 0 a 4 de Nielsen (1994), así que se pudieron comparar en el apartado 2.6 sin convertir ninguna escala.

El apartado 2.6 juntó los registros que describían el mismo problema y les dio un segundo identificador, de G1 a G22, que es el que usan la matriz del apartado 2.7 y las propuestas del apartado 2.8. La correspondencia entre los dos conjuntos está en `unidad-3/06-analisis/analisis.md`, de modo que desde cualquier propuesta de rediseño se puede llegar al registro original y a la captura que lo respalda.
