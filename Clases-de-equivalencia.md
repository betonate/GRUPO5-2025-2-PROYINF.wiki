# Clases de equivalencia para el registro de usuarios

## Valido

### Nombre: Sin caracteres especiales ni números. Ejemplo: Jorge, Resultado esperado: Aceptado

### Contraseña: Cumple con los requisitos. Ejemplo: lalita124&/X, Resultado esperado: Aceptado

### Correo: Ingresa un correo que contiene un “@” y un “.”, Ejemplo: [Jorge@gmail.com](mailto:Jorge@gmail.com) Resultado: Aceptado

### Institución: Ingresa un nombre de institución sin caracteres especiales (A excepción del “_” el cual sí está permitido. Ejemplo: Colegio Santo Tomás, Resultado esperado: Aceptado.

## Invalido bajo

### Nombre: Tiene números. Ejemplo: Jorge123. Resultado esperado: Rechazado

### Contraseña: La contraseña es corta o no contiene números. Ejemplo: aaaaaaaaaa, Resultado esperado: Rechazado

### Correo: Ingresa un correo que no contiene un “@” o un”.”, Ejemplo: [jorgegmail.com](http://jorgegmail.com/), Resultado esperado: Rechazado

### Institución: Ingresa un nombre de institución con caracteres especiales, Ejemplo: Colegio&santotomás, Resultado esperado: Rechazado.

## Invalida media:

### Nombre: Tiene caracteres especiales, Ejemplo: Jorge&/(=, Resultado esperado: Rechazado.

### Contraseña: La contraseña es corta y no contiene números, Ejemplo: aa, Resultado esperado: Rechazado.

### Correo: Ingresa un correo que no contiene ni un “@” ni “.”, Ejemplo: jorgegmailcom, Resultado esperado: Rechazado.

### Institución: Ingresa un nombre de institución con un nombre muy corto, Ejemplo: cols, Resultado esperado: Rechazado.

## Invalida alta: 

### Nombre: Tiene números y caracteres especiales o bien el campo está vacío, Ejemplo: Jorge12#$, Resultado esperado: Rechazado

### Contraseña: La contraseña está vacía o es muy larga, Ejemplo: jahkshdshdwiouqhdw1234455/&&//%&$%$##$#$%%$#$%””$##”4jidfijdfsijdfsjifeieiefwijeijow, Resultado esperado: Rechazado

### Correo: El campo está vacío o el correo es muy largo. Ejemplo: jorgedjksahskldhjsaiodhjskasjdijdwdjwi1234347893462923643789@gmailcom. Resultado: Rechazado

### Institucion: El campo se encuentra vacio o el nombre de la institucion es muy largo, Ejemplo: colegiosantomasndjsdhjksiaoijdioqwhjdw”#$#%$$#$%%$&#$jkdfiodsjdsisdjdwoij. Resultado esperado: Rechazado.

# Clases de equivalencia para las preguntas

## Valido

### Pregunta: La pregunta no poseé caracteres especiales no admitidas, no supera los 1000 caracteres ni está repetida, Ejemplo: ¿En que año Cristóbal colón llegó a américa?. Resultado esperado: Aceptado

### Alternativas: Las alternativas no superan los 1000 caracteres ni se repiten entre ellas. Ejemplo: A. 1982, B 1492, C 1886. Resultado esperado: Aceptado.

### Id_ materia: El id de la materia es válido, Ejemplo: 1, Resultado: Aceptado

## Invalida Baja:

### Pregunta: La pregunta poseé caracteres especiales no admitidos. Ejemplo: ¿Cuándo´´ se descubrió el cobre ?. Resultado esperado: Rechazado

### Alternativas: Las alternativas se repiten entre ellas. Ejemplo: A. 1988 B. 1988 C. 2001 D. 9000 A.C. Resultado esperado: Rechazado. 

### Id_ Materia: El id no es válido, Ejemplo: 999. Resultado esperado: Rechazado

## Invalida media:

### Pregunta: La pregunta está repetida. Ejemplo: ¿En qué año Cristóbal Colón llegó a América?. Resultado esperado: Rechazado (Pregunta repetida)

### Alternativas: Una de las alternativas superan los 1000 caracteres. Ejemplo: A. Con autos, B. Con motos C. ndsiudewgbdhewiuyodewhuydewikujyghlwebfcdghghsghghghghghghghoalqbcdefghijnorsuwxytsbcdefbcdefbcdefbcdefbcdefbcdefbscdefbscdefbscdefbscdefbscdefbscdefbscdefbscdefbscdefbscdefbscdefbscdefbscdefbscdefbscdefbcdefsbscdefbscdefbscdefbscdefbscdefbscdefbscdefbcdefsbscdefbscdefbscdefbscdefbscdefbscdefbscdefbcdefsbscdefbscdefbscdefbscdefbscdefbscdefbcdefsbscdefbscdefbscdefbscdefbscdefbscdefbcdefsbscdefbscdefbscdefbscdefbscdefbscdefbscdefbcdefsbscdefbscdefbscdefbscdefbscdefbscdefbcdefsbscdefbscdefbscdefbscdefbscdefbscdefbscdefbcdefspbcdefkbcdefbcdefbcdefbcdefbcdefbcdefbcdefbcdefbcdefbcdefbcdeftxbcdefbcdefbcdefxbcdefbcdefbcdefbcdefbcdefbcdefbcdefbcdefbcdefbcdefbcdefbcdefbcdefbcdefbcdefbcdefxbcdefxbcdefxbcdefxbxcdefbxcdefbxcdefbcdefxbcdefxbcdefxbxcdefbxcdefbxcdefbxcdefbcdefxbcdefxbcdefxbcdefxbxcdefbxcdefbxcdefbxcdefbxcdefbcdefxbcdefxbcdefxbcdefxbxcdefbxcdefbxcdefbxcdefbcdefxbcdefxbcdefxbcdefxbxcdefbxcdefbxcdefbxcdefbxcdefbcdefxbcdefxbcdefx……..

Resultado esperado: Rechazado

### Id_ Materia: El id no es válido, Ejemplo: 999. Resultado esperado: Rechazado

## Invalida alta: 

### Pregunta: El campo de la pregunta se encuentra vacío. Ejemplo:  Resultado esperado: Rechazado.

### Alternativas: Hay alternativas repetidas y que superan el límite de caracteres. Ejemplo: A. 2001 B. 2001 C. DSHIUDEGUEUWYLDEGHUWDEIUWDEHDEIUWYGHRghycdsisdflghfifolewgsiykluegwbfhiolregybudfhdfdfdfdfdfdhfdhfdhfdhfdfhdfhdhfdhfdhfdhfdhfohhhhhchhhhhhhlhhhhhhhhhhhhhhhjhkhhhhhhhhhhhhhhhhhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhkhhhhhhhhdhediwuhorfqohhhhhwwoeoooouooooooooooooooouououousuujuuuuuuuuuuuuuuuujujueiuwqfghiuyewbfhiuydwgfiyoeqwghfioyewhfiudowqhfeiepuqwhfioeqwhfiudsgbcuoyerwbggfvuyefirgfiuvyregwiofghdsiouyfgberwuyiibfgeuwygfvufgrbyywvcuwrecynufcguynrcufguecgfurigcfceughcfuyceccwcccccccccccccccwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcwcc……

Respuesta esperada: Rechazado.

### Id_ Materia: El idesta vacío, Ejemplo: . Resultado esperado: Rechazado

