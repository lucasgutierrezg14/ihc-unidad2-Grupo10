## 14. Evaluación de accesibilidad (WCAG 2.2)

Se auditó el prototipo navegable (pantallas P02, P03 y P04, marco 390 × 844 px) tomando como referencia las Pautas de Accesibilidad para el Contenido Web **WCAG 2.2 nivel AA** (W3C, 2023). Para asegurar resultados verificables, se aplicaron **tres técnicas de inspección**:

1. **Verificación de relación de contraste de color** (criterios WCAG 1.4.3 Contraste mínimo ≥ 4,5:1 para texto normal y 1.4.11 Contraste no textual ≥ 3:1).
2. **Inspección de tamaño de objetivo táctil y espaciado** (criterio WCAG 2.5.8 Tamaño del objetivo mínimo ≥ 24 × 24 CSS px y recomendación móvil ≥ 44 × 44 px).
3. **Recorrido secuencial de foco y semántica de lectores de pantalla / uso sin color** (criterios WCAG 1.4.1 Uso del color, 2.4.7 Foco visible y 4.1.2 Nombre, función y valor).

### 14.1 Tabla de hallazgos de accesibilidad documentados

| ID | Técnica aplicada | Criterio WCAG 2.2 | Pantalla / Elemento | Hallazgo detectado | Sev. |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **A1** | Contraste de color y elementos no textuales | **1.4.11** Contraste no textual (Nivel AA) | **P04** — Botón *Extender 30 min* | El contenedor de *Extender 30 min* utiliza un borde gris muy claro (`#E5E7EB`) sobre fondo blanco (`#FFFFFF`), logrando un contraste aproximado de **1,3:1** (inferior al mínimo de 3:1). Para personas con baja visión no se distingue como un botón interactivo junto a *Liberar sala*. | 3 |
| **A2** | Contraste de color y uso del color | **1.4.1** Uso del color · **1.4.3** Contraste mínimo (Nivel AA) | **P04** — Enlaces *Reportar un problema* y *Cancelar reserva* | Ambos enlaces dependen exclusivamente del color azul (`#1D4ED8`) sin subrayado ni ícono para diferenciarse de texto estático, y carecen de distinción semántica de riesgo en *Cancelar reserva*. | 2 |
| **A3** | Tamaño de objetivo táctil y espaciado | **2.5.8** Tamaño del objetivo (Nivel AA) | **P03** — Bloques horarios (`12:00`, `14:00`, `15:30`, `17:00`) y enlace `< Salas` | Los bloques horarios contiguos (`15:30` y `17:00`) carecen de separación visual entre sí, aumentando el riesgo de toque accidental en uso con una mano (RNF03). Asimismo, la zona activa de `< Salas` tiene altura inferior a 44 px. | 3 |
| **A4** | Recorrido de foco y lectores de pantalla | **4.1.2** Nombre, función y valor · **1.1.1** Contenido no textual | **P02 y P03** — Filtros superiores y recuadro de imagen | En P02 los filtros *Campus*, *Hoy* y *4 Personas* no exponen estado seleccionado/desplegable en su etiqueta accesible (`aria-expanded` / valor actual). En P03, el recuadro blanco vacío de fotografía no tiene texto alternativo ni se oculta como decorativo, generando una parada vacía en lectores de pantalla. | 2 |
| **A5** | Contraste de color | **1.4.3** Contraste mínimo (Nivel AA) | **P03** — Nota inferior *«confirma tu llegada dentro de 10 min o la sala se libera»* | El texto secundario en gris medio (`#6B7280`) en tamaño reducido (~11 px) bajo el botón principal bordea el umbral mínimo de 4,5:1 y dificulta su lectura rápida en exteriores o pantallas con brillo bajo. | 2 |

### 14.2 Aspectos de accesibilidad que cumplen correctamente

* **Codificación redundante de estados (WCAG 1.4.1):** En P02 y P03, los estados *Disponible* (verde + ícono de verificación), *Se libera pronto* (ámbar + reloj) y *Ocupada* (rojo + candado) combinan color, forma iconográfica y etiqueta textual, permitiendo su comprensión por personas con daltonismo.
* **Contraste en botones primarios y pase de acceso (WCAG 1.4.3):** El botón principal *Confirmar reserva* (`#1D4ED8` con texto `#FFFFFF`, contraste > 8:1) y el encabezado del pase en P04 (`#1E3A8A` con texto blanco, contraste > 10:1) superan ampliamente el estándar AAA.
