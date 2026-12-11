## 16. Propuesta de rediseño e iteración

Este apartado propone la siguiente versión del prototipo a partir de los hallazgos priorizados en el apartado 15. Cada cambio se justifica con la evidencia recogida: la evaluación heurística (11) y la de accesibilidad (14), que son observaciones sobre el prototipo, y el escenario simulado de uso (12 y 13), que aporta hipótesis de frecuencia. El orden de atención es el de la matriz 15.3.

### 16.1 Alcance de la iteración

Se abordan los **siete problemas de prioridad 1 y 2** (P-01 a P-07), que incluyen los cinco problemas consolidados de severidad mayor (P-01, P-02, P-03, P-06 y P-07). Los tres problemas de prioridad 3 (P-08 a P-10) quedan en el *backlog* de la sección 16.4, porque no bloquean la tarea principal. La exigencia mínima era proponer cambios para tres hallazgos; aquí se cubren siete.

La maqueta de la propuesta se muestra a continuación. Las insignias **R1 a R7** corresponden a los cambios de la tabla 16.2.

![Propuesta de rediseño: P02 Salas, P03 Detalle de sala y P04 Pase de acceso en sus dos estados](../prototipo/rediseno_iteracion2.png)

*Figura 16.1. Maqueta de la iteración 2 del prototipo.*

### 16.2 Relación entre hallazgos priorizados, cambios y justificación

| Cambio | Hallazgo priorizado (índice) | Evidencia recogida | Cambio de diseño propuesto | Justificación |
| :---: | :--- | :--- | :--- | :--- |
| **R1** | **P-01** Regla de 10 minutos invisible (**9**) | **Observada:** H3 · A5: texto de ≈13 px, sin énfasis y bajo el botón. **Simulada:** U4 (3/5 no la verían) · T3: 40 % de comprensión, SEQ 4,4 | En P03, la regla pasa a un **recuadro con ícono de reloj** entre los bloques y el botón: «Tienes hasta las 14:10 para confirmar tu llegada. Si no llegas, la sala se libera.» Muestra la **hora límite exacta**, no solo «10 min». Texto de 14 px en peso 600. | Es la regla que decide si se conserva la sala (problema de origen, 1.1). La heurística 5 pide prevenir el error antes de que ocurra. Con la hora exacta, el usuario no tiene que calcular. Contraste del texto: 16,3 : 1. |
| **R2** | **P-02** Ambigüedad *Liberar sala* / *Cancelar reserva* (**9**) | **Observada:** H4, H5 · A2: ambos enlaces sin jerarquía. **Simulada:** U5 (3/5 dudarían o tocarían *Cancelar* primero) · T4: 40 %, SEQ 4,4 | Las acciones de P04 **dependen del estado de la reserva** (modelo conceptual, 3.2): <br>• **Reservada:** *Confirmar llegada* (botón principal) y *Cancelar reserva* con la nota «Si no vas a usarla». <br>• **En uso:** *Extender 30 min* («Necesito más tiempo») y *Liberar sala* («Ya terminé»). <br>*Cancelar reserva* pide confirmación («¿Cancelar la reserva de las 14:00?») y ofrece *Deshacer*. *Reportar un problema* queda como enlace subrayado y separado. | Cada momento muestra solo las acciones que corresponden, de modo que las dos acciones parecidas nunca compiten (heurísticas 2, 4 y 5). Se conservan las etiquetas definidas en 6.3. La nota en lenguaje del usuario explica la diferencia sin manual. |
| **R3** | **P-03** Filtros sin estado visible (**9**) | **Observada:** H1 · A4. **Simulada:** U1 (3/5 dudarían) · T1: 3,5 toques frente a 3 y una de cinco personas sin completar la reserva | Cada filtro muestra **su nombre y su valor**: «Campus / Norte ▾», «Fecha / Hoy, 10 dic ▾», «Personas / 4 ▾». Bajo ellos, un resumen: «2 disponibles · 1 se libera pronto · hace 5 s». | Heurística 1: el estado aplicado debe estar siempre visible. Elimina los toques de verificación y la desorientación que se anticipan en T1 (RNF01). El campus «Norte» es un ejemplo. |
| **R4** | **P-04** «Se libera pronto» sin tiempo (**6**) | **Observada:** H2. **Simulada:** U3 (3/5 pedirían los minutos) | La ficha agrega una línea: «**Libre a las 13:55 · en 15 min**» en ámbar oscuro (`#78350F`). | Permite decidir entre esperar o buscar otra sala sin abrir el detalle. Sigue el principio de no prometer disponibilidad inmediata (6.3). |
| **R5** | **P-05** Recuadro vacío en P03 (**4**) | **Observada:** H8 · A4: sin alternativa textual. **Simulada:** U2 (2/5) | La foto se reduce a **96 px** (de cerca del 20 % de la pantalla a menos del 12 %) y tiene texto alternativo. Si la sala no tiene foto, el recuadro **no se muestra**. | Sube los bloques horarios y la regla R1 a la zona visible sin *scroll*. Coincide con el apartado 7.5, que ubica las fotos en el tercer nivel de la jerarquía. |
| **R6** | **P-06** Fecha fija y bloques sin límites claros (**3**) | H6, H9 · A3: bloques 15:30 y 17:00 sin separación · RF02 pide elegir fecha | Selector de fecha **«Hoy, 10 dic ▾»** sobre los bloques. Cada bloque es un botón independiente de 44 px o más con **8 px de separación**. Tocar un bloque contiguo suma un segundo bloque, y el resumen se actualiza («14:00 a 17:00»). | Cumple RF02 y la relación *reserva a uno o más bloques consecutivos* del modelo conceptual (3.3). Heurística 3 (control del usuario) y reducción del riesgo de toque accidental (RNF03). |
| **R7** | **P-07** Botón *Extender 30 min* con bajo contraste e inconsistente (**3**) | H7 · A1: borde de ≈1,1 : 1 frente a los 3 : 1 exigidos (WCAG 1.4.11) | Los botones secundarios (*Extender 30 min*, *Liberar sala*, *Cancelar reserva*) comparten un mismo estilo: **borde de 1,5 px y texto en `#1D4ED8`**, 48 px de alto. Solo la acción principal del momento va rellena. | Borde y texto con 6,7 : 1 sobre blanco, sobre el mínimo de 3 : 1. Mantiene la regla de 7.5: solo la acción principal del momento tiene protagonismo. |

