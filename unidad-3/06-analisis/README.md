# 6. Análisis cualitativo y cuantitativo

Responsable: Valentina González

Agrupa los hallazgos de los apartados 2, 3 y 5 por frecuencia y severidad, y separa lo cualitativo de los resultados numéricos.

## De dónde salen los hallazgos

| Origen | Archivo | Cuántos |
| --- | --- | --- |
| Evaluación heurística | [`../02-evaluacion-heuristica/hallazgos-heuristicos.csv`](../02-evaluacion-heuristica/hallazgos-heuristicos.csv) | 11 (`HE-01` a `HE-11`) |
| Prueba con usuarios | [`../03-prueba-usabilidad/bitacora.csv`](../03-prueba-usabilidad/bitacora.csv) | por definir |
| Evaluación de accesibilidad | [`../05-evaluacion-accesibilidad/hallazgos-accesibilidad.csv`](../05-evaluacion-accesibilidad/hallazgos-accesibilidad.csv) | 12 (`AC-01` a `AC-12`) |

Los tres usan la escala de severidad de Nielsen de 0 a 4, así que se pueden comparar directamente.

## Hallazgos que se repiten entre apartados

Ignacio dejó identificados tres pares que tienen la misma causa y que no deberían contarse dos veces en el conteo final.

| Par | Causa común |
| --- | --- |
| HE-07 y AC-06 | Los interruptores no muestran texto de estado |
| HE-07 y AC-11 | Los niveles de tamaño de letra llegan a 150 % y no a 200 % |
| HE-03 y AC-12 | El botón Aa en el celular: sin etiqueta y bajo los 44 x 44 px |

Si aparecen hallazgos equivalentes en la prueba con usuarios, conviene sumarlos al mismo grupo en vez de contarlos aparte. Un problema que la inspección detectó y que además le pasó a un participante real pesa más en la priorización, pero sigue siendo un problema.

## Qué va en esta carpeta

Lo que se genere para el análisis: la tabla consolidada de hallazgos agrupados, los conteos por severidad y por frecuencia, y los gráficos si los hay.
