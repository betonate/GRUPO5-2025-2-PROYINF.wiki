# API Preguntas
Maneja todo lo relacionado con las preguntas de los ensayos. Esta API permite gestionar preguntas, crear ensayos y relacionar el contenido de manera estructurada.

## Definición de endpoints

1. `GET /preguntas/:materia`

    -  **Objetivo:** Obtener las preguntas filtrado por materia.
    
    - **Flujo:** Recibe el nombre de la materia como parámetro en la URL, luego consulta la base de datos por el campo materia, por ultimo devuelve un array con todas las preguntas disponibles.

2. `POST /preguntas`

    -  **Objetivo:** Añadir nuevas preguntas al sistema.
    - **Datos requeridos:** {  
  "enunciado": "Texto de la pregunta",  
  "opcion_a": "Opción A",  
  "opcion_b": "Opción B",  
  "respuesta_correcta": "A",  
  "materia": "Matemáticas",  
  "dificultad":   
}
   - **Validaciones:**   
       - Campos obligatorios: enunciado, opcion_a, opcion_b,     respuesta_correcta, materia   
       
       - respuesta_correcta debe ser A-E   
          
       - dificultad entre 1-5   

   - **Respuestas:**
       - Éxito (201): `{ id_pregunta: }`  
       
       - Error (400): Si faltan campos o son inválidos

3. `POST /ensayos`
 
    - **Objetivo:** Crear un nuevo ensayo usando preguntas existentes.
    
    - **Datos requeridos:** {        
  "materia": "Historia",      
  "tiempo_minutos": 90,    
  "id_docente": "doc_456",    
  "preguntas": [1, 3, 5]  // IDs de preguntas    
}   

   - **Proceso interno:**
      - Verifica que todas las preguntas existan  
      - Crea el registro del ensayo  
      - Establece relaciones en la tabla `Ensayo_Pregunta` 
          
   - **Respuestas:**
       - Éxito (201): `{ id_ensayo: }`
       
       - Error (404): Si algún ID de pregunta no existe
       
4. `GET /ensayos/{id_docente}`
    
    - **Objetivo:** Obtener todos los ensayos creados por un docente.
    
    - **Características:**
         - Incluye las preguntas completas (no solo IDs) en la   respuesta
         - Ordenado por fecha de creación
         
    - **Ejemplo de respuesta:** [{  
  "id_ensayo": 789,  
  "materia": "Historia",  
  "preguntas": [  
    { "id": 1, "enunciado": "¿Quién descubrió América?", ... },  
    ...  
  ]  
}] 



# API Respuestas estudiantes
Gestiona el almacenamiento y recuperación de las respuestas que entregan los estudiantes al rendir un ensayo. Permite registrar el resultado general (tiempo, fecha) y también las respuestas individuales de cada estudiante.

## Conexión a la base de datos
Base de datos: BD09_RESPUESTASESTUDIANTES  
Tablas principales:   
Resultado: guarda cada intento del estudiante (ensayo, fecha, duración).    

Respuesta: guarda las respuestas individuales de ese intento.

## Definición de endpoints

1. `GET /preguntas/:materia`

    -  **Objetivo:** Obtener las preguntas filtrado por materia.
    
    - **Flujo:** Recibe el nombre de la materia como parámetro en la URL, luego consulta la base de datos por el campo materia, por ultimo devuelve un array con todas las preguntas disponibles.

2. `POST /preguntas`

    -  **Objetivo:** Añadir nuevas preguntas al sistema.
    - **Datos requeridos:** {  
  "enunciado": "Texto de la pregunta",  
  "opcion_a": "Opción A",  
  "opcion_b": "Opción B",  
  "respuesta_correcta": "A",  
  "materia": "Matemáticas",  
  "dificultad":   
}
   - **Validaciones:**   
       - Campos obligatorios: enunciado, opcion_a, opcion_b,     respuesta_correcta, materia   
       
       - respuesta_correcta debe ser A-E   
          
       - dificultad entre 1-5   

   - **Respuestas:**
       - Éxito (201): `{ id_pregunta: }`  
       
       - Error (400): Si faltan campos o son inválidos

3. `POST /ensayos`
 
    - **Objetivo:** Crear un nuevo ensayo usando preguntas existentes.
    
    - **Datos requeridos:** {        
  "materia": "Historia",      
  "tiempo_minutos": 90,    
  "id_docente": "doc_456",    
  "preguntas": [1, 3, 5]  // IDs de preguntas    
}   

   - **Proceso interno:**
      - Verifica que todas las preguntas existan  
      - Crea el registro del ensayo  
      - Establece relaciones en la tabla `Ensayo_Pregunta` 
          
   - **Respuestas:**
       - Éxito (201): `{ id_ensayo: }`
       
       - Error (404): Si algún ID de pregunta no existe
       
4. `GET /ensayos/{id_docente}`
    
    - **Objetivo:** Obtener todos los ensayos creados por un docente.
    
    - **Características:**
         - Incluye las preguntas completas (no solo IDs) en la   respuesta
         - Ordenado por fecha de creación
         
    - **Ejemplo de respuesta:** [{  
  "id_ensayo": 789,  
  "materia": "Historia",  
  "preguntas": [  
    { "id": 1, "enunciado": "¿Quién descubrió América?", ... },  
    ...  
  ]  
}]  



        




        