**Ajuste transversal de áreas táctiles.** Al medir las capturas del prototipo (escala 2,04), los filtros miden unos 32 dp, los botones principales entre 38 y 39 dp y los secundarios unos 33 dp. Superan el mínimo de WCAG 2.5.8 (24 px), pero quedan por debajo de lo que declara el apartado 7.5 (44, 52 y 48 px). La iteración aplica los tamaños declarados: **52 px** en botones principales, **48 px** en secundarios y **44 px o más** en filtros y bloques, con 8 px de separación.

### 16.3 Especificación de los cambios

| Cambio | Pantalla | Especificación para el prototipo en Figma |
| :---: | :---: | :--- |
| **R1** | P03 | Componente *aviso*: fondo `#EFF6FF`, borde 1,5 px `#1D4ED8`, radio 14 px, ícono de reloj 22 px, texto Inter 14 px/600 en `#111827`. Va entre los bloques y la barra de resumen. La hora límite se calcula como inicio del bloque + 10 min. |
| **R2** | P04 | Dos variantes del componente *pase*: **Reservada** (etiqueta azul clara) y **En uso** (con la hora de llegada). Se pasa de una a otra al tocar *Confirmar llegada*, con el mensaje «Llegada confirmada. La sala es tuya hasta las 15:30.» (7.6). Diálogo de cancelación con botones *Volver* y *Cancelar reserva*. |
| **R3** | P02 | Filtros de 52 px de alto con etiqueta de 11 px sobre el valor de 14 px/600. El filtro activo va relleno en `#1D4ED8`. Línea de resumen de 13 px con el sello de actualización. |
| **R4** | P02 | Línea adicional en la ficha *Se libera pronto*: Inter 13 px/600, `#78350F` (más de 8 : 1 sobre blanco y sobre el fondo ámbar claro de la etiqueta). |
| **R5** | P03 | Marco de imagen de 96 px de alto, radio 16 px, con texto alternativo «Foto de la sala B-204». Variante sin foto: el marco se elimina y el contenido sube. |
| **R6** | P03 | Chip de fecha de 44 px. Fila de bloques con *auto layout*, 8 px de separación y estado seleccionable por bloque. Mensaje de ayuda: «Toca un bloque contiguo para sumarlo». |
| **R7** | P04 | Variante *botón secundario*: 48 px, borde 1,5 px y texto `#1D4ED8`, con subtítulo de 12 px en `#4B5563` (7,6 : 1). |

