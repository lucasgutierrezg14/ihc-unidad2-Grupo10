## 15. Análisis y priorización de hallazgos

### 15.1 Síntesis comparativa: resultados cuantitativos frente a hallazgos cualitativos

Para evitar sesgos de interpretación, se separaron los valores cuantitativos del **escenario simulado** (secciones 12 y 13) de las observaciones cualitativas hechas sobre el prototipo mediante inspección experta y revisión de accesibilidad. Las primeras son hipótesis; las segundas son observaciones reales.

| Dimensión | Resultados cuantitativos (simulados) | Hallazgos cualitativos (causas raíz) |
| :--- | :--- | :--- |
| **Eficiencia en reserva (T1)** | Tiempo promedio de **42,25 s** en tareas exitosas (cumple la meta RNF01 de ≤ 45 s), **3,5 toques** (supera la meta de 3) y **80 %** de éxito (P3 no completó la tarea). | Los filtros superiores no muestran su estado («Campus», «Hoy»), lo que llevaría a repetir toques de verificación (H1, A4). El recuadro vacío de fotografía en P03 distrae la exploración inicial (H8). |
| **Comprensión de reglas críticas (T3)** | Solo **40 %** (2/5) logra explicar la regla de confirmación de llegada y el plazo de 10 minutos; **SEQ = 4,4 / 7**. | La advertencia en P03 aparece en tipografía pequeña, gris y debajo del botón principal, quedando fuera del foco de atención antes de confirmar. |
| **Gestión de reserva activa (T4)** | Solo **40 %** (2/5) identifica *Liberar sala* como primera acción al desocupar antes de tiempo; **SEQ = 4,4 / 7**. | Existe ambigüedad semántica entre *Liberar sala* y *Cancelar reserva* (H4, H5). Además, *Cancelar reserva* y *Reportar un problema* comparten el mismo estilo visual sin jerarquía de riesgo. |
| **Lectura de estados (T2)** | **100 %** (5/5) identifica correctamente los tres estados y selecciona la sala disponible; **SEQ = 6,4 / 7**. | La combinación de color, ícono y etiqueta funciona correctamente, aunque la etiqueta *Se libera pronto* no indica cuántos minutos faltan (H2). |
| **Percepción global y accesibilidad** | Puntaje **SUS promedio de 70,0 / 100** (sobre el umbral de 68) y 5 hallazgos de accesibilidad documentados (apartado 14, estos sí medidos sobre el prototipo). | Los criterios de contraste se cumplen en general, pero la falta de bordes con contraste suficiente en acciones secundarias (P04) y la proximidad entre bloques horarios (P03) penalizan la confianza de uso. |

---

### 15.2 Consolidación por frecuencia y severidad

Al triangular las tres fuentes (evaluación heurística, escenario simulado de uso y accesibilidad), varios hallazgos convergieron sobre los mismos componentes de la interfaz. Se agruparon en **10 problemas únicos (`P-01` a `P-10`)**, asignando a cada uno su severidad de Nielsen (1 a 4) y su frecuencia **simulada** (0 a 5 participantes simulados; para hallazgos detectados únicamente en inspección experta o accesibilidad se asigna frecuencia base = 1). Las fuentes se identifican así: **H** = evaluación heurística (11), **U** = hipótesis de uso del escenario (12.3), **A** = accesibilidad (14).

