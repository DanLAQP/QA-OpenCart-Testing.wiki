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

