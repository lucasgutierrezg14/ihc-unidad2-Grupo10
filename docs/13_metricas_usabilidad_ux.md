## 13. Métricas de usabilidad y experiencia de usuario (UX)

> **Datos simulados.** Las cifras de esta sección provienen del escenario simulado de la sección 12, no de sesiones con participantes reales. Sirven para mostrar cómo se calcula cada métrica y cómo se compara con las metas de la sección 10. No describen el desempeño real del prototipo.

Con los valores del escenario simulado se calcularon las métricas objetivas de desempeño (eficacia y eficiencia) y las métricas subjetivas de percepción (SEQ y SUS), contrastándolas con los umbrales establecidos en la sección 10.

### 13.1 Resumen de métricas de desempeño y actitud

| Categoría | Métrica | Resultado simulado | Meta definida | Estado frente a la meta | Interpretación |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Desempeño (Eficacia)** | Tasa de éxito en T1 (reserva completa) | **80 %** (4/5) | ≥ 80 % | Cumple | En el escenario, la mayoría reserva sin asistencia; P3 falla por desorientación en los filtros superiores. |
| **Desempeño (Eficacia)** | Tasa de comprensión en T2 (estados) | **100 %** (5/5) | ≥ 80 % | Cumple | Coherente con la codificación redundante del prototipo (color, ícono y etiqueta), que se observó en la revisión de accesibilidad. |
| **Desempeño (Eficacia)** | Tasa de comprensión en T3 (regla 10 min) | **40 %** (2/5) | ≥ 80 % | No cumple | Hipótesis: el aviso ubicado bajo el botón principal pasaría desapercibido para el 60 % de las personas. |
| **Desempeño (Eficacia)** | Tasa de comprensión en T4 (liberar sala) | **40 %** (2/5) | ≥ 80 % | No cumple | Hipótesis: la ambigüedad entre *Liberar sala* y *Cancelar reserva* induciría a error en el primer clic. |
| **Desempeño (Eficiencia)** | Tiempo promedio en T1 (solo tareas exitosas, n = 4) | **42,25 s** (DE = 4,2 s; mediana 41,5 s) | ≤ 45 s (RNF01) | Cumple | Cumple la meta. Siguiendo la práctica habitual (Sauro & Lewis, 2016), el tiempo se calcula solo con quienes completaron la tarea: en el escenario, P3 (64 s) no la completa y recibe ayuda del moderador, por lo que se excluye. Incluyéndolo, el promedio sería 46,6 s. |
| **Desempeño (Eficiencia)** | Toques promedio en T1 (solo tareas exitosas) | **3,5 toques** (4,0 con P3) | 3 toques (RNF01) | No cumple | Queda 0,5 toques sobre la meta, asociado a dudas sobre los filtros superiores (U1: P2 y P5 dudaron). |
| **Desempeño (Calidad)** | Errores promedio en T1 (solo tareas exitosas) | **0,5 errores** (0,8 con P3) | 0 a 1 error | Cumple | Dentro del margen tolerado, concentrado en toques exploratorios sin consecuencias irreversibles. |
| **Actitud (Por tarea)** | SEQ promedio global (T1 a T4) | **5,05 / 7,0** | ≥ 5,5 | No cumple | Mientras T2 alcanza 6,4, las tareas T3 y T4 bajan el promedio a 4,4 por la falta de claridad visual. |
| **Actitud (Global)** | Puntaje SUS promedio | **70,0 / 100** | ≥ 68,0 | Cumple | Se ubica levemente sobre el promedio de referencia (grado C). En el escenario, el rango individual (52,5 a 85,0) muestra experiencias dispares, y P3, quien no completa T1, da el puntaje más bajo. |

---

### 13.2 Desglose del cuestionario SUS (*System Usability Scale*)

*Respuestas simuladas.* Para cada participante simulado se fijaron las respuestas a los 10 ítems estándar de Brooke (1996), en escala Likert de 1 (muy en desacuerdo) a 5 (muy de acuerdo). Para el cálculo individual se restó 1 a los ítems impares ($\text{Ítem} - 1$), se restó de 5 a los ítems pares ($5 - \text{Ítem}$) y la suma resultante se multiplicó por $2,5$:

$$\text{SUS} = 2,5 \times \left[ \sum_{i \in \{1,3,5,7,9\}} (X_i - 1) + \sum_{j \in \{2,4,6,8,10\}} (5 - X_j) \right]$$

| Participante | Í1 | Í2 | Í3 | Í4 | Í5 | Í6 | Í7 | Í8 | Í9 | Í10 | Suma ajustada | Puntaje SUS |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 4 | 2 | 4 | 1 | 4 | 2 | 4 | 2 | 4 | 2 | 31 | **77,5** |
| **P2** | 4 | 2 | 4 | 2 | 3 | 3 | 4 | 2 | 3 | 2 | 27 | **67,5** |
| **P3** | 3 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 21 | **52,5** |
| **P4** | 4 | 2 | 5 | 1 | 4 | 2 | 4 | 1 | 5 | 2 | 34 | **85,0** |
| **P5** | 3 | 2 | 4 | 2 | 3 | 2 | 4 | 2 | 3 | 2 | 27 | **67,5** |
| **Promedio** | — | — | — | — | — | — | — | — | — | — | **28,0** | **70,0** |

### 13.3 Lectura del ejercicio

**Qué demuestra.** El procedimiento de medición funciona y es reproducible: el SUS se calcula con la fórmula de Brooke (70,0 en el escenario), el tiempo y los toques se calculan solo con las tareas exitosas (Sauro y Lewis, 2016) y cada métrica se compara con una meta definida antes de medir.

**Qué anticipa, como hipótesis.** Si las sesiones reales se parecieran al escenario, el flujo base de reserva sería funcional (T1 y T2 sobre sus metas), y las debilidades estarían en la comprensión de la regla de 10 minutos (T3) y de la acción de liberar la sala (T4), y en los filtros superiores. Esa lectura coincide con los hallazgos que sí se observaron sobre el prototipo: H1, H3, H4 y H5 en la evaluación heurística (sección 11) y A4 y A5 en la de accesibilidad (sección 14).

**Qué no permite afirmar.** Ninguna cifra de esta sección es evidencia del desempeño real del prototipo. Los valores se reemplazarán con los de las sesiones reales siguiendo el plan de la sección 12.4.
