# API Preguntas
Maneja todo lo relacionado con las preguntas de los ensayos. Esta API permite gestionar preguntas, crear ensayos y relacionar el contenido de manera estructurada.

## Funciones llamadas por la API

 -  `login(correo, contraseña)`
  - Desde la API recibe el correo y la contraseña del usuario a iniciar sesión, luego hace una llamada hacia la base de datos y devuelve todo lo encontrado, si no encontró nada se devuelve 0