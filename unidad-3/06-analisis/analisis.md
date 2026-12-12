# 2.6 Análisis cualitativo y cuantitativo

Responsable: Valentina González

Versión de referencia de lo que quedó en el informe, con la numeración de hallazgos HE-01 a HE-11, AC-01 a AC-14 y bitácora N° 1 a 14.

Aquí se juntan los resultados de los apartados 2.2 a 2.5. Siguiendo la distinción de Rogers et al. (2023), primero se separan las observaciones cualitativas de los resultados cuantitativos y luego se agrupan los problemas por severidad y frecuencia para decidir qué corregir primero.

## 2.6.1. Hallazgos cualitativos y resultados cuantitativos

Los hallazgos cualitativos se ordenan en cuatro temas.

El primer tema es que el prototipo no responde cuando algo falla. Al publicar en el foro no aparece confirmación, y P2 y P3 dudaron de que su respuesta hubiera quedado (HE-06, N° 11 y 12). Con el micrófono bloqueado, el prototipo escribió un texto de ejemplo sin avisar y P2 creyó que lo había dicho él (HE-02, N° 10). Sin voz en español, el reproductor dice «Leyendo…» aunque no suene nada (HE-01).

El segundo tema es el control de la lectura. Al cerrar el panel, P2 y P4 no relacionaron el mini-reproductor con la lectura activa, y P2 necesitó ayuda (N° 4 y 5); con teclado, el foco se pierde al iniciar la lectura (AC-01). P1 dio la vuelta completa al ciclo para bajar la velocidad (N° 6) y P4, al detener y retomar, volvió al inicio (HE-05, N° 8).

El tercer tema son las dudas sobre dónde están los controles y qué hacen. P2 buscó «Aa» en su perfil (N° 1). P3 buscó un botón «Guardar», porque el aviso de guardado está fijo y no confirma nada (HE-09, N° 2), y siguió tocando «A+» después del tope (N° 3). P4 no supo volver a la vista completa en la clase en vivo ni si los demás veían su zoom (N° 13 y 14).

El cuarto tema son las barreras de accesibilidad y las decisiones de la Unidad 2 que no llegaron al prototipo. P2 no distinguía qué frase se leía, y el resaltado mide 1,14:1 y 1,66:1 (AC-13, N° 7). Al 400 % el botón «Aa» queda fuera de la pantalla (AC-14), la diapositiva ampliada no se mueve con teclado (AC-02) y con Escape el foco no vuelve a «Aa» (AC-04). El foco, el interruptor y el borde del campo del foro quedan bajo 3:1 (AC-05 a AC-07), y la letra llega solo a 150 % con controles bajo 44 px (HE-07, AC-11 y AC-12).

Los resultados cuantitativos son estos:

- Volumen de hallazgos. La evaluación heurística registró 11 hallazgos, la bitácora 14 y la evaluación de accesibilidad 14, en total 39 registros (Tabla 16). Diez son de severidad 3, diecinueve de severidad 2 y diez de severidad 1; no hubo catástrofes.

| Método                     | Severidad 3 | Severidad 2 | Severidad 1 | Total, por método |
|--------------------------------|-----------------|-----------------|-----------------|-----------------------|
| Evaluación heurística          | 2               | 6               | 3               | 11                    |
| Prueba con usuarios (bitácora) | 5               | 4               | 5               | 14                    |
| Evaluación de accesibilidad    | 3               | 9               | 2               | 14                    |
| **Total**                      | 10              | 19              | 10              | 39                    |

*Tabla 16: "Hallazgos registrados por método y severidad" (Elaboración propia, a partir de los apartados 2.2, 2.3 y 2.5).*

- Registros por participante. P2 tuvo 5 de los 14 registros de la bitácora, P4 tuvo 4, P3 tuvo 3, P1 tuvo 2 y P5 ninguno. Coincide con el SUS: P2 dio el puntaje más bajo (45).

- Desempeño y actitud. Los resultados de éxito, tiempo, SEQ y SUS están en las Tablas 9 a 11. Para el análisis importan dos datos: T2 es la única tarea bajo la meta de éxito y de SEQ (60 % y 4,4), y el SUS va de 45 (P2) a 95 (P5).

## 2.6.2. Agrupación por severidad y frecuencia

Para agrupar los hallazgos usamos dos criterios. La severidad es la escala de 0 a 4 de Nielsen (1994b, como se citó en Méndez Alegría, 2026), que ya se aplicó en los apartados 2.2, 2.3 y 2.5. La frecuencia se mide con cuántos participantes vivieron el problema y si además lo detectó una revisión experta, es decir, la evaluación heurística o la de accesibilidad (Tabla 17).

