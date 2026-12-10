
---

## Introducción

En la Unidad 2 el grupo diseñó una aplicación para consultar y reservar salas de estudio, y construyó un prototipo de media-alta fidelidad en Figma. El apartado 8.7 de esa unidad dejó explícitamente pendiente la validación con usuarios: el tiempo máximo de 45 segundos (RNF01), la comprensión de los tres estados de sala y la comprensión de la regla de llegada de 10 minutos.

Este informe evalúa ese prototipo y propone su siguiente iteración a partir de evidencia (Rogers et al., 2023). Combina tres fuentes: una evaluación heurística (Nielsen, 1994), una prueba de usabilidad con 3 a 5 personas, y una verificación de accesibilidad con técnicas medibles (WCAG 2.2).

---

## 10. Planificación de la evaluación

### 10.1 Objetivo

Determinar si una persona del perfil principal (estudiante de pregrado, 18 a 26 años) puede **consultar la disponibilidad de una sala y reservarla en tres toques y menos de 45 segundos**, entiende el estado de cada sala y comprende la regla de llegada, e identificar los problemas de usabilidad y accesibilidad que deben corregirse en la siguiente iteración.

Objetivos específicos:

1. Medir el desempeño en la tarea principal (éxito, tiempo, toques y errores) frente a las metas RNF01.
2. Verificar la comprensión de los tres estados de la sala (*Disponible*, *Se libera pronto*, *Ocupada*) y de la regla «confirma tu llegada dentro de 10 min o la sala se libera».
3. Medir la percepción de facilidad de uso (SEQ por tarea y SUS global).
4. Detectar problemas de accesibilidad verificables en el prototipo.

### 10.2 Perfil de participantes

| Aspecto | Definición |
| :--- | :--- |
| **Perfil** | Estudiantes de pregrado que han reservado o buscado salas de estudio, con uso habitual de teléfono móvil (usuario principal del apartado 1.2 de la Unidad 2). |
| **Cantidad** | 5 personas (mínimo exigido: 3). Cinco permite detectar la mayor parte de los problemas recurrentes en una prueba cualitativa (Nielsen, 2000). |
| **Exclusión** | Integrantes del grupo y quienes participaron en el diseño o conocen el prototipo. |
| **Reclutamiento** | Compañeros de la universidad fuera del grupo, por conveniencia. Es una muestra pequeña y no probabilística: los resultados no son generalizables. |
| **Consentimiento** | Se informa el propósito, que se evalúa el prototipo y no a la persona, y que pueden detenerse en cualquier momento. Los datos se registran con un código (P1 a P5), sin nombre. |

### 10.3 Tareas a evaluar

| ID | Tarea (lo que se le dice a la persona) | Éxito |
| :--- | :--- | :--- |
| **T1** | «Estás en el campus y necesitas una sala para 4 personas a las 14:00. Resérvala.» | Llega a P04 con la sala B-204 a las 14:00 sin ayuda. |
| **T2** | «Mira la lista de salas. ¿Qué significa cada color o etiqueta? ¿Cuál reservarías si necesitas una sala ahora?» | Reconoce los 3 estados y elige una sala *Disponible*. |
| **T3** | «Ya reservaste. ¿Qué tienes que hacer al llegar a la sala y qué pasa si no lo haces?» | Menciona confirmar la llegada y el plazo de 10 minutos. |
| **T4** | «Terminaste antes de tiempo. ¿Cómo dejas la sala para que otro estudiante la use?» | Señala *Liberar sala* como primera acción. |

T3 y T4 son de **comprensión y primer clic**, no de navegación: el prototipo solo conecta P02 → P03 → P04 (apartado 8.6 de la Unidad 2), por lo que las pantallas posteriores no existen.

### 1.4 Tipo de prueba

| Decisión | Elección | Justificación |
| :--- | :--- | :--- |
| Moderada o no moderada | **Moderada, presencial** | Permite observar dudas y preguntar el porqué, algo necesario con un prototipo de una sola ruta. |
| Cualitativa o cuantitativa | **Mixta, con predominio cualitativo** | Con 5 personas los números son indicativos. El valor está en los hallazgos observados. Las métricas dan una referencia contra las metas. |
| Técnica | Pensar en voz alta (*think-aloud*) en T1 y T2. | Revela el criterio con que la persona interpreta el tablero. |
| Dispositivo | Teléfono con el prototipo de Figma abierto (marco 390 × 844 px). | Coincide con el contexto de uso. |
| Duración | 15 minutos por sesión. | |

### 1.5 Roles y registro en cada sesión

| Rol | Función |
| :--- | :--- |
| **Moderador/a** | Lee el guion, entrega las tareas, no ayuda ni explica la interfaz. |
| **Observador/a** | Registra en la bitácora (anexo A): pasos, toques, errores, comentarios y tiempo con cronómetro, desde que se muestra P02 hasta que se muestra P04. |

**Guion resumido:** bienvenida y consentimiento (2 min) → T1 con *think-aloud* (3 min) → SEQ de T1 → T2, T3 y T4 (6 min) → SEQ de cada una → cuestionario SUS (2 min) → cierre y comentarios (2 min).

**Metas de referencia**

| Métrica | Meta | Origen |
| :--- | :--- | :--- |
| Tasa de éxito en T1 | ≥ 80 % (4 de 5) | Criterio del equipo |
| Tiempo en T1 | ≤ 45 s | RNF01 |
| Toques en T1 | 3 | RNF01 |
| Errores en T1 | 0 a 1 | Apartado 8.7, Unidad 2 |
| SEQ promedio | ≥ 5,5 de 7 | Referencia habitual (Sauro y Dumas, 2009) |
| SUS | ≥ 68 | Promedio de referencia (Sauro y Lewis, 2016) |

---