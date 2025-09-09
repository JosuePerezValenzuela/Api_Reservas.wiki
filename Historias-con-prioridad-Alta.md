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

# Registrar docente
**Tipo:** Funcional
**Descripcion:** Solo los usuarios de tipo "Coordinador" o "Coordinador facultativo" pueden acceder a esta funcionalidad, el cual me permite registrar a un coordinador docente dados los siguientes parametros:
- Numero de carnet de identidad (Numero de al menos 7 digitos)
- Nombre completo del coordinador (Cadena)
- Numero de celular (numero de 8 digitos)
- Contraseña (Cadena de al menos 6 caracteres)
- Facultad a la que pertenece (Controlado mediante una caja de seleccion)
**Criterios de aceptacion:**
Estando registrado en el sistema como coordinador
- CA1: Puedo acceder al apartado Registrar docente.
En el apartado "Registrar docente"
- CA2: Se visualiza el titulo "Registrar docente".
- CA3: Se visualiza el campo "Carnet de identidad".
- CA4: El sistema muestra un ejemplo en el campo "Carnet de identidad".
- CA5: El sistema valida que el dato ingresado en el campo "Carnet de identidad" sea un numero de al menos 7 digitos.
- CA6: Se visualiza el campo "Complemento".
- CA7: El sistema muestra un ejemplo en el campo "Complemento".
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
- CA22: Se visualiza el boton "Añadir Facultad".
- CA23: Se visualiza la tabla "Facultades a las que pertence el Docente".
- CA23: Al dar clic en el boton "Añadir Facultad", la facultad seleccionada se añade a la tabla "Facultades a las que pertenece el Docente".
- CA22: Se visualiza el boton "Registrar docente".
- CA23: El sistema valida que al dar clic en "Registrar docente", todos los campos esten llenos y se selecciono al menos una facultad.
- CA24: Si se da clic en el boton "Registrar docente" con todos los datos llenados y correctos se solicita la confirmaicon mediante un mensaje emergente.
- CA25: Si se registra un docente con exito se debe mostrar el mensaje "Se registro a <Nombre> exitosamente", mediante un mensaje emergente por 5 segundos.

Estando registrado en el sistema como coordinador facultativo
- CA26: Puedo acceder al apartado "Registrar docente".
En el apartado "Registrar docente".
- CA27: Se visualiza el titulo "Registrar docente".
- CA28: Se visualiza el campo "Buscar docente por CI".
- CA29: El sistema muestra un ejemplo en el campo "Buscar docente por CI".
- CA30: Se visualiza el boton "Buscar docente".
- CA31: El sistema valida que al dar clic en "Buscar docente", el campo "Buscar docente por CI" fue llenado.
- CA32: Si se da clic en "Buscar docente", llenando el campo "Buscar docente por CI" con un CI que no fue registrado, se debe mostra el error "No se encontro un docente registrado con el CI introducido".
- CA33: SI se da clic en "Buscar docente", llenando el campo "Buscar docente por CI" con un CI que si fue registrado, se debe llenar todos los campos con los datos del docente, dichos campos no pueden ser modificados.
- CA34: Se visualiza el campo "Carnet de identidad".
- CA35: El sistema muestra un ejemplo en el campo "Carnet de identidad".
- CA36: El sistema valida que el dato ingresado en el campo "Carnet de identidad" sea un numero de al menos 7 digitos.
- CA37: Se visualiza el campo "Complemento".
- CA38: El sistema muestra un ejemplo en el campo "Complemento".
- CA39: El sistema valida que el dato ingresado en el campo "Complemento" siga el formato (-1A, -1B).
- CA40: Se visualiza el campo "Nombre completo del coordinador".
- CA41: El sistema muestra un ejemplo en el campo "Nombre completo del coordinador".
- CA42: El sistema valida que el dato ingresado en el campo "Nombre completo del coordinador" no contenga numeros.
- CA43: Se visualiza el campo "Numero de celular".
- CA44: El sistema muestra un ejemplo en el campo "Numero de celular".
- CA45: El sistema valida que el dato ingresado en el campo "Numero de celular" sea un numero de de 8 digitos.
- CA46: Se visualiza el campo "Contraseña".
- CA47: El sistema muestra un ejemplo en el campo "Contraseña".
- CA48: El sistema valida que el dato ingresado en el campo "Contraseña" sea de al menos 6 caracteres.
- CA49: Se visualiza el campo "Facultad".
- CA50: El campo Facultad es estatico y muestra la facultad a la que pertenece este coordinador facultativo.
- CA51: Se visualiza el boton "Registrar docente".
- CA52: El sistema valida que al dar clic en "Registrar docente", todos los campos esten llenos y se selecciono al menos una facultad.
- CA53: Si se da clic en el boton "Registrar docente" con todos los datos llenados y correctos se solicita la confirmaicon mediante un mensaje emergente.
- CA54: Si se registra un docente con exito se debe mostrar el mensaje "Se registro a <Nombre> exitosamente", mediante un mensaje emergente por 5 segundos.