| Frecuencia | Criterio                                                                                       |
|------------|------------------------------------------------------------------------------------------------|
| Baja       | Lo detectó solo una revisión experta, o lo vivió un participante y no lo confirmó otra fuente. |
| Media      | Lo vivieron 2 participantes, o 1 participante y además lo detectó una revisión experta.        |
| Alta       | Lo vivieron 3 o más participantes, o 2 participantes y además lo detectó una revisión experta. |

*Tabla 17: "Criterio de frecuencia de los hallazgos" (Elaboración propia).*

Varios registros describen el mismo problema visto por métodos distintos, por ejemplo HE-06 y las anotaciones N° 11 y 12. Antes de agruparlos los juntamos, y los 39 registros quedaron en 23 problemas distintos (G1 a G23). Cuando un grupo reúne registros de severidad distinta, se conserva la mayor (Tabla 18).

| ID | Problema                                                                                               | Fuentes         | Participantes | Sev. | Frec. |
|--------|------------------------------------------------------------------------------------------------------------|---------------------|-------------------|----------|-----------|
| G1     | Publicar en el foro no da ninguna confirmación                                                             | HE-06; N° 11 y 12   | P2, P3            | 3        | Alta      |
| G2     | Sin voz o sin micrófono, el prototipo simula que funcionan y no avisa                                      | HE-01, HE-02; N° 10 | P2                | 3        | Media     |
| G3     | El resaltado de lectura casi no se distingue (1,14:1 y 1,66:1)                                             | AC-13; N° 7         | P2                | 3        | Media     |
| G4     | Al cerrarse el panel, el control de la lectura queda fuera de alcance (velocidad y foco)                   | AC-01; N° 4 y 5     | P2, P4            | 3        | Alta      |
| G5     | Con la página al 400 %, el botón «Aa» queda fuera de la pantalla                                           | AC-14               | Ninguno           | 3        | Baja      |
| G6     | Al detener y retomar, la lectura vuelve al inicio de la página                                             | HE-05; N° 8         | P4                | 2        | Media     |
| G7     | En el celular, «Aa» no muestra la palabra «Accesibilidad» (hipótesis)                                      | HE-03               | Ninguno           | 2        | Baja      |
| G8     | «Restablecer» borra todo sin confirmar                                                                     | HE-08               | Ninguno           | 2        | Baja      |
| G9     | El panel no indica dónde están el dictado y el zoom                                                        | HE-04               | Ninguno           | 2        | Baja      |
| G10    | Al cambiar de pantalla, el foco queda en el cuerpo y el título no cambia                                   | AC-03               | Ninguno           | 2        | Baja      |
| G11    | El nombre accesible de «A−» y «A+» no coincide con el texto visible                                        | AC-09               | Ninguno           | 2        | Baja      |
| G12    | Al cerrar con Escape, el foco no vuelve a «Aa»                                                             | AC-04               | Ninguno           | 2        | Baja      |
| G13    | La diapositiva ampliada solo se desplaza arrastrando                                                       | AC-02               | Ninguno           | 3        | Baja      |
| G14    | Bajo contraste del foco, el interruptor, el borde del campo y la marca de guardado                         | AC-05 a AC-08       | Ninguno           | 2        | Baja      |
| G15    | El prototipo no aplica la especificación de la Unidad 2 (modo oscuro, letra a 150 %, controles bajo 44 px) | HE-07; AC-11, AC-12 | Ninguno           | 2        | Baja      |
| G16    | Buscó el botón «Aa» en el perfil y tardó 47 s                                                              | N° 1                | P2                | 2        | Baja      |
| G17    | No encontró cómo restablecer la vista de la clase en vivo                                                  | N° 13               | P4                | 2        | Baja      |
| G18    | El ciclo de velocidad obliga a dar la vuelta completa                                                      | N° 6                | P1                | 1        | Baja      |
| G19    | Duda ante el permiso del micrófono                                                                         | N° 9                | P1                | 1        | Baja      |
| G20    | El guardado automático no se percibe                                                                       | HE-09; N° 2         | P3                | 1        | Media     |
| G21    | El tope de «A+» no avisa que se llegó al máximo                                                            | N° 3                | P3                | 1        | Baja      |
| G22    | Duda sobre si los demás ven el zoom                                                                        | N° 14               | P4                | 1        | Baja      |
| G23    | Detalles de navegación y maquetación (pista partida, enlaces que vuelven a Inicio, regiones sin nombre)    | HE-10, HE-11; AC-10 | Ninguno           | 1        | Baja      |

*Tabla 18: "Problemas agrupados por severidad y frecuencia" (Elaboración propia, a partir de los apartados 2.2, 2.3 y 2.5).*

G1 y G4 tienen frecuencia alta, cuatro grupos media y diecisiete baja. De los 23 problemas, 12 aparecieron en la prueba con usuarios y 11 solo en revisiones expertas; los seis que detectaron ambos métodos (G1, G2, G3, G4, G6 y G20) son los más confiables. G7 sigue siendo una hipótesis, porque T1 se hizo en computador.
