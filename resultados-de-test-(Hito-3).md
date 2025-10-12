<pre><code>
python : .F.F
En línea: 1 Carácter: 1
+ python -m unittest discover tests > tests/resultados.txt 2>&1
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (.F.F:String) [], RemoteException
    + FullyQualifiedErrorId : NativeCommandError
 
======================================================================
FAIL: test_2_crear_usuario_email_invalido (test.TestUsuariosAPI.test_2_crear_usuario_email_invalido)
Prueba la creaci¾n de un usuario con un formato de correo electr¾nico incorrecto.
----------------------------------------------------------------------
Traceback (most recent call last):
  File "C:\Users\holis\Desktop\INGESOFT\ingSoftware-main\ingSoftware-main\proyecto-base-main\tests\test.py", line 56, in test_2_crear_usuario_email_invalido
    self.assertEqual(response.status_code, 400, f"Error: Se esperaba 400 (o un error) pero se obtuvo {response.status_code}. Respuesta: {response.text}")
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: 201 != 400 : Error: Se esperaba 400 (o un error) pero se obtuvo 201. Respuesta: {"mensaje":"Usuario creado","id":"jorge.invalido_1760221554mailcom"}

======================================================================
FAIL: test_2_crear_alternativa_repetida (test_preguntas_usuario.TestPreguntasAPI.test_2_crear_alternativa_repetida)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "C:\Users\holis\Desktop\INGESOFT\ingSoftware-main\ingSoftware-main\proyecto-base-main\tests\test_preguntas_usuario.py", line 51, in test_2_crear_alternativa_repetida
    self.assertEqual(response.status_code, 409, f"Error: Se esperaba 409 (Conflicto) pero se obtuvo {response.status_code}. Respuesta: {response.text}")
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: 201 != 409 : Error: Se esperaba 409 (Conflicto) pero se obtuvo 201. Respuesta: {"mensaje":"Pregunta creada con Úxito","id":29}

----------------------------------------------------------------------
Ran 4 tests in 0.239s

FAILED (failures=2)

Iniciando pruebas para el endpoint de Usuarios...
test_1_crear_usuario_exitoso: [PASS]
Finalizando pruebas para el endpoint de Usuarios.

Iniciando pruebas para el endpooint de Preguntas
test_1_crear_pregunta_exitosa: [PASS]
Finalizando pruebas para el endpoint de Preguntas.
</code></pre>