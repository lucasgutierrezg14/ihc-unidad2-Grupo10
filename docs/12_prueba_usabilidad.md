## 12. Prueba de usabilidad con usuarios

### 12.1 Estado de la prueba

La sección 10 planificó cinco sesiones moderadas con estudiantes de pregrado. **Esas sesiones no se realizaron con participantes reales dentro del plazo de la entrega.** Por eso este informe no presenta resultados observados de la prueba con usuarios. En su lugar se hicieron dos cosas:

1. **Se dejó listo el instrumental** para ejecutarlas: guion de 15 minutos, hoja de registro por participante, cuestionarios SEQ y SUS, bitácora de hallazgos y una hoja de resumen que calcula las métricas de la sección 13 con las metas de la sección 10 (archivo `Kit_sesiones_usabilidad_Unidad3.xlsx`, en `/evidencias`).
2. **Se construyó un escenario simulado** con cinco participantes hipotéticos (P1 a P5), con valores fijados por el equipo como un caso plausible. Su propósito es comprobar de punta a punta el procedimiento de cálculo (SUS, tiempo en tareas exitosas, tasas de éxito) y el análisis de priorización.

| Qué es el escenario simulado | Qué no es |
| :--- | :--- |
| Un ejercicio para verificar el método de medición y de análisis. | Una observación de personas usando el prototipo. |
| Un conjunto de **hipótesis de uso** por confirmar. | Evidencia de que el prototipo cumple o no cumple las metas. |
| Una guía para ordenar qué preguntas hacer en las sesiones reales. | Una base única para las decisiones de rediseño. |

**Cómo se usa en el resto del informe.** Todas las cifras de P1 a P5 se rotulan como *simuladas*. Las decisiones de rediseño (sección 16) se apoyan primero en lo **observado sobre el prototipo**: la evaluación heurística (sección 11) y las mediciones de accesibilidad sobre sus capturas (sección 14). El escenario solo aporta hipótesis de frecuencia.

### 12.2 Escenario simulado: registro por participante

*Datos simulados. No corresponden a personas reales.*

| Participante | Éxito T1 | Tiempo T1 (s) | Toques T1 | Errores T1 | Éxito T2 | Éxito T3 | Éxito T4 | SEQ T1 | SEQ T2 | SEQ T3 | SEQ T4 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | Sí | 38 | 3 | 0 | Sí | Sí | No | 6 | 7 | 5 | 4 |
| **P2** | Sí | 42 | 4 | 1 | Sí | No | Sí | 5 | 6 | 4 | 6 |
| **P3** | No* | 64 | 6 | 2 | Sí | No | No | 3 | 6 | 3 | 3 |
| **P4** | Sí | 41 | 3 | 0 | Sí | Sí | Sí | 6 | 7 | 6 | 5 |
| **P5** | Sí | 48 | 4 | 1 | Sí | No | No | 5 | 6 | 4 | 4 |
| **Promedio / Total** | **80 % (4/5)** | **46,6 s** | **4,0** | **0,8** | **100 %** | **40 %** | **40 %** | **5,0** | **6,4** | **4,4** | **4,4** |

*\*En el escenario, P3 excede el umbral de tiempo y necesita una orientación mínima del moderador para identificar los filtros superiores.*

*Los promedios de tiempo, toques y errores de la fila final incluyen a P3. En el apartado 13 se calculan además solo con las tareas exitosas (42,25 s; 3,5 toques; 0,5 errores).*

### 12.3 Hipótesis de uso derivadas del escenario (bitácora simulada)

Cada fila es un problema que el escenario anticipa. Se redactó como hipótesis y no incluye citas textuales, porque no hubo participantes que las dijeran. La columna «Respaldo observado» indica si el mismo problema también se detectó mirando el prototipo (secciones 11 y 14).

| ID | Tarea / Pantalla | Hipótesis de uso | Frecuencia simulada | Respaldo observado | Sev. |
| :---: | :---: | :--- | :---: | :---: | :---: |
| **U1** | T1 (P02) | **Incertidumbre en filtros activos:** las personas dudarían si la lista ya muestra su campus o el día actual antes de explorar las salas. | 3/5 | H1, A4 | 3 |
| **U2** | T1 (P03) | **Fricción visual por el recuadro vacío de fotografía:** desplaza los bloques horarios hacia abajo y distrae la atención. | 2/5 | H8, A4 | 2 |
| **U3** | T2 (P02) | **Duda sobre el tiempo de espera en estado amarillo:** reconocerían que «Se libera pronto» es disponibilidad próxima, pero querrían saber los minutos exactos para decidir si esperan. | 3/5 | H2 | 2 |
| **U4** | T3 (P03) | **Invisibilidad de la regla de 10 minutos:** la mayoría no advertiría la condición de llegada, ubicada en letra pequeña bajo el botón principal. | 3/5 | H3, A5 | 3 |
| **U5** | T4 (P04) | **Confusión entre *Liberar sala* y *Cancelar reserva*:** al desocupar antes de tiempo, dudarían entre ambos enlaces o elegirían *Cancelar reserva*. | 3/5 | H4, H5, A2 | 3 |
| **U6** | T1 (P02) | **Ausencia de acceso rápido a «Ahora»:** quien busca inmediatez tendría que revisar cada tarjeta en lugar de filtrar la disponibilidad inmediata. | 2/5 | H11 | 1 |

Las seis hipótesis tienen respaldo en la inspección del prototipo; ninguna depende únicamente del escenario.

### 12.4 Plan para obtener datos reales

Para reemplazar el escenario por observaciones se seguirán estos pasos, con el instrumental del archivo `Kit_sesiones_usabilidad_Unidad3.xlsx`:

1. Convocar a **3 a 5 estudiantes** que no participaron en el diseño ni conocen el prototipo, con el perfil de la sección 10.2.
2. Ejecutar la sesión de 15 minutos con el guion y las cuatro tareas (T1 a T4), con un moderador y un observador por sesión.
3. Registrar en el kit, durante la sesión, el tiempo, los toques, los errores, el SEQ de cada tarea y el SUS, y completar la bitácora con lo observado.
4. Guardar la evidencia en `/evidencias`: hojas de registro completadas, cuestionarios y, con consentimiento, una foto o captura de cada sesión.
5. Reemplazar los valores simulados de las secciones 13 y 15, recalcular la priorización y revisar si cambia el orden de los cambios R1 a R7.

Las sesiones reales también establecen la **línea base** del prototipo actual, necesaria para comprobar después la iteración 2 (sección 16.5).
