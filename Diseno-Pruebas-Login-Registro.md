# 🛠️ DISEÑO DE CASOS DE PRUEBA: LOGIN Y REGISTRO

Este documento detalla el análisis analítico y el diseño de pruebas unitarias para los componentes de autenticación, creación de cuentas y flujos complementarios de OpenCart, aplicando de forma estricta las técnicas de **Partición de Equivalencia (PE)** y **Análisis de Valores Límite (AVL)**.

---

## 📐 1. COMPONENTE: LOGIN Y AUTENTICACIÓN

### A) Partición de Equivalencia (PE) - Login

| Cod. Clase | Campo / Condición de Entrada | Clase Válida (Pistas de Éxito) | Clase No Válida (Pistas de Error / Bloqueo) |
| :--- | :--- | :--- | :--- |
| **RF-LR-001-PE01** | Estado de Sesión en UI | Usuario invitado (sin cookies). <br>*Esperado:* Muestra formulario. | Usuario ya autenticado (sesión activa). <br>*Esperado:* Redirige a `/account`. |
| **RF-LR-002-PE01** | Credenciales de Acceso | Email y Password correctos y existentes. <br>*Esperado:* Login exitoso. | Email no registrado OR Password incorrecto. <br>*Esperado:* Mensaje genérico de error. |
| **RF-LR-004-PE01** | Token de Seguridad CSRF | POST incluye `login_token` válido. <br>*Esperado:* Procesa credenciales. | POST sin token OR `login_token` erróneo. <br>*Esperado:* Rechaza y redirige a login. |
| **RF-LR-005-PE01** | Origen de Petición (IP) | Intentos fallidos desde la misma IP. <br>*Esperado:* Incrementa contador en registro único. | Intentos desde diferentes IPs. <br>*Esperado:* Genera registros separados en BD. |
| **RF-LR-007-PE01** | Estado de Aprobación | Cuenta de cliente aprobada (`status = true`). <br>*Esperado:* Permite el acceso. | Cuenta no aprobada (`status = false`). <br>*Esperado:* Muestra error de aprobación previa. |
| **RF-LR-016-PE01** | URL de Redirección | Redirección a dominio propio de la tienda. <br>*Esperado:* Redirige a la URL solicitada. | Redirección a dominio externo / malicioso. <br>*Esperado:* Ignora y redirige por defecto. |

### B) Análisis de Valores Límite (AVL) - Login

| Cod. Límite | Límite Evaluado | Caso Válido (Dentro de Rango) | Caso No Válido (Fuera de Rango) |
| :--- | :--- | :--- | :--- |
| **RF-LR-002-VL01** | Vaciedad de Campos Mandatorios | Ambos campos con caracteres. | Campo `email` vacío, `password` vacío o ambos vacíos (Excluidos por el sistema). |
| **RF-LR-003-VL01** | Longitud de `login_token` | Token con longitud exacta de 26 caracteres alfanuméricos. | Token con 25 o 27 caracteres (Estructura rota). |
| **RF-LR-006-VL01** | Ventana Temporal de Bloqueo | Intentos fallidos exactamente dentro de los 60 minutos (Límite máximo). | Intentos fallidos con 61 minutos de antigüedad (El bloqueo expira). |
| **RF-LR-006-VL02** | Umbral Máximo de Intentos | Contador de intentos fallidos en 5 (`attempts = 5`). <br>*Esperado:* Bloqueo de cuenta. | Contador de intentos en 4 (`attempts = 4`). <br>*Esperado:* Cuenta desbloqueada. |

---

## 📐 2. COMPONENTE: FORMULARIO DE REGISTRO DE CUENTA

### A) Partición de Equivalencia (PE) - Registro

| Cod. Clase | Campo / Condición de Entrada | Clase Válida (Pistas de Éxito) | Clase No Válida (Pistas de Error) |
| :--- | :--- | :--- | :--- |
| **RF-LR-026-PE01** | Formato de Correo Electrónico | Email estructurado correctamente (`a@b.co`, `test@test.com`). | Email sin `@`, sin dominio o vacío (`test.com`, `test@`). |
| **RF-LR-027-PE01** | Unicidad del Correo | Email no registrado previamente en la Base de Datos. | Email ya existente (Mismo correo o variaciones en mayúsculas). |
| **RF-LR-028-PE01** | Teléfono Opcional | Campo vacío cuando la tienda lo marca como NO requerido. | *N/A (Cualquier valor es aceptado).* |
| **RF-LR-033-PE01** | Complejidad de Contraseña | Clave cumple directivas configuradas (Mayúsculas, números, símbolos). | Clave carece de algún elemento obligatorio bajo reglas activas. |
| **RF-LR-037-PE01** | Políticas de Privacidad | Checkbox `agree = 1` (Aceptado). | Checkbox `agree = 0` (Desmarcado). <br>*Esperado:* Bloqueo de registro. |