### 16.4 Backlog (prioridad 3)

| Problema | Propuesta | Cuándo |
| :--- | :--- | :--- |
| **P-08** Sin filtro «Disponibles ahora» (H11, U6: 2/5) | Un chip «Ahora» junto a los filtros, que muestra solo las salas *Disponible* en el bloque en curso. | Siguiente iteración, tras repetir la prueba. |
| **P-09** Sin pantallas de error (H10) | Diseñar las tres pantallas ya redactadas en 7.6: bloque tomado por otra persona, sin salas disponibles y sin conexión. | Siguiente iteración. Requiere nuevas tareas de prueba. |
| **P-10** Microcopy (H12) | Corregir: «4 personas» (minúscula), «Hoy: elige un bloque», «Edificio B · piso 2 · hasta 6 personas» y «Confirma tu llegada…» (mayúscula inicial). | Se aplica ya, junto con R3 y R5. No necesita prueba. |

### 16.5 Cómo se comprobará la mejora

Los cambios son una **hipótesis de diseño**, no un resultado: la iteración no se ha probado. Como las sesiones con personas reales aún no se hacen, la comprobación tiene dos etapas, con el mismo guion de la sección 10 y al menos 3 personas por etapa:

1. **Línea base:** probar el prototipo actual (iteración 1) para obtener valores reales de partida (sección 12.4).
2. **Re-prueba:** repetir las tareas T1, T3 y T4 sobre la iteración 2 con personas que no participaron en la etapa anterior, y comparar con la línea base.

Los valores de la columna «Meta» son los de la planificación. Los valores de partida de T1, T3, T4, SEQ y SUS son **simulados** (sección 13) y se reemplazarán por los de la línea base; el de hallazgos de severidad 3 sí fue observado sobre el prototipo (secciones 11 y 14).

| Métrica | Valor de partida (simulado) | Meta de la iteración 2 | Cambios que la afectan |
| :--- | :---: | :---: | :---: |
| Comprensión de la regla de 10 min (T3) | 40 % | ≥ 80 % | R1 |
| Primer clic correcto al liberar sala (T4) | 40 % | ≥ 80 % | R2 |
| Éxito en T1 | 80 % (4 de 5) | ≥ 80 % | R3, R5, R6 |
| Tiempo en T1 (tareas exitosas) | 42,25 s | ≤ 45 s (mantener) | R3, R5, R6 |
| Toques en T1 (tareas exitosas) | 3,5 | 3 | R3 |
| SEQ promedio (T1 a T4) | 5,05 | ≥ 5,5 | R1 a R3 |
| SUS | 70,0 | ≥ 68 (sin empeorar) | Todos |
| Hallazgos de severidad 3 (heurísticos y de accesibilidad) | 6 (observados: H1, H3, H4, H5, H6 y A1) | 0 | R1 a R3, R6, R7 |

Con 3 a 5 personas las diferencias serán indicativas. La decisión de dar por buena la iteración se tomará mirando cada tarea y no solo el promedio.
