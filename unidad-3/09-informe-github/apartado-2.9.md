<!--
BORRAR ESTE BLOQUE ANTES DE PEGAR EN EL INFORME.

Revisar primero:
1. Que el repositorio esté público y que la docente pueda abrirlo sin cuenta.
2. Que la tabla de trazabilidad coincida con lo que realmente quedó subido.
3. La numeración de las tablas. Daniela numeró correlativo (Tabla 1 a Tabla 4) e
   Ignacio numeró por apartado (Tabla 2.1, Tabla 5.1). Hay que elegir una de las
   dos y dejar todo el informe igual. Las tablas de acá quedaron sin número a
   propósito, para ponerles el que corresponda al final.
4. Si se sacan los anexos A y B del Word, revisar que el párrafo sobre la
   evidencia que vive solo en el repositorio siga diciendo la verdad.
-->

## 2.9 Repositorio GitHub y documentación del proceso

El trabajo de esta unidad quedó documentado en el mismo repositorio que usamos en la Unidad 2:

https://github.com/hymisx-dotcom/ihc-u2-solucion-interactiva

El repositorio es público y no requiere cuenta para revisarlo. El prototipo evaluado se puede abrir directamente en https://hymisx-dotcom.github.io/ihc-u2-solucion-interactiva/

### Organización

Mantuvimos la estructura de la Unidad 2 y agregamos la nueva unidad en una carpeta aparte, para que se pueda ver el diseño y su evaluación sin mezclarlos. Las carpetas `01-descubrimiento-requisitos` a `09-uso-github` de la raíz contienen el trabajo de diseño. La carpeta `unidad-3` contiene la evaluación, con una subcarpeta por cada apartado de esta pauta y el mismo criterio de nombre: el número del apartado y un nombre corto.

Cada carpeta tiene un archivo README que explica qué contiene y quién lo hizo. El prototipo no se movió ni se duplicó: sigue en `08-prototipado/prototipo`, que es la versión que evaluamos, y las pruebas apuntan a esa ruta.

| Carpeta de la Unidad 3 | Apartado | Qué contiene |
| --- | --- | --- |
| `01-planificacion` | 2.1 | Guion de moderación, consentimiento informado y los cuestionarios SEQ y SUS |
| `02-evaluacion-heuristica` | 2.2 | Los 11 hallazgos en CSV y las capturas que los respaldan |
| `03-prueba-usabilidad` | 2.3 | Bitácora de las sesiones y evidencia anonimizada |
| `04-metricas` | 2.4 | Datos por participante y el cálculo de las cuatro métricas |
| `05-evaluacion-accesibilidad` | 2.5 | Los 12 hallazgos, los 32 pares de contraste, los resultados de las dos ejecuciones y los scripts de las pruebas |
| `06-analisis` | 2.6 | Hallazgos agrupados por frecuencia y severidad |
| `07-priorizacion` | 2.7 | Matriz de priorización y lista ordenada |
| `08-rediseno` | 2.8 | Propuestas de cambio con su justificación |
| `09-informe-github` | 2.9 | Esta documentación |

### Cómo trabajamos

Cada integrante sube su apartado en su propia carpeta. Los cambios que afectan a otros apartados entran por rama y pull request, de modo que quede registrado quién los propuso y cuándo se incorporaron. Es el mismo mecanismo que usamos en la Unidad 2, donde los apartados 4 a 7 entraron por los pull request 1 al 4.

Los mensajes de commit van en español y dicen qué cambió. Después de subir algo, se agrega una fila en el registro de avances, que está en `09-uso-github/registro-avances.md` y cubre las dos unidades. Lo que acordamos como grupo, el reparto del trabajo y los criterios de diseño, está en `09-uso-github/acuerdos.md`. El historial de commits sirve como respaldo adicional, porque cada cambio queda con el nombre de quien lo hizo y la fecha.

### Evidencia que vive en el repositorio y no en el informe

La evaluación de accesibilidad generó más material del que cabe en un informe de la extensión que pide la pauta. Para que el documento se mantenga legible, dejamos en el repositorio lo que se puede revisar mejor en su formato original y citamos la ruta desde el apartado correspondiente:

Los scripts que ejecutaron las pruebas automáticas están en `unidad-3/05-evaluacion-accesibilidad/scripts`. Son cuatro archivos de Python que usan Playwright y axe-core para recorrer las seis pantallas del prototipo con el teclado, medir el tamaño de los controles, calcular el contraste de los pares de color y comparar los resultados entre ejecuciones.

Los resultados crudos están en `resultados` y `resultados-mac`, una carpeta por cada equipo en que se corrieron las pruebas. Ahí quedan los archivos JSON con el recorrido del foco, la salida de axe-core, el escalado del texto y el tamaño de los objetivos táctiles, además del CSV con los 32 pares de contraste. Tener las dos ejecuciones separadas permite revisar cuáles resultados se replicaron y cuáles dependen del equipo.

Las capturas que respaldan cada hallazgo están en las carpetas `capturas`, nombradas por lo que muestran.

Esta separación responde a lo que pide la pauta en este apartado: el informe consolida la evaluación y el repositorio documenta el proceso que la produjo. Quien quiera verificar un número del informe puede abrir el archivo que lo generó.

### Trazabilidad

Cada hallazgo del informe tiene un identificador que también aparece en el repositorio. Los heurísticos van de `HE-01` a `HE-11`, los de accesibilidad de `AC-01` a `AC-12` y los de la prueba con usuarios llevan el prefijo `PU-`. Los tres grupos usan la escala de severidad de 0 a 4 de Nielsen (1994), lo que permitió cruzarlos en la matriz de priorización del apartado 2.7 sin convertir ninguna escala.
