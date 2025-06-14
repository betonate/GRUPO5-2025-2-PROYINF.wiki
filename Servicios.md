# API Preguntas
Maneja todo lo relacionado con las preguntas de los ensayos. Esta API permite gestionar preguntas, crear ensayos y relacionar el contenido de manera estructurada.

## Deficion de endpoints

1. `GET /preguntas/:materia`

    -  **Objetivo:** Obtener las preguntas filtrado por materia.
    - **Flujo:** Recibe el nombre de la materia como parámetro en la URL, luego consulta la base de datos por el campo materia, por ultimo devuelve un array con todas las preguntas disponibles