### B) Análisis de Valores Límite (AVL) - Registro

| Cod. Límite | Límite Evaluado | Caso Válido (Límite Exacto) | Caso No Válido (Fuera de Rango) |
| :--- | :--- | :--- | :--- |
| **RF-LR-024-VL01** | Rango de Longitud: *First Name* | Exactamente 1 carácter (Mínimo)<br>Exactamente 32 caracteres (Máximo) | 0 caracteres (Vacío)<br>33 caracteres (Excedido por 1) |
| **RF-LR-025-VL01** | Rango de Longitud: *Last Name* | Exactamente 1 carácter (Mínimo)<br>Exactamente 32 caracteres (Máximo) | 0 caracteres (Vacío)<br>33 caracteres (Excedido por 1) |
| **RF-LR-028-VL01** | Rango de Longitud: *Telephone* | Exactamente 3 caracteres (Mínimo configurado) | 2 caracteres (Por debajo del mínimo) o campo vacío estando activo. |
| **RF-LR-032-VL01** | Rango de Longitud: *Password* | Longitud igual a `config_password_length`<br>Longitud máxima de 40 caracteres | Longitud menor al parámetro mínimo por 1 unidad o 41 caracteres. |

---

## 📐 3. COMPONENTE: RECUPERACIÓN Y RESTABLECIMIENTO (FORGOTTEN)

### A) Partición de Equivalencia (PE) - Recuperación

| Cod. Clase | Campo / Condición de Entrada | Clase Válida (Pistas de Éxito) | Clase No Válida (Pistas de Error) |
| :--- | :--- | :--- | :--- |
| **RF-LR-045-PE01** | Verificación de Destinatario | Correo ingresado existe en la base de datos de OpenCart. | Correo no registrado. <br>*Esperado:* No genera token ni envía correo. |
| **RF-LR-047-PE01** | Concurrencia de Tokens | Solicitar nueva recuperación. El sistema purga tokens anteriores. | *N/A (Control interno automatizado por la BD).* |
| **RF-LR-051-PE01** | Integridad del Token de Reset | Código enviado por la URL coincide exactamente con el de la BD. | Código modificado o inventado (`tokenfalso123`). |
| **RF-LR-053-PE01** | Seguridad en la Sesión | Petición POST de cambio de clave incluye el `reset_token` en sesión. | Intento de envío POST huérfano (sin token en sesión). |

### B) Análisis de Valores Límite (AVL) - Recuperación

| Cod. Límite | Límite Evaluado | Caso Válido (Dentro de Límite) | Caso No Válido (Fuera de Límite) |
| :--- | :--- | :--- | :--- |
| **RF-LR-047-VL01** | Longitud de Token de Recuperación | Cadena generada por `oc_token` de exactamente 26 caracteres. | Cadena truncada o alterada en longitud. |
| **RF-LR-060-VL01** | Caducidad Temporal del Token | Token con antigüedad de hasta 9 min y 59 segundos (< 10 min). | Token con antigüedad igual o mayor a 10 min y 1 segundo (Expirado). |

---

## 📐 4. COMPONENTE: ALERTAS Y NOTIFICACIONES DE SISTEMA (EMAIL)

### A) Partición de Equivalencia (PE) - Correos

| Cod. Clase | Campo / Condición de Entrada | Clase Válida (Pistas de Éxito) | Clase No Válida (Pistas de Error / Omisión) |
| :--- | :--- | :--- | :--- |
| **RF-LR-061-PE01** | Estado del Driver de Correo | Motor de correo (Mail/SMTP) configurado en la administración. | Motor deshabilitado. <br>*Esperado:* Flujo no se cae, omite el envío. |
| **RF-LR-063-PE01** | Tipo de Notificación por Grupo | Registro en grupo que requiere aprobación previa (`approval = true`). | Registro en grupo ordinario (`approval = false`). |
| **RF-LR-065-PE01** | Lista de Destinatarios Admin | Emails secundarios con sintaxis válida (`admin2@test.com`). | Correos de la lista con formato roto. <br>*Esperado:* Sistema los descarta e incluye los válidos. |

