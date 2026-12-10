## 13. Métricas de usabilidad y experiencia de usuario (UX)

A partir de los registros obtenidos en las 5 sesiones de evaluación, se calcularon tanto las métricas objetivas de desempeño (eficiencia y eficacia) como las métricas subjetivas de percepción (SEQ y SUS), contrastándolas con los umbrales establecidos en la sección 10.

### 13.1 Resumen de métricas de desempeño y actitud

| Categoría | Métrica | Resultado obtenido | Meta definida | Estado | Interpretación |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Desempeño (Eficacia)** | Tasa de éxito en T1 (reserva completa) | **80 %** (4/5) | ≥ 80 % | Cumple | La mayoría logra reservar sin asistencia, aunque P3 falló por desorientación en los filtros superiores. |
| **Desempeño (Eficacia)** | Tasa de comprensión en T2 (estados) | **100 %** (5/5) | ≥ 80 % | Cumple | La codificación redundante (color, ícono y etiqueta) comunica eficazmente la disponibilidad. |
| **Desempeño (Eficacia)** | Tasa de comprensión en T3 (regla 10 min) | **40 %** (2/5) | ≥ 80 % | No cumple | El aviso ubicado bajo el botón principal pasa desapercibido para el 60 % de los usuarios. |
| **Desempeño (Eficacia)** | Tasa de comprensión en T4 (liberar sala) | **40 %** (2/5) | ≥ 80 % | No cumple | La ambigüedad semántica entre *Liberar sala* y *Cancelar reserva* induce a error en el primer clic. |
| **Desempeño (Eficiencia)** | Tiempo promedio en T1 | **46,6 s** (DE = 10,4 s) | ≤ 45 s (RNF01) | No cumple | Supera ligeramente el límite de 45 s debido a la vacilación inicial en filtros y exploración de P03. |
| **Desempeño (Eficiencia)** | Toques promedio en T1 | **4,0 toques** | 3 toques (RNF01) | No cumple | Se registra 1 toque extra en promedio por verificaciones redundantes en el filtro «Campus». |
| **Desempeño (Calidad)** | Errores promedio en T1 | **0,8 errores** | 0 a 1 error | Cumple | Dentro del margen tolerado, concentrado en toques exploratorios sin consecuencias irreversibles. |
| **Actitud (Por tarea)** | SEQ promedio global (T1 a T4) | **5,05 / 7,0** | ≥ 5,5 | No cumple | Mientras T2 alcanza 6,4, las tareas T3 y T4 bajan el promedio a 4,4 por la falta de claridad visual. |
| **Actitud (Global)** | Puntaje SUS promedio | **65,5 / 100** | ≥ 68,0 | No cumple | Se ubica levemente bajo el estándar aceptable (grado C / *Marginal alto*), reflejando fricción en reglas críticas. |

---

### 13.2 Desglose del cuestionario SUS (*System Usability Scale*)

Cada participante respondió los 10 ítems estándar de Brooke (1996) en escala Likert de 1 (muy en desacuerdo) a 5 (muy de acuerdo). Para el cálculo individual se restó 1 a los ítems impares ($\text{Ítem} - 1$), se restó de 5 a los ítems pares ($5 - \text{Ítem}$) y la suma resultante se multiplicó por $2,5$:

$$\text{SUS} = 2,5 \times \left[ \sum_{i \in \{1,3,5,7,9\}} (X_i - 1) + \sum_{j \in \{2,4,6,8,10\}} (5 - X_j) \right]$$

| Participante | Í1 | Í2 | Í3 | Í4 | Í5 | Í6 | Í7 | Í8 | Í9 | Í10 | Suma ajustada | Puntaje SUS |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 4 | 2 | 4 | 1 | 4 | 2 | 4 | 2 | 4 | 2 | 29 | **72,5** |
| **P2** | 4 | 2 | 4 | 2 | 3 | 3 | 4 | 2 | 3 | 2 | 25 | **62,5** |
| **P3** | 3 | 3 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3 | 21 | **52,5** |
| **P4** | 4 | 2 | 5 | 1 | 4 | 2 | 4 | 1 | 5 | 2 | 32 | **80,0** |
| **P5** | 3 | 2 | 4 | 2 | 3 | 2 | 4 | 2 | 3 | 2 | 25 | **60,0** |
| **Promedio** | — | — | — | — | — | — | — | — | — | — | **26,4** | **65,5** |

### 13.3 Síntesis interpretativa

Los resultados confirman que el flujo base de reserva es funcional (80 % de éxito en T1 y 100 % en identificación de estados en T2), pero las **fallas de jerarquía visual y microcopy** impiden alcanzar tanto la meta de velocidad (46,6 s frente a 45 s) como el umbral de usabilidad percibida (SUS = 65,5 frente a 68). En particular, la baja comprensión de la regla de 10 minutos (40 %) y de la acción de liberación de sala (40 %) representa un riesgo operativo directo en el uso real de la aplicación.
