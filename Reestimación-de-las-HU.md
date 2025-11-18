| HU | Descripción resumida | Estimación Hito 2 | Nueva estimación | Justificación |
|----|----------------------|-------------------|-------------------|---------------|
| HU – Categorías de preguntas | Organizar preguntas por categorías y editar desde menú docente. | **5** | **3** | Fue menos compleja de lo esperado, la BD y los endpoints fueron simples y sin lógica avanzada. |
| HU – Detalles de ensayos en menú (materia/resultado) | Mostrar ensayos recientes con nombre y resultado. | **3** | **2** | CRUD de lectura con filtrado básico, implementación simple en frontend. |
| HU – Separar ensayos por dificultad | Clasificar ensayos en básico/intermedio/avanzado. | **5** | **5** | Requirió modificación de BD, endpoints y vista, manteniendo la complejidad original estimada. |
| HU – Estadísticas por ensayo y pregunta | Gráficos, distribuciones y promedio para cada ensayo. | **8** | **11** | La más compleja: cálculos, agregaciones, tablas nuevas, gráficos y múltiples integraciones. Superó ampliamente la estimación original. |
| HU – Foro de preguntas | Crear publicaciones, responder y manejar discusiones. | **5** | **5** | Implementación completa del flujo del foro, la estimación original fue precisa. |


####  HU con Story Points que disminuyeron
**[HU008: Ver más detalles del ensayo en la misma barra y menú](https://github.com/betonate/GRUPO5-2025-2-PROYINF/issues/2)** y **[HU007: Organización de preguntas de una prueba según temtica](https://github.com/betonate/GRUPO5-2025-2-PROYINF/issues/1)**  
Estas historias fueron sobreestimadas en el Hito 2.  
Tras su implementación real, se evidenció que:
- La lógica era más simple de lo esperado.
- Los endpoints requerían poca validación.
- El trabajo de frontend era mínimo.
Por lo tanto, su nueva estimación disminuye.

---

####  HU que mantuvieron su estimación
**[HU009: Ver los ensayos por dificultad](https://github.com/betonate/GRUPO5-2025-2-PROYINF/issues/3)** y **[HU011: Foro de preguntas](https://github.com/betonate/GRUPO5-2025-2-PROYINF/issues/5)**  
Ambas historias mantuvieron su complejidad inicial debido a que:
- Requirieron integración entre módulos.
- Se ajustaron correctamente a su definición original.
- El esfuerzo real coincidió con el esperado en el Hito 2.
Estas estimaciones fueron precisas.

---

####  HU que aumentó su estimación
**[HU010: Observar estadísticas de los resultados de los ensayos](https://github.com/betonate/GRUPO5-2025-2-PROYINF/issues/4)**  
Esta historia escaló de manera significativa en complejidad porque:
- Implicó el diseño de una tabla adicional en la base de datos.
- Requirió cálculos estadísticos (promedio, correctas/incorrectas).
- La integración con gráficos y filtros aumentó el tiempo de desarrollo.
- Requirió iteraciones adicionales por ser una funcionalidad crítica.
Debido al nivel de esfuerzo real, su estimación aumentó de 8 a 11 Story Points.

---
