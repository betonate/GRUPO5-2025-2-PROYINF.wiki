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

1. `POST /responder`

    -  **Objetivo:** Registrar un intento de ensayo de un estudiante, junto con sus respuestas..
    
    - **Datos requeridos:** {  
  "id_estudiante": "est_123",  
  "id_ensayo": 5,  
  "tiempo_resolucion": 120,  
  "respuestas": [  
    { "id_pregunta": 1, "respuesta_dada": "a" },  
    { "id_pregunta": 2, "respuesta_dada": "c" }  
  ]  
} 
- Respuestas:
   - Éxito (201): { "mensaje": "Respuestas guardadas", "id_resultado": 14 }
   - Error(400): Faltan campos
   - Error (500): Error interno al guardar el resultado o las respuestas



2. `GET /resultados/estudiante/:id_estudiante`

    -  **Objetivo:** Obtener todos los resultados que ha entregado un estudiante
    - **Parametros:** id_estudiante
    
   - **Ejemplo de respuesta:**  {  
    "id_resultado": 14,  
    "id_estudiante": "est_123",  
    "id_ensayo": 5,  
    "fecha": "2025-06-30",  
    "tiempo_resolucion": 120  
  },  
       

3. `GET /resultado/:id_resultado`
 
    - **Objetivo:** Obtener los datos de un resultado específico.
    
    - **Parametro:** id_resultado

   - **Ejemplo de Respuesta:** {  
  "id_resultado": 14,  
  "id_estudiante": "est_123",  
  "id_ensayo": 5,  
  "fecha": "2025-06-30",  
  "tiempo_resolucion": 120  
} 
          
       
4. `GET /respuestas/:id_resultado`
    
    - **Objetivo:** Obtener todas las respuestas entregadas en un resultado específico.  
    
    - **Parametro:**  id_resultado
         
    - **Ejemplo de respuesta:** [  
  { "id_pregunta": 1, "respuesta_dada": "a" },  
  { "id_pregunta": 2, "respuesta_dada": "c" }  
]  

# API Usuarios

Gestiona toda la información de los usuarios del sistema, incluyendo autenticación, instituciones, cursos y materias. También permite la asignación de materias y cursos a docentes y estudiantes.

---

## Conexión a la base de datos

- **Base de datos**: `BD09_USUARIOS`
- **Tablas principales**:
  - `Usuario`: información personal, rol, institución y contraseña hasheada.
  - `Curso`, `Materia`, `Institucion`: entidades auxiliares.
  - `Usuario_Curso`, `Docente_Materia`: relaciones entre usuarios y cursos/materias.

---

## Definición de endpoints

## Autenticación

`POST /login`

- **Objetivo**: Validar credenciales y entregar JWT.

- **Ejemplo Datos:**

```
{
  "id_usuario": "doc123",
  "contrasena": "secreta"
}
```

- **Respuesta Correcta:**

```
{
  "mensaje": "Login exitoso",
  "token": "..."
}

## Gestión de Usuarios

`GET /usuarios`

- Devuelve todos los usuarios básicos del sistema.

 `POST /usuarios`

- **Ejemplo Datos:**

```json
{
  "id_usuario": "est001",
  "nombre_completo": "Nombre Apellido",
  "contrasena": "1234",
  "rol": "estudiante",
  "id_institucion": "inst_001"
}

## Instituciones, Cursos y Materias

`GET /materias`, `GET /cursos`

- Devuelve todas las materias o cursos disponibles.

 `POST /instituciones`, `POST /materias`, `POST /cursos`

- Permite registrar nuevas entidades.

### Ejemplo crear curso:

```json
{
  "id_curso": "2A",
  "nombre_display": "Segundo A",
  "id_institucion": "inst_001"
}
```

---

## Relaciones Usuario-Curso/Materia

`POST /usuarios/cursos`

- Asignar un curso a un usuario.

`POST /usuarios/materias`

- Asignar una materia a un docente.

---

## Consultas avanzadas por usuario

`GET /docentes/:id_docente/materias`

- Devuelve las materias que enseña un docente.

`GET /docentes/:id_docente/cursos`

- Devuelve los cursos donde enseña el docente.

`GET /estudiantes/:id_estudiante/cursos`

- Devuelve cursos en los que está inscrito un estudiante.

`GET /admin/all-user-details`

- Devuelve todos los usuarios junto a:
  - Cursos asignados (como estudiante/docente)
  - Materias asignadas (si es docente)
  - Agrupado por usuario