---
## 🗂️ CATÁLOGO COMPLETO DE PRUEBAS DE SOFTWARE

| ID | Requisito(s) | Componente | Escenario | Entrada | Técnica | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **CP-L-001** | RF-LR-001 | Pantalla de login | Visualizar página de login sin autenticación | Usuario no autenticado accede a account/login | PE | Se muestra la página con campos E-Mail, Password, enlace a registro y enlace a Forgotten Password. |
| **CP-L-002** | RF-LR-001 | Pantalla de login | Usuario ya autenticado intenta acceder al login | Usuario con sesión activa y customer_token válido accede a account/login | PE | El sistema redirige al usuario a account/account sin mostrar el formulario. |
| **CP-L-003** | RF-LR-002 | Autenticación | Login exitoso con credenciales válidas | email='cliente@test.com', password='Pass1234' | PE | Autenticación exitosa, sesión creada, redirige a account/account con customer_token. |
| **CP-L-004** | RF-LR-002 | Autenticación | Login con contraseña incorrecta | email='cliente@test.com', password='incorrecta' | PE | Se muestra mensaje error_login genérico sin especificar qué campo falló. |
| **CP-L-005** | RF-LR-002 | Autenticación | Login con email no registrado | email='noexiste@test.com', password='Pass1234' | PE | Se muestra mensaje error_login, se registra intento fallido. |
| **CP-L-006** | RF-LR-002 | Autenticación | Login con contraseña vacía | email='cliente@test.com', password='' | AVL | El sistema rechaza el intento y muestra mensaje de error de campo requerido. |
| **CP-L-007** | RF-LR-002 | Autenticación | Login con email vacío | email='', password='Pass1234' | AVL | El sistema rechaza el intento y muestra mensaje de error de campo requerido. |
| **CP-L-008** | RF-LR-002 | Autenticación | Login con ambos campos vacíos | email='', password='' | AVL | El sistema rechaza el intento y muestra mensajes de error en ambos campos. |
| **CP-L-009** | RF-LR-003 | Token CSRF | Verificar generación de login_token al cargar página | GET a account/login | PE | Se genera login_token de exactamente 26 caracteres en sesión. |
| **CP-L-010** | RF-LR-003 | Token CSRF | Verificar longitud exacta del login_token | Token generado por oc_token(26) | AVL | El token tiene exactamente 26 caracteres hexadecimales [0-9a-f]. |
| **CP-L-011** | RF-LR-004 | Token CSRF | Login sin login_token en la URL | POST a login sin parámetro login_token | PE | El sistema rechaza el intento y redirige a account/login sin procesar credenciales. |
| **CP-L-012** | RF-LR-004 | Token CSRF | Login con login_token incorrecto | POST con login_token='tokenfalso123' | PE | El sistema rechaza el intento y redirige a account/login. |
| **CP-L-013** | RF-LR-005 | Intentos fallidos | Registrar intento fallido con email+IP | email='test@test.com', password incorrecta, IP=192.168.1.1 | PE | Se inserta o actualiza registro en customer_login con email, IP y total incrementado. |
| **CP-L-014** | RF-LR-005 | Intentos fallidos | Intentos desde diferente IP se registran separados | Mismo email, IP=192.168.1.2 diferente | PE | Se crea registro separado en customer_login para la nueva IP. |
| **CP-L-015** | RF-LR-006 | Bloqueo de cuenta | Bloqueo al alcanzar el límite de intentos | config_login_attempts=5, total=5 intentos fallidos en la última hora | AVL | Se muestra mensaje error_attempts, el login es bloqueado. |
| **CP-L-016** | RF-LR-006 | Bloqueo de cuenta | Sin bloqueo con intentos por debajo del límite | total=4 intentos fallidos (límite-1) | AVL | El sistema no bloquea, permite intentar login. |
| **CP-L-017** | RF-LR-006 | Bloqueo de cuenta | Bloqueo no aplica si los intentos son de más de 1 hora | total=5 intentos, date_modified hace 61 minutos | AVL | El sistema NO aplica bloqueo, strtotime('-1 hour') > strtotime(date_modified). |
| **CP-L-018** | RF-LR-006 | Bloqueo de cuenta | Bloqueo aplica con intentos exactamente en el límite de 1 hora | total=5 intentos, date_modified hace exactamente 60 min | AVL | El sistema aplica bloqueo, el intento está dentro de la ventana de 1 hora. |
| **CP-L-019** | RF-LR-007 | Estado de cuenta | Login rechazado por cuenta no aprobada | Cliente con status=false intenta login con credenciales correctas | PE | Se muestra mensaje error_approved antes de verificar la contraseña. |
| **CP-L-020** | RF-LR-007 | Estado de cuenta | Login exitoso con cuenta activa | Cliente con status=true, credenciales correctas | PE | Login exitoso, sesión creada correctamente. |
| **CP-L-021** | RF-LR-008 | Credenciales incorrectas | Contraseña incorrecta incrementa contador | Email registrado, password='incorrecta' | PE | addLoginAttempt() es invocado, total en customer_login incrementa en 1. |
| **CP-L-022** | RF-LR-009 | Limpieza de intentos | Login exitoso elimina intentos previos | 3 intentos fallidos previos, luego login correcto | PE | deleteLoginAttempts() elimina todos los registros del email en customer_login. |
| **CP-L-023** | RF-LR-010 | Sesión | Creación de sesión tras login exitoso | Login con credenciales válidas | PE | Session data contiene customer_id, customer_group_id, firstname, lastname, email, telephone, custom_field. |
| **CP-L-024** | RF-LR-011 | Sesión | Datos del cliente guardados en sesión | Login exitoso | PE | Los datos del cliente en sesión coinciden exactamente con los datos de la BD. |
| **CP-L-025** | RF-LR-012 | customer_token | Generación de customer_token tras login | Login exitoso | PE | Se genera customer_token de exactamente 26 caracteres en sesión. |
| **CP-L-026** | RF-LR-012 | customer_token | Longitud exacta del customer_token | customer_token generado con oc_token(26) | AVL | El token tiene exactamente 26 caracteres. |
| **CP-L-027** | RF-LR-013 | Registro de IP | IP registrada tras login exitoso | Login exitoso desde IP=10.0.0.1 | PE | addLogin() inserta registro en customer_ip con customer_id e IP correctos. |
| **CP-L-028** | RF-LR-014 | Wishlist | Fusión de wishlist anónima al hacer login | Sesión con wishlist=[product_id=5], cliente autenticado | PE | addWishlist() migra product_id=5 a la cuenta y la wishlist de sesión queda vacía. |
| **CP-L-029** | RF-LR-014 | Wishlist | Login sin wishlist anónima no genera error | Sesión sin wishlist, cliente autenticado | PE | El login procede sin errores, sin intentar migrar productos inexistentes. |
| **CP-L-030** | RF-LR-015 | Limpieza checkout | Datos de checkout previos se eliminan al hacer login | Sesión con order_id=99, shipping_method='flat', payment_method='cod' | PE | order_id, shipping_method, payment_method y variantes eliminados de sesión. |
| **CP-L-031** | RF-LR-016 | Redirección | Redirección a URL válida del sitio tras login | redirect='http://mitienda.com/account/wishlist' | PE | Sistema redirige a la URL + customer_token (str_starts_with verifica dominio). |
| **CP-L-032** | RF-LR-016 | Redirección | URL de retorno de dominio externo es ignorada | redirect='http://sitiomalicioso.com' | PE | Sistema ignora el redirect externo y redirige a account/account. |
| **CP-L-033** | RF-LR-017 | Redirección | Redirección por defecto a account/account | Login exitoso sin parámetro redirect | PE | Sistema redirige a account/account con language y customer_token en la URL. |
| **CP-L-034** | RF-LR-018 | Auditoría | Actividad de login registrada con auditoría activa | Login exitoso, event/activity habilitado | PE | Se registra actividad de login en el sistema de auditoría. |
| **CP-L-035** | RF-LR-019 | Cierre de sesión | Logout destruye la sesión del cliente | Cliente autenticado ejecuta logout | PE | Sesión destruida, customer_token invalidado, cliente redirigido. |
| **CP-L-036** | RF-LR-019 | Cierre de sesión | Acceso a rutas protegidas tras logout es denegado | Cliente intenta acceder a account/account sin sesión | PE | Sistema redirige a account/login sin mostrar datos privados. |
| **CP-R-001** | RF-LR-020 | Formulario registro | Formulario visible para usuario no autenticado | Usuario sin sesión accede a account/register | PE | Se muestra el formulario con campos First Name, Last Name, E-Mail, Password, Newsletter y Privacy Policy. |
| **CP-R-002** | RF-LR-021 | Formulario registro | Cliente autenticado es redirigido desde registro | Cliente con sesión activa accede a account/register | PE | Sistema redirige a account/account sin mostrar el formulario. |
| **CP-R-003** | RF-LR-022 | Token CSRF | register_token generado al cargar formulario | GET a account/register | PE | Se genera register_token de exactamente 26 caracteres en sesión. |
| **CP-R-004** | RF-LR-022 | Token CSRF | Registro sin register_token es rechazado | POST al endpoint de registro sin register_token | PE | Sistema redirige a account/register sin procesar los datos. |
| **CP-R-005** | RF-LR-022 | Token CSRF | Registro con register_token incorrecto rechazado | POST con register_token='invalido' | PE | Sistema redirige a account/register sin crear la cuenta. |
| **CP-R-006** | RF-LR-024 | Validación First Name | Nombre de exactamente 1 carácter (límite mínimo) | firstname='A' | AVL | oc_validate_length() retorna true, campo válido. |
| **CP-R-007** | RF-LR-024 | Validación First Name | Nombre vacío (por debajo del mínimo) | firstname='' | AVL | Error en campo firstname, registro rechazado. |
| **CP-R-008** | RF-LR-024 | Validación First Name | Nombre de 32 caracteres (límite máximo) | firstname='A'*32 | AVL | oc_validate_length() retorna true, campo válido. |
| **CP-R-009** | RF-LR-024 | Validación First Name | Nombre de 33 caracteres (máximo+1) | firstname='A'*33 | AVL | Error en campo firstname, registro rechazado. |
| **CP-R-010** | RF-LR-024 | Validación First Name | Nombre dentro del rango válido | firstname='Juan' | PE | oc_validate_length() retorna true, campo válido. |
| **CP-R-011** | RF-LR-025 | Validación Last Name | Apellido vacío (por debajo del mínimo) | lastname='' | AVL | Error en campo lastname, registro rechazado. |
| **CP-R-012** | RF-LR-025 | Validación Last Name | Apellido de 1 carácter (límite mínimo) | lastname='P' | AVL | oc_validate_length() retorna true, campo válido. |
| **CP-R-013** | RF-LR-025 | Validación Last Name | Apellido de 32 caracteres (límite máximo) | lastname='B'*32 | AVL | oc_validate_length() retorna true, campo válido. |
| **CP-R-014** | RF-LR-025 | Validación Last Name | Apellido de 33 caracteres (máximo+1) | lastname='B'*33 | AVL | Error en campo lastname, registro rechazado. |
| **CP-R-015** | RF-LR-026 | Validación Email | Email con formato válido | email='usuario@dominio.com' | PE | oc_validate_email() retorna true, email aceptado. |
| **CP-R-016** | RF-LR-026 | Validación Email | Email sin arroba | email='usuariodominio.com' | PE | oc_validate_email() retorna false, error en campo email. |
| **CP-R-017** | RF-LR-026 | Validación Email | Email sin dominio | email='usuario@' | PE | oc_validate_email() retorna false, error en campo email. |
| **CP-R-018** | RF-LR-026 | Validación Email | Email vacío | email='' | AVL | oc_validate_email() retorna false, error en campo email. |
| **CP-R-019** | RF-LR-026 | Validación Email | Email mínimo válido | email='a@b.co' | AVL | oc_validate_email() retorna true, email aceptado. |
| **CP-R-020** | RF-LR-027 | Unicidad Email | Registro con email ya registrado | Email existente en BD | PE | getTotalCustomersByEmail() retorna >0, se muestra error_exists, no se crea cuenta. |
| **CP-R-021** | RF-LR-027 | Unicidad Email | Registro con email único | Email no existente en BD | PE | getTotalCustomersByEmail() retorna 0, registro procede. |
| **CP-R-022** | RF-LR-027 | Unicidad Email | Email duplicado en mayúsculas (case-insensitive) | email='CLIENTE@TEST.COM' con 'cliente@test.com' ya registrado | PE | LCASE() detecta el duplicado, muestra error_exists. |
| **CP-R-023** | RF-LR-028 | Teléfono | Teléfono vacío con campo obligatorio | telephone='', config_telephone_required=true | AVL | oc_validate_length(3,32) retorna false, error en campo telephone. |
| **CP-R-024** | RF-LR-028 | Teléfono | Teléfono de 2 caracteres (mínimo-1) | telephone='12', config_telephone_required=true | AVL | oc_validate_length(3,32) retorna false, error en campo telephone. |
| **CP-R-025** | RF-LR-028 | Teléfono | Teléfono de 3 caracteres (mínimo exacto) | telephone='123', config_telephone_required=true | AVL | oc_validate_length(3,32) retorna true, campo válido. |
| **CP-R-026** | RF-LR-028 | Teléfono | Teléfono vacío con campo opcional | telephone='', config_telephone_required=false | PE | No se genera error, registro puede continuar. |
| **CP-R-027** | RF-LR-032 | Contraseña longitud | Contraseña en el mínimo exacto | Password de longitud = config_password_length | AVL | oc_validate_length() retorna true, contraseña válida. |
| **CP-R-028** | RF-LR-032 | Contraseña longitud | Contraseña un carácter menos del mínimo | Password de longitud = config_password_length - 1 | AVL | oc_validate_length() retorna false, error en campo password. |
| **CP-R-029** | RF-LR-032 | Contraseña longitud | Contraseña de 40 caracteres (máximo exacto) | password='A'*40 | AVL | oc_validate_length() retorna true, contraseña válida. |
| **CP-R-030** | RF-LR-032 | Contraseña longitud | Contraseña de 41 caracteres (máximo+1) | password='A'*41 | AVL | oc_validate_length() retorna false, error en campo password. |
| **CP-R-031** | RF-LR-032 | Contraseña longitud | Contraseña vacía | password='' | AVL | oc_validate_length() retorna false, error en campo password. |
| **CP-R-032** | RF-LR-033 | Contraseña complejidad | Sin mayúscula con regla activa | password='minuscula1!', config_password_uppercase=true | PE | Error específico por falta de mayúscula. |
| **CP-R-033** | RF-LR-033 | Contraseña complejidad | Sin minúscula con regla activa | password='MAYUSCULA1!', config_password_lowercase=true | PE | Error específico por falta de minúscula. |
| **CP-R-034** | RF-LR-033 | Contraseña complejidad | Sin número con regla activa | password='SinNumero!', config_password_number=true | PE | Error específico por falta de número. |
| **CP-R-035** | RF-LR-033 | Contraseña complejidad | Sin símbolo con regla activa | password='SinSimbolo1', config_password_symbol=true | PE | Error específico por falta de símbolo. |
| **CP-R-036** | RF-LR-033 | Contraseña complejidad | Contraseña cumple todas las reglas activas | password='Pass1234!', todas las reglas activas | PE | Sin errores de complejidad, contraseña válida. |
| **CP-R-037** | RF-LR-037 | Privacy Policy | Registro sin aceptar Privacy Policy | agree=0, página de términos configurada | PE | Error con nombre del documento, registro blocked. |
| **CP-R-038** | RF-LR-037 | Privacy Policy | Registro aceptando Privacy Policy | agree=1 | PE | Sin error de términos, registro puede continuar. |
| **CP-R-039** | RF-LR-038 | Creación de cuenta | Registro exitoso con todos los datos válidos | Todos los campos válidos, agree=1, token válido | PE | Cliente creado en BD, email en minúsculas, redirige a account/success. |
| **CP-R-040** | RF-LR-039 | Hash contraseña | Contraseña almacenada como hash | Registro exitoso con password='MiPass123!' | PE | BD almacena hash bcrypt, no el texto plano. password_verify() retorna true con la original. |
| **CP-R-041** | RF-LR-039 | Hash contraseña | Hash es diferente al texto plano | password='MiPass123!' y su hash | AVL | hash !== 'MiPass123!', el hash es una cadena bcrypt diferente. |
| **CP-R-042** | RF-LR-040, RF-LR-041 | Aprobación grupo | Cuenta creada en estado pendiente con grupo que requiere aprobación | customer_group con approval=true | PE | status=0 en BD, se genera registro de aprobación con addApproval(). |
| **CP-R-043** | RF-LR-040 | Aprobación grupo | Cuenta creada activa con grupo sin aprobación | customer_group con approval=false | PE | status=1 en BD, cliente inicia sesión automáticamente. |
| **CP-RC-001** | RF-LR-043 | Pantalla recuperación | Acceso a pantalla de recuperación desde login | Clic en enlace 'Forgotten Password' | PE | Sistema muestra pantalla de recuperación en account/forgotten con campo email. |
| **CP-RC-002** | RF-LR-044 | Acceso recuperación | Cliente autenticado redirigido desde recuperación | Cliente con sesión activa accede a account/forgotten | PE | Sistema redirige a account/account sin mostrar el formulario. |
| **CP-RC-003** | RF-LR-045, RF-LR-046 | Solicitud recuperación | Solicitar recuperación con email registrado | email='cliente@test.com' registrado en BD | PE | Sistema inicia proceso, genera token y redirige al login. |
| **CP-RC-004** | RF-LR-046 | Validación email | Solicitar recuperación con email no registrado | email='noexiste@test.com' | PE | Sistema muestra mensaje de error, no genera token. |
| **CP-RC-005** | RF-LR-046 | Validación email | Solicitar recuperación con email vacío | email='' | AVL | Sistema rechaza con error de campo requerido. |
| **CP-RC-006** | RF-LR-047 | Token recuperación | Generación de token de recuperación único | Solicitud válida de recuperación | PE | addToken() genera token de tipo 'password', elimina token previo del mismo tipo. |
| **CP-RC-007** | RF-LR-047 | Token recuperación | Longitud exacta del token de recuperación | Token generado por oc_token(26) | AVL | El token tiene exactamente 26 caracteres. |
| **CP-RC-008** | RF-LR-047 | Token recuperación | Un solo token activo por cliente | Segunda solicitud de recuperación del mismo cliente | PE | addToken() elimina el token previo antes de insertar el nuevo, solo existe 1 token activo. |
| **CP-RC-009** | RF-LR-048 | Redirección | Redirección al login tras solicitud exitosa | Solicitud de recuperación válida completada | PE | Sistema redirige a account/login tras generar el token. |
| **CP-RC-010** | RF-LR-050 | Formulario reset | Abrir formulario reset con código válido | Email válido y código correcto en URL | PE | Sistema muestra formulario para ingresar nueva contraseña. |
| **CP-RC-011** | RF-LR-051, RF-LR-052 | Validación código | Código de reset inválido rechazado | código='codigoinvalido' en URL | PE | Sistema invalida el token, muestra error y redirige al login. |
| **CP-RC-012** | RF-LR-051, RF-LR-060 | Validación código | Código de reset vencido (más de 10 min) rechazado | Código generado hace 11 minutos | AVL | getTokenByCode() elimina el token expirado, sistema rechaza y redirige al login. |
| **CP-RC-013** | RF-LR-050, RF-LR-060 | Validación código | Código válido dentro de los 10 minutos | Código generado hace 9 minutos | AVL | getTokenByCode() retorna el token, sistema muestra formulario de reset. |
| **CP-RC-014** | RF-LR-060 | Expiración token | Token expira exactamente a los 10 minutos | Token con date_added = ahora - 10 minutos exactos | AVL | DATE_ADD(date_added, INTERVAL 10 MINUTE) = NOW(), token eliminado como expirado. |
| **CP-RC-015** | RF-LR-060 | Expiración token | Token válido a los 9 minutos | Token con date_added = ahora - 9 minutos | AVL | Token no expirado, getTokenByCode() lo retorna correctamente. |
| **CP-RC-016** | RF-LR-053 | Token reset sesión | Cambio de contraseña protegido con reset_token de sesión | POST de nueva contraseña sin reset_token en sesión | PE | Sistema rechaza el cambio de contraseña. |
| **CP-RC-017** | RF-LR-054 | Nueva contraseña longitud | Nueva contraseña con longitud mínima exacta | Nueva password de longitud = config_password_length | AVL | oc_validate_length() retorna true, longitud válida. |
| **CP-RC-018** | RF-LR-054 | Nueva contraseña longitud | Nueva contraseña por debajo del mínimo | Nueva password de longitud = config_password_length - 1 | AVL | oc_validate_length() retorna false, error de longitud. |
| **CP-RC-019** | RF-LR-055 | Nueva contraseña complejidad | Nueva contraseña cumple todas las reglas activas | password='NuevaPass1!', todas las reglas activas | PE | Sin errores de complejidad, contraseña válida para el reset. |
| **CP-RC-020** | RF-LR-055 | Nueva contraseña complejidad | Nueva contraseña sin símbolo con regla activa | password='SinSimbolo1', config_password_symbol=true | PE | Error específico por falta de símbolo. |
| **CP-RC-021** | RF-LR-056 | Confirmación contraseña | Confirmación coincide con nueva contraseña | password='NuevaPass1!', confirm='NuevaPass1!' | PE | Sin error de confirmación, proceso puede continuar. |
| **CP-RC-022** | RF-LR-056 | Confirmación contraseña | Confirmación no coincide con nueva contraseña | password='NuevaPass1!', confirm='OtraPass2!' | PE | Error: la confirmación no coincide con la nueva contraseña. |
| **CP-RC-023** | RF-LR-056 | Confirmación contraseña | Confirmación vacía | password='NuevaPass1!', confirm='' | AVL | Error: campo de confirmación requerido. |
| **CP-RC-024** | RF-LR-057 | Actualización contraseña | Contraseña actualizada correctamente tras reset válido | Reset válido con nueva contraseña que cumple reglas | PE | editPassword() actualiza el hash en BD, login con nueva contraseña es exitoso. |
| **CP-RC-025** | RF-LR-058 | Limpieza token reset | Token de reset eliminado tras uso exitoso | Reset completado exitosamente | PE | deleteTokenByCode() elimina el token, no puede usarse nuevamente. |
| **CP-RC-026** | RF-LR-058 | Limpieza token reset | Token ya usado no puede reutilizarse | Intento de usar el mismo código de reset por segunda vez | PE | getTokenByCode() no retorna el token (ya fue eliminado), sistema rechaza. |
| **CP-E-001** | RF-LR-061 | Correo bienvenida | Envío de correo de bienvenida tras registro exitoso | Registro exitoso con motor de correo configurado | PE | Se envía correo al email del cliente registrado. |
| **CP-E-002** | RF-LR-061 | Correo bienvenida | Sin correo si motor no está configurado | Registro exitoso sin motor de correo configurado | PE | No se genera error, el registro procede sin enviar correo. |
| **CP-E-003** | RF-LR-062 | Correo bienvenida | Correo incluye enlace de login | Correo de bienvenida enviado | PE | El cuerpo del correo contiene un enlace funcional a la página de login. |
| **CP-E-004** | RF-LR-063 | Correo bienvenida | Correo indica cuenta pendiente de aprobación | Registro en grupo con approval=true | PE | El correo indica explícitamente que la cuenta requiere aprobación del administrador. |
| **CP-E-005** | RF-LR-063 | Correo bienvenida | Correo no indica aprobación para cuentas activas | Registro en grupo con approval=false | PE | El correo no menciona aprobación pendiente, indica acceso inmediato. |
| **CP-E-006** | RF-LR-064 | Alerta admin | Alerta enviada al admin con alerta habilitada | Registro exitoso, alerta de admin habilitada en config | PE | Se envía correo de alerta al correo principal del administrador. |
| **CP-E-007** | RF-LR-064 | Alerta admin | Sin alerta al admin cuando está deshabilitada | Registro exitoso, alerta de admin deshabilitada | PE | No se envía correo al administrador, sin errores. |
| **CP-E-008** | RF-LR-065 | Alerta admin adicional | Alerta enviada a correos administrativos adicionales válidos | Correos adicionales configurados: 'admin2@test.com, admin3@test.com' | PE | Se envía alerta a cada correo administrativo adicional válido. |
| **CP-E-009** | RF-LR-065 | Alerta admin adicional | Correos adicionales inválidos no generan error crítico | Correo adicional con formato inválido configurado | PE | Sistema ignora correos inválidos y envía a los válidos sin generar error crítico. |