# Registrar gestion academica para su facultad
**Tipo:** Funcional
**Descripcion:** Solo los usuarios de "Coordinador facultativo" pueden acceder a esta funcionalidad, el cual me permite registrar una gestion academica docente dados los siguientes parametros:
- Temporada (Codigo usado en UMSS para identificarlos 1 = Primer semestre, 2 = Segundo semestre, etc).
- Año (Numero de 4 digitos).
- Fecha de inico.
- Fecha de finalizacion.
**Criterios de aceptacion:**
Estando registrado como "Coordinador facultativo"
- CA1: Puedo acceder al apartado "Registrar gestion academica".
En el apartado "Registrar gestion academica"
- CA2: Se visualiza el titulo "Registrar gestion academcia".
- CA3: Se visualiza el campo "Temporada".
- CA4: El sistema muestra un ejemplo para el campo "Temporada".
- CA5: El sistema valida que el dato proporcionado en el campo "Temporada" pertenezca a [1, 4].
- CA6: Se visualiza el campo "Año".
- CA7: El sistema muestra un ejemplo para el campo "Año".
- CA8: El sistema valida que el dato proporrcionado en el campo "Año" sea de 4 digitos.
- CA9: Se visualiza el campo "Fecha de inico".
- CA10: El sistema muestra un ejemplo para el campo "Fecha de inico".
- CA11: El sistema valida que el dato proporcionado en el campo "Fecha de inico" siga el formato de Boliva "DD/MM/AAAA".
- CA12: Se visualiza el campo "Fecha de finalizacion".
- CA13: El sistema muestra un ejemplo para el campo "Fecha de finalizacion".
- CA14: El sistema valida que el dato proporcionado en el campo "Fecha de finalizacion" siga el formato de Bolivia "DD/MM/AAAA".
- CA15: El sistema valida que el dato del campo "Fecha de finalizacion" no sea menor al de "Fecha de inicio".
- CA16: Se visualiza el boton "Registrar periodo academico".
- CA17: El sistema valida que al dar clic en "Registrar periodo academico" todos los datos fueron llenado correctamente.
- CA18: El sistema solicita la confirmacion del usuario mediante una ventana emergente.
- CA19: El sistema valida que no exista otro periodo academico con la misma temporada y año en esta facultad, en caso de existir debe lanzar el error "Ya existe una gestion academica con esta temporada y año en esta facultad.".
- CA20: El sistema muestra un mensaje de confirmacion de 3 segundos cuando la gestion academica se registra con exito.

# Registrar carrera para su facultad
**Tipo:** Funcional
**Descripcion:** Solo los usuarios de "Coordinador facultativo" pueden acceder a esta funcionalidad, el cual me permite registrar una carrera dados los siguientes parametros:
- Nombre (Cadena).
**Criterios de aceptacion:**
Estando registrado como "Coordinador facultativo".
- CA1: Puedo acceder al apartado "Registrar carrera".
En el apartado "Registrar carrera".
- CA2: Se visualiza el titulo "Registrar carrera".
- CA3: Se visualiza el campo "Nombre de la carrera".
- CA4: El sistema muestra un ejemplo en el campo "Nombre de la carrea".
- CA5: Se visualiza el boton "Registrar carrera".
- CA6: El sistema solicita la confirmacion mediante un mensaje emergente.
- CA7: El sistema valida que no exista otra carrera con le mismo nombre en la facultad a la que pertenece el coordinador.
- CA8: El sistema muestra un mensaje de confirmacion si la carrera fue registrada con exito por 5 segundos.

# Registrar materia para su facultad
**Tipo:** Funcional
**Descripcion:** Solo los usuarios de "Coordinador facultativo" pueden acceder a esta funcionalidad, el cual me permite registrar una materia dados los siguientes parametros:
- Codigo de la materia (Entero).
- Nombre de la materia (Cadena).
**Criterios de aceptacion:**
Estando registrado como "Coordinador facultativo".
- CA1: Puedo acceder al apartado "Registrar materia".
En el apartado "Registrar materia".
- CA2: Se visualiza el titulo "Registrar materia".
- CA3: Se visualiza el campo "Codigo de la materia".
- CA4: El sistema muestra un ejemplo para el campo "Codigo de la materia".
- CA5: El sistema valida que el campo "Codigo de la materia" solo acepte numeros.
- CA6: Se visualiza el campo "Nombre de la materia".
- CA7: El sistema muestra un ejemplo para el campo "Nombre de la materia".
- CA8: El sistema valida que el campo "Nombre de la materia" sea llenado.
- CA9: Se visualiza el boton "Registrar materia".
- CA10: El sistema valida que todos los campos sean llenados para dar clic en "Registrar materia".
- CA11: El sistema solicita la confirmacion de la creacion mediante un mensaje emergente.
- CA12: El sistema valida si el codigo de la materia aun no se encuentra registrado lo cual permite registrarlo exitosamente con un mensaje emergente de confirmacion por 5 segundos.
- CA13: Si el codigo de la materia ya existe, el sistema valida que ambos nombres sean iguales y muestra una ventana emergente el cual indique "Este codigo y materia existe en la(s) carrera(s) de Ingenieria de Sistemas, desea seguir con el registro dado que esta materia es compartida para estas carrearas?" y permita continuar con el registro o rechazarlo, confirmando el registro mediante una ventana emergente por 5 segundos.

