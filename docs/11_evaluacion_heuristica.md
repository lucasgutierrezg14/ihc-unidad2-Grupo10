## 11. Evaluación heurística

Se aplicaron las 10 heurísticas de Nielsen (1994) sobre las pantallas P02, P03 y P04 del prototipo. Para cada hallazgo se usó la escala de severidad de Nielsen: **0** no es un problema · **1** cosmético · **2** menor · **3** mayor (prioridad alta) · **4** catastrófico.

**Evaluadores.** La evaluación fue realizada por una sola persona del equipo y no por un grupo de evaluadores independientes. Es una limitación: según Nielsen (1994), entre 3 y 5 evaluadores que trabajan por separado detectan hasta un 75 % de los problemas de una interfaz, por lo que esta lista no es exhaustiva y debería ampliarse con evaluadores adicionales en la siguiente iteración.

### 11.1 Tabla de hallazgos

| ID | Heurística (Nielsen) | Pantalla | Hallazgo | Sev. |
| :---: | :--- | :---: | :--- | :---: |
| **H1** | 1. Visibilidad del estado del sistema | P02 | El filtro **Campus** muestra solo la palabra «Campus»: no indica cuál está aplicado. Tampoco «Hoy» indica la fecha. El estudiante no puede confirmar de un vistazo qué lista está viendo. | 3 |
| **H2** | 1. Visibilidad del estado del sistema | P02 | La sala **B-206** dice «Se libera pronto» sin decir **cuándo**. No permite decidir si esperar o buscar otra. | 2 |
| **H3** | 5. Prevención de errores | P03 | La regla «confirma tu llegada dentro de 10 min o la sala se libera» aparece en texto pequeño, gris y bajo el botón. Es la regla con más consecuencias del sistema (perder la sala) y la que menos destaca. | 3 |
| **H4** | 2. Coincidencia entre el sistema y el mundo real · 4. Consistencia | P04 | *Liberar sala* y *Cancelar reserva* se parecen: ambas terminan la reserva. Antes de llegar el estudiante no sabe cuál usar. La diferencia (liberar = ya usada; cancelar = no la usará) no se explica. | 3 |
| **H5** | 5. Prevención de errores | P04 | *Cancelar reserva* y *Reportar un problema* tienen el mismo estilo de enlace y están una bajo la otra. Una acción destructiva no se distingue de una inocua. | 3 |
| **H6** | 3. Control y libertad del usuario | P03 | La pantalla muestra «Hoy» fijo y no permite cambiar la fecha ni seleccionar bloques consecutivos, aunque RF02 pide elegir fecha y el modelo conceptual admite varios bloques. | 3 |
| **H7** | 4. Consistencia y estándares | P04 | *Extender 30 min* tiene texto negro y *Liberar sala* texto azul, en botones del mismo tamaño y nivel. El título dice «Tu reserva» y la pestaña, «Mis reservas». Las etiquetas «sala» y «Horario» están en distinto formato. | 2 |
| **H8** | 8. Diseño estético y minimalista | P03 | Un recuadro blanco vacío (marcador de foto) ocupa cerca de un 20 % de la pantalla y empuja los bloques horarios hacia abajo. El apartado 7.5 ubica las fotos en el tercer nivel de la jerarquía. | 2 |
| **H9** | 1. Visibilidad del estado · 6. Reconocer antes que recordar | P03 | Los bloques no son regulares: 12:00 (ocupado), 14:00, 15:30 y 17:00. Entre 13:30 y 14:00 hay un hueco sin explicación, y los bloques 15:30 y 17:00 comparten un contenedor distinto al de los otros dos. | 2 |
| **H10** | 9. Ayudar a reconocer, diagnosticar y recuperarse de errores | P02-P04 | Los caminos de error (bloque tomado, sin salas, sin conexión) están definidos en 6.5.1 y 7.6, pero no tienen pantalla en el prototipo. No se puede comprobar que el mensaje se entienda. | 2 |
| **H11** | 7. Flexibilidad y eficiencia de uso | P02 | No hay forma rápida de ver «ahora» ni de guardar el campus habitual: cada visita exige reconfigurar los filtros, lo que choca con el objetivo de menos de 45 segundos. | 1 |
| **H12** | 4. Consistencia y estándares | P02-P03 | Pequeñas inconsistencias de texto: «4 Personas» (mayúscula) frente a «N personas» definido en 6.3; «Hoy-elige un bloque» sin espacio; «Edificio B - piso 2 hasta 6 personas» sin separador; «confirma» en minúscula inicial. | 1 |

**Heurísticas sin hallazgos relevantes:** *10. Ayuda y documentación* (la tarea es breve y no requiere manual).

### 11.2 Aspectos que funcionan bien

Estos puntos se conservan en la iteración: los estados se distinguen por color, ícono y texto (RNF02); el bloque ocupado va tachado con la palabra «Ocupado»; el botón principal de P03 es el elemento dominante; el pase de P04 tiene una jerarquía clara con sala y horario arriba; y el mensaje «Reserva confirmada» repite el verbo del botón y ofrece *Deshacer* (RNF04).

---