| ID Único | Problema consolidado | Fuentes origen | Pantalla | Severidad (1–4) | Frecuencia simulada (0–5) | Índice de riesgo (Sev. × Frec.) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **P-01** | **Invisibilidad de la regla de confirmación en 10 minutos:** El aviso de caducidad pasa desapercibido bajo el botón principal y su texto es pequeño y de baja jerarquía visual. | H3, U4, A5 | P03 | 3 (Mayor) | 3/5 (60 %) | **9** |
| **P-02** | **Ambigüedad entre *Liberar sala* y *Cancelar reserva*:** Las personas podrían no distinguir cuándo usar cada acción ni percibir el riesgo destructivo de cancelar. | H4, H5, U5, A2 | P04 | 3 (Mayor) | 3/5 (60 %) | **9** |
| **P-03** | **Falta de estado explícito en filtros superiores:** Los *chips* «Campus» y «Hoy» no muestran el valor seleccionado ni atributos de estado accesible. | H1, U1, A4 | P02 | 3 (Mayor) | 3/5 (60 %) | **9** |
| **P-04** | **Falta de precisión temporal en estado *Se libera pronto*:** La etiqueta no indica cuántos minutos faltan para que la sala quede libre. | H2, U3 | P02 | 2 (Menor) | 3/5 (60 %) | **6** |
| **P-05** | **Recuadro vacío de fotografía desplazando bloques horarios:** Ocupa el 20 % superior de P03 sin aportar información y genera paradas vacías de foco. | H8, U2, A4 | P03 | 2 (Menor) | 2/5 (40 %) | **4** |
| **P-06** | **Rigidez en selección de fecha y bloques consecutivos:** P03 mantiene «Hoy» fijo y no permite encadenar bloques ni distinguir visualmente sus límites táctiles. | H6, H9, A3 | P03 | 3 (Mayor) | 1 (Inspección) | **3** |
| **P-07** | **Bajo contraste en botón *Extender 30 min* e inconsistencia de estilos:** Borde de ≈1,1:1 y mezcla de texto negro/azul en botones de igual jerarquía. | H7, A1 | P04 | 3 (Mayor) | 1 (Inspección) | **3** |
| **P-08** | **Ausencia de filtro rápido «Disponibles ahora»:** Obliga a explorar tarjetas manualmente cuando el estudiante busca uso inmediato. | H11, U6 | P02 | 1 (Cosmético) | 2/5 (40 %) | **2** |
| **P-09** | **Falta de vistas para estados de error:** No existen pantallas diseñadas para bloque tomado en paralelo, sin salas o pérdida de conexión. | H10 | P02–P04 | 2 (Menor) | 1 (Inspección) | **2** |
| **P-10** | **Inconsistencias menores de microcopy y puntuación:** Mayúsculas irregulares («4 Personas»), guiones sin espacio («Hoy-elige») y minúscula inicial. | H12 | P02–P03 | 1 (Cosmético) | 1 (Inspección) | **1** |

**Nota sobre la frecuencia.** Las frecuencias de 2/5 y 3/5 salen del escenario simulado y no son observaciones. Para los hallazgos detectados solo por inspección se asignó frecuencia 1, una convención del equipo. Los índices se confirmarán con las sesiones reales (secciones 12.4 y 16.5).

**Robustez de la priorización.** Los cinco problemas de severidad 3 (P-01, P-02, P-03, P-06 y P-07) son los mismos con o sin la frecuencia simulada, y los siete problemas de las prioridades 1 y 2 tienen al menos una fuente observada sobre el prototipo (H o A). Por eso el orden general no depende de los datos simulados; solo el orden fino dentro de cada nivel.

---

### 15.3 Matriz de priorización y orden de atención

Combinando severidad y frecuencia mediante el índice de riesgo ($\text{Sev.} \times \text{Frec.}$), los problemas se clasifican en tres niveles de intervención para la siguiente iteración del prototipo:

| Prioridad | Criterio de clasificación | Problemas incluidos | Orden de atención | Justificación de impacto |
| :---: | :--- | :---: | :---: | :--- |
| **Prioridad 1 (Crítica)** | Índice $\ge 9$ (Severidad Mayor + Alta frecuencia simulada) | **P-01, P-02, P-03** | **1.º al 3.º** | Resuelven directamente los fallos de comprensión anticipados en T3 y T4 (40 % en el escenario) y reducen los toques redundantes y la desorientación en T1 (meta: 3 toques). |
| **Prioridad 2 (Alta / Media)** | Índice entre $3$ y $6$ (Severidad Mayor puntual o Menor recurrente) | **P-04, P-05, P-06, P-07** | **4.º al 7.º** | Mejoran la toma de decisiones sobre salas por liberarse, limpian la jerarquía visual de P03 y corrigen barreras de contraste y toque (WCAG 1.4.11 y 2.5.8). |
| **Prioridad 3 (Baja)** | Índice $\le 2$ (Cosméticos o casos borde) | **P-08, P-09, P-10** | **8.º al 10.º** | Pulen la consistencia editorial, añaden atajos de eficiencia y completan flujos de contingencia sin bloquear la tarea principal. |

#### Matriz severidad × frecuencia

| Severidad \ Frecuencia simulada | 1 (solo inspección) | 2/5 (40 %) | 3/5 (60 %) |
| :--- | :---: | :---: | :---: |
| **4 · Catastrófico** | — | — | — |
| **3 · Mayor** | P-06, P-07 | — | **P-01, P-02, P-03** |
| **2 · Menor** | P-09 | P-05 | P-04 |
| **1 · Cosmético** | P-10 | P-08 | — |

Lectura: la esquina superior derecha concentra lo que se atiende primero (prioridad 1: P-01, P-02 y P-03). P-04, P-05, P-06 y P-07 forman la prioridad 2, y la zona inferior izquierda (P-08, P-09 y P-10) la prioridad 3.
