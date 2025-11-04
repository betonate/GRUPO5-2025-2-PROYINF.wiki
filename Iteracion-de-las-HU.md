## Resumen de las HU desarrolladas:

En issues se puede observar el progreso de las HU como tal, sin embargo, en esta seccion hay un resumen de aquello para tener esta información de forma más directa:

HU010:  “Como docente quiero ver estadísticas de los resultados por ensayo y pregunta para observar la tendencia y tomar decisiones generales a la hora de crear los ensayos”

Sub-tareas:

	-Diseñar tabla
	-Crear endpoint
	-Implementar vista de gráficos en frontend
	-Agregar filtros
HU011: “Como usuario de la plataforma quiero acceder a un foro para realizar, responder y discutir preguntas respecto a los ensayos.”

Sub-tareas:
-Análisis y diseño: Definir entidades, flujo de interacción y estructura JSON de los endpoints.

-Base de datos: Crear tablas en la base de datos.

-Backend / API: Implementar endpoints con validaciones y manejo de errores.

-Pruebas y verificación: Probar creación y respuesta de publicaciones, verificar estructura anidada y comportamiento ante errores.

-Documentación y entrega: Actualizar README, registrar tiempo en el issue/HU, subir código y agregar pruebas unitarias en carpeta.

## Evaluación:

En base a los resultados obtenidos de las pruebas que se pueden observar en el siguiente link: 

[GRUPO5-2025-2-PROYINF/proyecto-base-main/tests/resultados.txt at main · betonate/GRUPO5-2025-2-PROYINF](https://github.com/betonate/GRUPO5-2025-2-PROYINF/blob/main/proyecto-base-main/tests/resultados.txt)

Partiendo por el sistema de registro de usuarios observamos que la API y herramienta usada para aquello funciona correctamente, pues es capaz de crear los usuarios y almacenar su información de registro exitosamente en la base de datos, sin embargo el sistema en si no es capaz de distinguir cuando algunos parámetros (en este caso el email) no cumplen con los requisitos, creando un usuario incorrecto lo cual es un error del sistema, pues debería indicarle al usuario que dicho parámetro es incorrecto, esto último nos permite tener más precaución y ver cómo abordar el tema de la validación de los límites y condiciones de los parámetros de registro de usuario en algún futuro.

Ahora, por parte de la creación de preguntas observamos que la API destinada a ello en primera instancia permite crear las preguntas y alternativas sin ningún problema en particular, además de poder desplegar y mostrar tanto los ensayos como los resultados de los mismos sin ningún problema.

En general en las páginas de los ensayos (Tanto por parte del alumno y del profesor) la información se muestra de forma concisa y sencilla, y a la hora de crear los ensayos la API permite aplicar las herramientas de creación sin ningún particular, el problema (y tal como se observar en el link compartido) radica en que no detecta errores humanos a la hora de crear ensayos, pues observamos en las pruebas que el sistema no es capaz de poder detectar alternativas repetidas a la hora de crear las preguntas en los ensayos, haciendo que se puedan crear preguntas con alternativas repetidas, algo que en teoria no deberia pasar.

Por lo que podemos pensar que las API de ambos casos en genera no fueron pensadas con detección de errores humanos en mente, lo cual requeriría de la creación de un sistema o módulo dedicado a este tipo de casos para disminuir los posibles errores humanos para cumplir con el estándar de calidad exigido por el cliente y que las pruebas se acerquen a lo que el MINEDUC considere apropiado.

A modo de conclusión (por esta sección) con lo desarrollado en las HU de los hitos 2 y 3 podemos observar que el desarrollo ha sido consistente, rápido y conciso de realizar los cuales nos acercan a los objetivos principales del proyecto como la creación de ensayos, registro y administración fácil, y revisión de datos históricos para evaluar el desempeño y avance académico de los estudiantes en cara a la PAES

## Rationale:
HU11: “Como usuario de la plataforma quiero acceder a un foro para realizar, responder y discutir preguntas respecto a los ensayos.”
Se añadió que los docentes pueden ver el foro, responder las preguntas e incluso hacer preguntas.
Con esta mejora, los docentes ahora tienen acceso completo al foro de preguntas de los estudiantes, lo que permite una interacción más fluida y bidireccional. Ya no solo pueden supervisar las dudas que surgen, sino también participar activamente en las conversaciones, aportando retroalimentación, aclaraciones o recursos adicionales. Con lo que se cierra esta historia de usuario.

HU10: "Como docente quiero ver estadísticas de los resultados por ensayo y pregunta para observar la tendencia y tomar decisiones generales a la hora de crear los ensayos."
La incorporación de gráficos visuales, diseñados de manera amigable y sencilla, facilita la interpretación de los datos sin necesidad de conocimientos técnicos avanzados. Se pueden observar distribuciones de notas, porcentajes de aprobación, promedios generales y comparativas entre diferentes ensayos, lo que contribuye a una toma de decisiones más informada.