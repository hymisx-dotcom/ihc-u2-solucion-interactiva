# 6. Análisis cualitativo y cuantitativo

Responsable: Valentina González

Se consolidan los resultados de la evaluación heurística (2.2), la prueba de usabilidad (2.3), las métricas (2.4) y la evaluación de accesibilidad (2.5). Primero se separan las observaciones de los números y luego se agrupan los problemas por severidad y frecuencia.

## Hallazgos cualitativos

- **Falta de retroalimentación y confusión ante fallos.** Al tocar "Publicar" en el foro no hay confirmación, y P2 y P3 dudaron de que su respuesta quedara publicada (HE1, bitácora N° 11 y 12). Con el micrófono bloqueado, el prototipo escribió un texto de ejemplo sin avisar del error (HE9, N° 10).
- **Dificultad para ubicar y controlar la velocidad de lectura.** Al cerrar el panel, P2 y P4 no relacionaron el mini-reproductor con la lectura activa (N° 4 y 5). P1 tuvo que dar la vuelta completa al ciclo para bajar la velocidad (HE6, N° 6). Al detener y retomar, P4 volvió a escuchar desde el inicio (HE7, N° 8).
- **Búsqueda de controles y dudas sobre el alcance de las acciones.** P2 buscó "Aa" en su perfil (N° 1). P3 buscó un botón "Guardar" y siguió tocando "A+" más allá del tope (N° 2 y 3). P4 no supo cómo restablecer la vista de la clase en vivo ni si otros veían su zoom (N° 13 y 14).
- **Barreras de accesibilidad y decisiones de la Unidad 2 no reflejadas.** Resaltado de lectura con contraste de 1,14:1 y 1,66:1 (AC5, N° 7), pérdida de foco con Escape (AC2), zoom sin teclado (AC3), bajo contraste del interruptor y del foco (AC4), "Aa" fuera de pantalla al 400 % (AC6), y letra a 150 % y botones bajo 44 px (AC7).

## Resultados cuantitativos

Hallazgos registrados por método y severidad:

| Método | Severidad 3 | Severidad 2 | Severidad 1 | Total |
|---|---|---|---|---|
| Evaluación heurística | 2 | 5 | 2 | 9 |
| Prueba con usuarios (bitácora) | 5 | 4 | 5 | 14 |
| Evaluación de accesibilidad | 2 | 5 | 0 | 7 |
| **Total** | **9** | **14** | **7** | **30** |

Se revisaron 10 heurísticas: 9 con problemas y HE8 sin problema.

- **Registros por participante:** P2 5 de 14, P4 4, P3 3, P1 2, P5 0.
- **Tasa de éxito sin ayuda:** T1 80 % (4 de 5), T2 60 % (3 de 5), T3 80 % (4 de 5). Con ayuda: 100 %, 80 % y 100 %.
- **Tiempo mediano:** T1 154 s, T2 88 s, T3 45 s. Mediana para encontrar "Aa": 14 s.
- **Errores promedio:** T1 1,8, T2 1,4, T3 0,8.
- **SEQ promedio:** T1 5,2, T2 4,4, T3 5,8.
- **SUS promedio:** 73,5 (mediana 77,5), entre 45 (P2) y 95 (P5).

## Agrupación por severidad y frecuencia

Severidad: escala de 0 a 4 de Nielsen. Frecuencia:

| Frecuencia | Criterio |
|---|---|
| Baja | Lo detectó solo una revisión experta, o lo vivió un participante y no lo confirmó otra fuente. |
| Media | Lo vivieron 2 participantes, o 1 participante y además lo detectó una revisión experta. |
| Alta | Lo vivieron 3 o más participantes, o 2 participantes y además lo detectó una revisión experta. |

Los 30 registros quedan en 22 problemas distintos (G1 a G22):

| ID | Problema | Fuentes | Participantes | Sev. | Frec. |
|---|---|---|---|---|---|
| G1 | Publicar en el foro no da ninguna confirmación | HE1; N° 11 y 12 | P2, P3 | 3 | Alta |
| G2 | Con el micrófono bloqueado, el dictado escribe un texto de ejemplo sin avisar del error | HE9; N° 10 | P2 | 3 | Media |
| G3 | El resaltado de lectura casi no se distingue (1,14:1 y 1,66:1) | AC5; N° 7 | P2 | 3 | Media |
| G4 | Al cerrar el panel no se encuentra dónde cambiar la velocidad | N° 4 y 5 | P2, P4 | 3 | Media |
| G5 | Con el navegador al 400 %, el botón "Aa" queda fuera de la pantalla | AC6 | Ninguno | 3 | Baja |
| G6 | Al detener y retomar, la lectura vuelve al inicio de la página | HE7; N° 8 | P4 | 2 | Media |
| G7 | En el celular, "Aa" no muestra la palabra "Accesibilidad" (hipótesis) | HE2 | Ninguno | 2 | Baja |
| G8 | "Restablecer" borra todo sin confirmar y es muy pequeño | HE3 | Ninguno | 2 | Baja |
| G9 | Los avisos y los controles de velocidad son inconsistentes | HE4 | Ninguno | 2 | Baja |
| G10 | "Escuchar" está activo en pantallas sin texto | HE5 | Ninguno | 2 | Baja |
| G11 | El nombre accesible de "A−", "A+" y "1x" no coincide con el texto visible | AC1 | Ninguno | 2 | Baja |
| G12 | Al cerrar con Escape el foco no vuelve a "Aa" | AC2 | Ninguno | 2 | Baja |
| G13 | La diapositiva ampliada no se desplaza con teclado | AC3 | Ninguno | 2 | Baja |
| G14 | Bajo contraste del interruptor apagado y del foco en modo claro | AC4 | Ninguno | 2 | Baja |
| G15 | La letra llega solo a 150 % y los botones miden menos de 44 px | AC7 | Ninguno | 2 | Baja |
| G16 | Buscó el botón "Aa" en el perfil y tardó 47 s | N° 1 | P2 | 2 | Baja |
| G17 | No encontró cómo restablecer la vista de la clase en vivo | N° 13 | P4 | 2 | Baja |
| G18 | El ciclo de velocidad obliga a dar la vuelta completa | HE6; N° 6 | P1 | 1 | Media |
| G19 | Falta un aviso previo sobre el permiso del micrófono | HE10; N° 9 | P1 | 1 | Media |
| G20 | Duda sobre el guardado automático | N° 2 | P3 | 1 | Baja |
| G21 | El tope de "A+" no avisa que se llegó al máximo | N° 3 | P3 | 1 | Baja |
| G22 | Duda sobre si los demás ven el zoom | N° 14 | P4 | 1 | Baja |
