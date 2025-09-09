# Autenticarse con credenciales
**Tipo:** No Funcional
**Descripcion:** Cualquier tipo de usuario sea "Coordinador general", "Coordinador" o "Docente", debe ser capaz de acceder al sistema haciendo uso de su correo electronico y su contraseña
**Criterios de aceptacion:**
- CA1: Puedo acceder a una interfaz exclusiva para el ingreso al sistema.
- CA2: Puedo ver un campo el cual me solicita mi correo electronico.
- CA3: El campo que solicita mi correo electronico tiene un ejemplo.
- CA4: Puedo ver un campo el cual me solicita mi contraseña.
- CA5: El campo que me solicita mi contraseña no muestra mi contraseña al momento de escribirla.
- CA6: El campo que me solicita mi contraseña me permite visualizarla.
- CA7: Puedo ver un boton el cual me permite enviar mis credenciales e ingresar al sistema si los credenciales son correctos.
- CA8: Si las credenciales son incorrectos el sistema debe mostrar un mensaje de error.
- CA9: Si las credenciales son correctas el sistema debe enviarme al inico del sistema.

# Crear una Facultad
**Tipo:** Funcional
**Descripcion:** Solo los usuarios de tipo "Coordinador" pueden acceder a esta funcionalidad, el cual permite registrar una facultad dados los siguientes parametros:
- Nombre de la facultdad (Cadena)
**Criterios de aceptacon:**
Estando registrado en la sistema como "Coordinador".
- CA1: Desde el Inicio del sistema puedo acceder al apartado de "Registrar Facultad".
En el Apartado de "Registrar Facultad".
- CA2: Se visualiza el titulo "Registrar Facultad".
- CA3: Se visualiza el campo "Nombre de la Facultad".
- CA4: El campo "Nombre de la Facultad" muestra un ejemplo.
- CA5: Se visualiza un boton para registrar la facultad.
- CA6: Se solicita la confirmacion del usuario para registrar la facultad.
- CA7: El sistema debe verificar que no exista otra facultad con el mismo nombre.
- CA8: En caso de que exista otra Facultad con el mimso nombre se dede proporcionar el error "Ya existe esta Facultad".
- CA9: En caso de registrar con existo la Facultad el sistema debe mostrar un mensaje de confirmacion por 3 segundos.