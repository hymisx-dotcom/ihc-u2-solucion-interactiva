# 2.7 Priorización de hallazgos

Responsable: Valentina González

Versión de referencia de lo que quedó en el informe, con la numeración de hallazgos HE-01 a HE-11, AC-01 a AC-14 y bitácora N° 1 a 14.

A partir de los 23 problemas de la Tabla 18 se arma una matriz que cruza severidad (1 a 3, porque no hubo hallazgos de nivel 4 ni de nivel 0) con frecuencia (baja, media o alta, según la Tabla 17). La regla es que la severidad manda y la frecuencia desempata: un problema mayor se atiende antes que uno menor aunque ocurra menos veces, y entre problemas de igual severidad se atiende primero el más frecuente.

## 2.7.1. Matriz de priorización (severidad por frecuencia)

| Severidad / Frecuencia | Frecuencia baja                   | Frecuencia media | Frecuencia alta        |
|----------------------------|---------------------------------------|----------------------|----------------------------|
| Severidad 3 (Mayor)        | Prioridad 2: G5, G13                  | Prioridad 1: G2, G3  | Prioridad 1: G1, G4        |
| Severidad 2 (Menor)        | Prioridad 3: G7 a G12 y G14 a G17     | Prioridad 2: G6      | Prioridad 2: sin hallazgos |
| Severidad 1 (Cosmético)    | Prioridad 4: G18, G19, G21, G22 y G23 | Prioridad 4: G20     | Prioridad 3: sin hallazgos |
| Severidad 0 (Sin problema) | Sin hallazgos                         | --                   | --                         |

*Tabla 19: "Matriz de priorización cruzando severidad y frecuencia" (Elaboración propia).*

## 2.7.2. Orden de atención definido

- Prioridad 1: problemas mayores y frecuentes (G1, G2, G3 y G4). Son la confirmación al publicar en el foro (G1), el aviso cuando la voz o el micrófono fallan (G2), el contraste del resaltado de lectura (G3) y el control de la lectura una vez cerrado el panel (G4). G1 y G2 están en el foro y G3 y G4 en la tarea principal, así que corregirlos mejora las dos tareas más débiles.

- Prioridad 2: mayores poco frecuentes y menores con recurrencia (G5, G6 y G13): el botón «Aa» que desaparece al 400 %, la lectura que parte siempre desde el inicio y la diapositiva ampliada que solo se mueve arrastrándola. G5 y G13 no aparecieron en la prueba, pero dejan sin una función completa a quien amplía mucho la página o no usa mouse.

- Prioridad 3: problemas menores de baja frecuencia (G7 a G12 y G14 a G17). Agrupan los ajustes de accesibilidad técnica (G10, G11, G12, G14 y G15), los del panel (G8 y G9) y los de ubicación de controles (G7, G16 y G17). G7 hay que validarlo antes con una prueba en celular.

- Prioridad 4: ajustes cosméticos (G18 a G23). Son el ciclo de velocidad, el aviso previo del micrófono, las dudas sobre el guardado, el tope de «A+» y el zoom, y los detalles de navegación del prototipo. Se corrigen si sobra tiempo.
