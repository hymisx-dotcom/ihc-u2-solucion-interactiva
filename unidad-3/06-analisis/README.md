# 6. Análisis cualitativo y cuantitativo

Responsable: Valentina González

Agrupa los hallazgos de los apartados 2, 3 y 5 por frecuencia y severidad, y separa lo cualitativo de los resultados numéricos.

## De dónde salen los hallazgos

| Origen | Archivo | Cuántos |
|---|---|---|
| Evaluación heurística | `../02-evaluacion-heuristica/hallazgos-heuristicos.csv` | 10 heurísticas revisadas (HE1 a HE10): 9 con problemas y HE8 sin problema |
| Prueba con usuarios | ihc-u2-solucion-interactiva/unidad-3/03-prueba-usabilidad
/bitacora.csv | 14 registros (N° 1 a 14) |
| Evaluación de accesibilidad | `../05-evaluacion-accesibilidad/hallazgos-accesibilidad.csv` | 7 (AC1 a AC7) |

Los tres usan la escala de severidad de Nielsen de 0 a 4, así que se pueden comparar directamente. En total son 30 registros, que se agrupan en 22 problemas distintos (G1 a G22).

## Hallazgos que se repiten entre apartados

Un mismo problema visto por métodos distintos se cuenta una sola vez, con la severidad mayor:

| Grupo | Fuentes | Causa común |
|---|---|---|
| G1 | HE1, N° 11 y 12 | Publicar en el foro no da confirmación |
| G2 | HE9, N° 10 | El dictado escribe texto de ejemplo sin avisar del error |
| G3 | AC5, N° 7 | El resaltado de lectura casi no se distingue |
| G4 | N° 4 y 5 | No se encuentra la velocidad al cerrar el panel |
| G6 | HE7, N° 8 | La lectura vuelve al inicio al retomar |
| G18 | HE6, N° 6 | El ciclo de velocidad obliga a dar la vuelta completa |
| G19 | HE10, N° 9 | Falta aviso previo del permiso del micrófono |

## Qué hay en esta carpeta

- `analisis.md`: hallazgos cualitativos, resultados cuantitativos y la tabla de problemas agrupados por severidad y frecuencia.llazgos agrupados, los conteos por severidad y por frecuencia, y los gráficos si los hay.
