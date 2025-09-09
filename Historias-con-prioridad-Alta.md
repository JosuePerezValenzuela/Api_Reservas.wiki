# Autenticarse con credenciales
**Tipo:** No Funcional
**Descripcion:** Cualquier tipo de usuario sea "Coordinador general", "Coordinador" o "Docente", debe ser capaz de acceder al sistema haciendo uso de su correo electronico y su contraseña
**Criterios de aceptacion:**
- CA1: Puedo acceder a una interfaz exclusiva para el ingreso al sistema.
- CA2: Puedo ver un campo el cual me solicita mi correo electronico.
- CA3: El campo que solicita mi correo electronico tiene un ejemplo.
- CA4: El sistema valida que el correo electronico introducido siga el formato (......@dominio.com)
- CA5: Puedo ver un campo el cual me solicita mi contraseña.
- CA6: El campo que me solicita mi contraseña no muestra mi contraseña al momento de escribirla.
- CA7: El campo que me solicita mi contraseña me permite visualizarla.
- CA8: Puedo ver un boton el cual me permite enviar mis credenciales e ingresar al sistema si los credenciales son correctos.
- CA9: Si las credenciales son incorrectos el sistema debe mostrar un mensaje de error.
- CA10: Si las credenciales son correctas el sistema debe enviarme al inico del sistema.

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
- CA9: En caso de registrar con exito la Facultad el sistema debe mostrar un mensaje de confirmacion por 3 segundos.

# Registrar coordinador de una Facultad
**Tipo:** Funcional
**Descripcion:** Solo los usuarios de tipo "Coordinador" pueden acceder a esta funcionalidad, el cual me permite registrar a un coordinador facultativo dados los siguientes parametros:
- Numero de carnet de identidad (Numero de al menos 7 digitos)
- Nombre completo del coordinador (Cadena)
- Numero de celular (numero de 8 digitos)
- Contraseña (Cadena de al menos 6 caracteres)
- Facultad a la que pertenece (Controlado mediante una caja de seleccion)
**Criterios de aceptacion:**
Estando registrado en el sistema como coordinador
- CA1: Puedo acceder al apartado de "Registrar coordinador".
En el apartado "Registrar coordinador"
- CA2: Se visualiza el titulo "Registrar coordinador".
- CA3: Se visualiza el campo "Carnet de identidad".
- CA4: El sistema muestra un ejemplo en el campo "Carnet de identidad".
- CA5: El sistema valida que el dato ingresado en el campo "Carnet de identidad" sea un numero de al menos 7 digitos.
- CA6: Se visualiza el campo "Complemento".
- CA7: El sistema muestra un ejemplo den el campo "Complemento".
- CA8: El sistema valida que el dato ingresado en el campo "Complemento" siga el formato (-1A, -1B).
- CA9: Se visualiza el campo "Nombre completo del coordinador".
- CA10: El sistema muestra un ejemplo en el campo "Nombre completo del coordinador".
- CA11: El sistema valida que el dato ingresado en el campo "Nombre completo del coordinador" no contenga numeros.
- CA12: Se visualiza el campo "Numero de celular".
- CA13: El sistema muestra un ejemplo en el campo "Numero de celular".
- CA14: El sistema valida que el dato ingresado en el campo "Numero de celular" sea un numero de de 8 digitos.
- CA15: Se visualiza el campo "Contraseña".
- CA16: El sistema muestra un ejemplo en el campo "Contraseña".
- CA17: El sistema valida que el dato ingresado en el campo "Contraseña" sea de al menos 6 caracteres.
- CA18: Se visualiza el campo "Facultad".
- CA20: El campo "Facultad" es una caja de seleccion.
- CA21: El campo "Facultad" muestra todas las facultades que fueron registradas hasta el momento.
- CA22: Se visualiza el boton "Registrar coordinador".
- CA23: El sistema valida que al dar clic en "Registrar coordinador", todos los campos esten llenos y se selecciono una facultad.
- CA24: Si se da clic en el boton "Registrar coordinador" con todos los datos llenados y correctos se solicita la confirmaicon mediante un mensaje emergente.
- CA25: Si se registra un coordinador con exito se debe mostrar el mensaje "Se registro a <Nombre> exitosamente", mediante un mensaje emergente por 5 segundos.
