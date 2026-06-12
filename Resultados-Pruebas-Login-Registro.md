## 📊 REPORTES INDIVIDUALES DE EJECUCIÓN

---

### 🔑 COMPONENTE 1: LOGIN Y AUTENTICACIÓN

#### 📊 Detalle de Ejecución: Caso 1 (Visualizar Login)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-001** | Visualizar página de login sin autenticación | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se muestra la página con campos E-Mail, Password, enlace a registro y enlace a Forgotten Password. | El sistema renderizó la interfaz limpia con todos los campos y enlaces mapeados correctamente. |

**Evidencia de Pruebas:**
<img width="883" height="511" alt="Captura de pantalla 2026-06-11 201942" src="https://github.com/user-attachments/assets/a9af5b31-df32-4533-8033-323efebbbb59" />

---

#### 📊 Detalle de Ejecución: Caso 2 (Login con Sesión Activa)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-002** | Usuario ya autenticado intenta acceder al login | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| El sistema redirige al usuario a account/account sin mostrar el formulario. | Interceptor detectó sesión y `customer_token` activo, aplicando redirección inmediata. |

**Evidencia de Pruebas:**
<img width="403" height="689" alt="Captura de pantalla 2026-06-11 202900" src="https://github.com/user-attachments/assets/11c25e87-5cb9-468b-8dd9-727de51ef539" />

---

#### 📊 Detalle de Ejecución: Caso 3 (Credenciales Válidas)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-003** | Login exitoso con credenciales válidas | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Autenticación exitosa, sesión creada, redirige a account/account con customer_token. | Token de sesión generado e inicio de sesión completado satisfactoriamente. |

**Evidencia de Pruebas:**

<img width="441" height="342" alt="Captura de pantalla 2026-06-11 203234" src="https://github.com/user-attachments/assets/6b5c09a8-2d57-4fbc-8b7f-a84915adc076" />
<img width="266" height="552" alt="image" src="https://github.com/user-attachments/assets/72d9b8a9-341d-43fa-a917-f91e0d7e40e8" />

---

#### 📊 Detalle de Ejecución: Caso 4 (Contraseña Incorrecta)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-004** | Login con contraseña incorrecta | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se muestra mensaje error_login genérico sin especificar qué campo falló. | El sistema desplegó la alerta genérica de error protegiendo los datos del usuario. |

**Evidencia de Pruebas:**

<img width="429" height="337" alt="image" src="https://github.com/user-attachments/assets/fb73da9a-988a-4b1b-b83f-5b0d91e162f9" />
<img width="583" height="129" alt="image" src="https://github.com/user-attachments/assets/84459ecc-45fe-41a3-aa9e-363703941147" />

---

#### 📊 Detalle de Ejecución: Caso 5 (Email No Registrado)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-005** | Login con email no registrado | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se muestra mensaje error_login, se registra intento fallido. | El sistema arrojó la alerta esperada de forma correcta y guardó la traza en BD. |

**Evidencia de Pruebas:**

<img width="440" height="340" alt="image" src="https://github.com/user-attachments/assets/785e5f96-3e75-4cc0-a773-35d0658fb2b7" />
<img width="556" height="99" alt="image" src="https://github.com/user-attachments/assets/e54b580a-c88f-47d0-b4a1-0a51b05ebf72" />

---

#### 📊 Detalle de Ejecución: Caso 6 (Contraseña Vacía)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-006** | Login con contraseña vacía | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| El sistema rechaza el intento y muestra mensaje de error de campo requerido. | Intento denegado por validaciones del lado del servidor antes de procesar datos. |

**Evidencia de Pruebas:**

<img width="446" height="344" alt="image" src="https://github.com/user-attachments/assets/26d8b6b9-61df-4cc7-a7c8-0366de9eb3f2" />
<img width="559" height="70" alt="image" src="https://github.com/user-attachments/assets/d90b0971-45c9-4a38-8d57-ca6b5a474442" />

---

#### 📊 Detalle de Ejecución: Caso 7 (Email Vacío)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-007** | Login con email vacío | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| El sistema rechaza el intento y muestra mensaje de error de campo requerido. | El sistema gatilló la advertencia de requerimiento sobre el input de correo electrónico. |

**Evidencia de Pruebas:**

<img width="445" height="344" alt="image" src="https://github.com/user-attachments/assets/502700e2-f225-40ac-aec2-6ee20ae70790" />
<img width="567" height="79" alt="image" src="https://github.com/user-attachments/assets/8a3f532e-a0eb-4fdb-bd3d-369ea948c2ac" />

---

#### 📊 Detalle de Ejecución: Caso 8 (Ambos Campos Vacíos)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-008** | Login con ambos campos vacíos | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| El sistema rechaza el intento y muestra mensajes de error en ambos campos. | Ambos inputs dispararon simultáneamente sus respectivas advertencias de restricción. |

**Evidencia de Pruebas:**

<img width="432" height="336" alt="image" src="https://github.com/user-attachments/assets/cf095809-b2a9-4abc-b2c7-3b46a6f7b674" />
<img width="556" height="73" alt="image" src="https://github.com/user-attachments/assets/271e67fe-6e3f-47a8-a0fc-a8f1925afdb1" />

---

#### 📊 Detalle de Ejecución: Caso 9 (Generación de Token CSRF)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-009** | Verificar generación de login_token al cargar página | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se genera login_token de exactamente 26 caracteres en sesión. | Se inyectó con éxito una cadena alfanumérica única en el entorno de la sesión global. |

**Evidencia de Pruebas:**

<img width="441" height="33" alt="image" src="https://github.com/user-attachments/assets/9393ddcd-358b-4112-abf0-e46042490eba" />

---

#### 📊 Detalle de Ejecución: Caso 10 (Longitud Token CSRF)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-010** | Verificar longitud exacta del login_token | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| El token tiene exactamente 26 caracteres hexadecimales [0-9a-f]. | Validación algorítmica comprueba la longitud exacta y el set de caracteres hexadecimales. |

**Evidencia de Pruebas:**

<img width="182" height="18" alt="image" src="https://github.com/user-attachments/assets/a161be4e-6fb8-460b-a8ba-faf9f00931b2" />

---

#### 📊 Detalle de Ejecución: Caso 11 (Login sin Token CSRF)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-011** | Login sin login_token en la URL | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema rechaza el intento y redirige a account/login sin procesar credenciales. | Al enviar una petición POST omitiendo el parámetro obligatorio de control, el sistema abortó el proceso transaccional de autenticación de forma segura, respondiendo con un código HTTP 302 de redirección inmediata. |

**Evidencia de Pruebas:**

<img width="250" height="80" alt="image" src="https://github.com/user-attachments/assets/dea4b228-0c66-45c6-a96a-a0aff5da2e7a" /><img width="270" height="392" alt="image" src="https://github.com/user-attachments/assets/497f47d9-5b1d-498b-81bd-6c5c2fd8adce" />
<img width="318" height="399" alt="image" src="https://github.com/user-attachments/assets/7eaab7bf-f67b-4cdc-9e8a-3d5b53b8dda0" />

---

#### 📊 Detalle de Ejecución: Caso 12 (Token CSRF Incorrecto)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-012** | Login con login_token incorrecto | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema rechaza el intento y redirige a account/login. | El sistema detectó la anomalía/falsificación del token y rebotó la solicitud. |

**Evidencia de Pruebas:**

<img width="231" height="64" alt="image" src="https://github.com/user-attachments/assets/b9ba1216-9445-4f3f-a710-1a21fbacd82b" />
<img width="244" height="366" alt="image" src="https://github.com/user-attachments/assets/541b4a50-88cc-4a54-b666-0baabdcfd6b4" />
<img width="242" height="376" alt="image" src="https://github.com/user-attachments/assets/a1264d70-881d-458d-9229-f8afb1011ab6" />

---

#### 📊 Detalle de Ejecución: Caso 13 (Registro de Intento Fallido)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-013** | Registrar intento fallido con email+IP | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se inserta o actualiza registro en customer_login con email, IP y total incrementado. | Modificación exitosa en base de datos registrando las credenciales erróneas e IP de origen. |

**Evidencia de Pruebas:**

<img width="242" height="368" alt="image" src="https://github.com/user-attachments/assets/4ac95075-ec1c-40ed-9acf-833a18092dc1" />
<img width="387" height="96" alt="image" src="https://github.com/user-attachments/assets/6b97b3ee-d0f3-4239-aefc-540e2ead8c0f" />
<img width="561" height="48" alt="image" src="https://github.com/user-attachments/assets/64253a47-6ce2-4680-8ba1-2e8d8b47e028" />

---

#### 📊 Detalle de Ejecución: Caso 14 (Intentos desde Múltiples IP)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-014** | Intentos desde diferente IP se registran separados | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se crea registro separado en customer_login para la nueva IP. | La clave primaria compuesta (Email + IP) dividió adecuadamente las métricas de fallos. |

**Evidencia de Pruebas:**
<img width="604" height="89" alt="image" src="https://github.com/user-attachments/assets/b541cc41-34b7-4cb9-b4be-c1769e27a5ed" />

---

#### 📊 Detalle de Ejecución: Caso 15 (Bloqueo de Cuenta por Límite)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-015** | Bloqueo al alcanzar el límite de intentos | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se muestra mensaje error_attempts, el login es bloqueado. | Al 5to intento fallido consecutivo, el sistema cerró el acceso mostrando la alerta de bloqueo. |

**Evidencia de Pruebas:**

<img width="370" height="240" alt="image" src="https://github.com/user-attachments/assets/89d66e46-b2e6-4265-b8f3-a33830983a0d" />
<img width="274" height="25" alt="image" src="https://github.com/user-attachments/assets/48107b66-0559-4c65-997a-3352c2e3c946" />

---

#### 📊 Detalle de Ejecución: Caso 16 (Sin Bloqueo bajo el Límite)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-016** | Sin bloqueo con intentos por debajo del límite | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| El sistema no bloquea, permite intentar login. | Con 4 intentos fallidos el sistema se mantuvo abierto a recibir credenciales. |

**Evidencia de Pruebas:**

<img width="240" height="355" alt="image" src="https://github.com/user-attachments/assets/841bc249-a8c4-4764-93ab-e571354a05d3" />
<img width="375" height="93" alt="image" src="https://github.com/user-attachments/assets/b94fa48b-0965-4880-8f06-47dd64bfa44d" />
<img width="272" height="31" alt="image" src="https://github.com/user-attachments/assets/de8e0500-8750-4e1e-8a16-7f9f9edb8117" />

---

#### 📊 Detalle de Ejecución: Caso 17 (Ventana de Bloqueo Expirada)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-017** | Bloqueo no aplica si los intentos son de más de 1 hora | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| El sistema NO aplica bloqueo, strtotime('-1 hour') > strtotime(date_modified). | El cálculo de tiempo desestimó los fallos al datar de hace 61 minutos. |

**Evidencia de Pruebas:**

<img width="346" height="292" alt="image" src="https://github.com/user-attachments/assets/035b58e4-8c4f-493f-983a-b1c5826922b8" />
<img width="636" height="69" alt="image" src="https://github.com/user-attachments/assets/4ba77ffe-c5b9-4b50-b302-b69e0f06cb33" />


---

#### 📊 Detalle de Ejecución: Caso 18 (Ventana de Bloqueo Crítica)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-018** | Bloqueo aplica con intentos exactamente en el límite de 1 hora | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| El sistema aplica bloqueo, el intento está dentro de la ventana de 1 hora. | El sistema arrojó la alerta de restricción al evaluar que restaban segundos para el cumplimiento de la hora. |

**Evidencia de Pruebas:**

<img width="475" height="34" alt="image" src="https://github.com/user-attachments/assets/e2a843b4-be91-4e28-8bdb-08e77867304f" />
<img width="222" height="51" alt="image" src="https://github.com/user-attachments/assets/3678b932-9a80-48c2-817c-76e03ea51f20" />
<img width="621" height="95" alt="image" src="https://github.com/user-attachments/assets/7eb22313-37dc-44aa-a061-99c841875590" />

---

#### 📊 Detalle de Ejecución: Caso 19 (Cuenta No Aprobada)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-019** | Login rechazado por cuenta no aprobada | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se muestra mensaje error_approved antes de verificar la contraseña. | La verificación del flag `status=false` abortó el login previo a validar strings de password. |

**Evidencia de Pruebas:**

<img width="1001" height="54" alt="image" src="https://github.com/user-attachments/assets/bf65e119-b858-4e52-a072-1965b03572a1" />
<img width="1051" height="57" alt="image" src="https://github.com/user-attachments/assets/4d39e03f-a2ab-4114-9ed3-1eb92581c77e" />
<img width="558" height="232" alt="image" src="https://github.com/user-attachments/assets/808279bb-e9c9-4ffb-b1a7-b1ec455d3642" />

---

#### 📊 Detalle de Ejecución: Caso 20 (Cuenta Activa)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-020** | Login exitoso con cuenta activa | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Login exitoso, sesión creada correctamente. | Con `status=true` y datos correctos el login completó su ciclo regular sin fricción. |

**Evidencia de Pruebas:**
<img width="930" height="60" alt="image" src="https://github.com/user-attachments/assets/07f8d626-a657-4c14-9ce7-10805f41358c" />
<img width="440" height="330" alt="image" src="https://github.com/user-attachments/assets/639f5231-2d5a-442d-8f2e-c3ec3e6d127c" />
<img width="257" height="504" alt="image" src="https://github.com/user-attachments/assets/117f310b-249d-441b-9c1f-6d6b9dc6f94f" />

---

#### 📊 Detalle de Ejecución: Caso 21 (Incremento de Contador)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-021** | Contraseña incorrecta incrementa contador | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| addLoginAttempt() es invocado, total en customer_login incrementa en 1. | El disparador interno en el controlador persistió el entero incremental en la BD. |

**Evidencia de Pruebas:**

<img width="441" height="342" alt="image" src="https://github.com/user-attachments/assets/dd9bd66e-783d-4a60-a137-a6a3d8c3692d" />
<img width="471" height="21" alt="image" src="https://github.com/user-attachments/assets/4ef8786b-7012-40d7-b853-51f88c4de136" />


---

#### 📊 Detalle de Ejecución: Caso 22 (Limpieza de Contador)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-022** | Login exitoso elimina intentos previos | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| deleteLoginAttempts() elimina todos los registros del email en customer_login. | La base de datos purgó por completo los registros históricos vinculados al correo tras el login exitoso. |

**Evidencia de Pruebas:**

<img width="532" height="26" alt="image" src="https://github.com/user-attachments/assets/af0ba6ad-98a8-47d9-b6fd-f4b4fc3dcf66" />
<img width="222" height="352" alt="image" src="https://github.com/user-attachments/assets/9991f857-a26e-493c-b321-5b6fb85d676c" />
<img width="831" height="142" alt="image" src="https://github.com/user-attachments/assets/83b9c4d3-8222-4056-810f-431e907309a2" />

---

#### 📊 Detalle de Ejecución: Caso 23 (Creación de Estructura de Sesión)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-023** | Creación de sesión tras login exitoso | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Session data contiene customer_id, customer_group_id, firstname, lastname, email, telephone, custom_field. | El array súper-global se estructuró con todos los parámetros informativos requeridos. |

**Evidencia de Pruebas:**

<img width="472" height="486" alt="image" src="https://github.com/user-attachments/assets/0d1bc8b3-8589-487d-a6dc-e00b8b278ddd" />

---

#### 📊 Detalle de Ejecución: Caso 24 (Integridad de Datos de Sesión)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-024** | Datos del cliente guardados en sesión | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Los datos del cliente en sesión coinciden exactamente con los datos de la BD. | La validación de igualdad determinó consistencia absoluta entre la memoria y persistencia. |

**Evidencia de Pruebas:**

<img width="1192" height="50" alt="image" src="https://github.com/user-attachments/assets/99c46761-2226-4f34-925d-556e01cf848e" />

---

#### 📊 Detalle de Ejecución: Caso 25 (Generación de customer_token)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-025** | Generación de customer_token tras login | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se genera customer_token de exactamente 26 caracteres en sesión. | Ficha única URL creada satisfactoriamente para la navegación segura del cliente. |

**Evidencia de Pruebas:**
<img width="1235" height="711" alt="image" src="https://github.com/user-attachments/assets/1ed21255-88f3-4868-8d98-7cb2d1e8106a" />


---

#### 📊 Detalle de Ejecución: Caso 26 (Longitud de customer_token)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-026** | Longitud exacta del customer_token | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| El token tiene exactamente 26 caracteres. | Evaluación con la función `strlen()` arrojó valor absoluto igual a 26 de forma regular. |

**Evidencia de Pruebas:**

<img width="318" height="52" alt="image" src="https://github.com/user-attachments/assets/2f372ee0-738f-420c-b4ec-2fa133ffe99f" />

---

#### 📊 Detalle de Ejecución: Caso 27 (Registro de IP de Sesión)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-027** | IP registrada tras login exitoso | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| addLogin() inserta registro en customer_ip con customer_id e IP correctos. | Registro inmediato guardado en el historial de ubicaciones IP de la cuenta. |

**Evidencia de Pruebas:**

<img width="724" height="608" alt="image" src="https://github.com/user-attachments/assets/a176bb55-52f1-4d81-b86b-619cf8978ed7" />

---


#### 📊 Detalle de Ejecución: Caso 28 (Fusión de Lista de Deseos)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-028** | Fusión de wishlist anónima al hacer login | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| addWishlist() migra product_id=5 a la cuenta y la wishlist de sesión queda vacía. | El ítem flotante en sesión se guardó permanentemente en la base de datos de la cuenta. |

**Evidencia de Pruebas:**

<img width="573" height="101" alt="image" src="https://github.com/user-attachments/assets/2430d4de-daf1-452d-90cd-fecc495c5630" />
<img width="918" height="249" alt="image" src="https://github.com/user-attachments/assets/08888281-8a95-4ad9-9587-53ac3ee8d3a9" />

---

#### 📊 Detalle de Ejecución: Caso 29 (Login sin Lista Anónima)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-029** | Login sin wishlist anónima no genera error | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| El login procede sin errores, sin intentar migrar productos inexistentes. | El módulo controló la ausencia de datos en el array evitando disparar excepciones en el log. |

**Evidencia de Pruebas:**

<img width="1000" height="413" alt="image" src="https://github.com/user-attachments/assets/43118953-4243-400f-b8d4-d70c84e3f118" />
<img width="300" height="38" alt="image" src="https://github.com/user-attachments/assets/d4e87b70-856f-4d8b-8fff-369d257463f7" />

---

#### 📊 Detalle de Ejecución: Caso 30 (Limpieza de Sesión Checkout)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-030** | Datos de checkout previos se eliminan al hacer login | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| order_id, shipping_method, payment_method y variantes eliminados de sesión. | Limpieza profunda de variables de compra previas ejecutada exitosamente por seguridad transaccional. |

**Evidencia de Pruebas:**
<img width="1193" height="791" alt="image" src="https://github.com/user-attachments/assets/921c5e53-7f36-4556-9a10-1124fbf64679" />
<img width="1285" height="878" alt="image" src="https://github.com/user-attachments/assets/7acc2939-fc34-41fc-ab3c-7396fa687b2d" />
<img width="1285" height="878" alt="image" src="https://github.com/user-attachments/assets/a0f6b69a-2b50-45c3-801b-53b4acd5d5d0" />
<img width="543" height="64" alt="image" src="https://github.com/user-attachments/assets/d92c1952-b84b-49c7-aefa-35a8441c4895" />
<img width="1211" height="493" alt="image" src="https://github.com/user-attachments/assets/137886a1-ddb6-4410-8a22-01b5d480efc9" />


---

#### 📊 Detalle de Ejecución: Caso 31 (Redirección Interna Válida)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-031** | Redirección a URL válida del sitio tras login | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema redirige a la URL + customer_token (str_starts_with verifica dominio). | El sistema validó el dominio seguro y transfirió al usuario al destino solicitado adjuntando la clave de seguridad. |

**Evidencia de Pruebas:**

<img width="1087" height="608" alt="image" src="https://github.com/user-attachments/assets/7099ca69-44eb-41a5-a875-14aeb6d5ac4a" />
<img width="425" height="331" alt="image" src="https://github.com/user-attachments/assets/7f5bf7af-5b01-4437-a6ce-ba8e3b605c65" />
<img width="1110" height="495" alt="image" src="https://github.com/user-attachments/assets/ff14e431-815b-44e6-aff9-f7b6295a3549" />
---

#### 📊 Detalle de Ejecución: Caso 32 (Bloqueo de Open Redirect)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-032** | URL de retorno de dominio externo es ignorada | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema ignora el redirect externo y redirige a account/account. | El sistema arrojó la alerta esperada de forma correcta anulando la inyección maliciosa externa. |

**Evidencia de Pruebas:**

<img width="630" height="37" alt="image" src="https://github.com/user-attachments/assets/1deec87c-1697-40e3-a8ae-4c4df87be8bb" />
<img width="1088" height="597" alt="image" src="https://github.com/user-attachments/assets/412406b7-359e-4be9-9364-df74e992a868" />
<img width="820" height="772" alt="image" src="https://github.com/user-attachments/assets/f4ee9fe4-4516-4ab8-962e-0dcaf061f744" />


---

#### 📊 Detalle de Ejecución: Caso 33 (Redirección por Defecto)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-033** | Redirección por defecto a account/account | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema redirige a account/account con language y customer_token en la URL. | Al no existir variables de destino intermedias se enrutó a la raíz del panel base. |

**Evidencia de Pruebas:**

<img width="857" height="741" alt="image" src="https://github.com/user-attachments/assets/a6664dc5-84f6-4829-bada-b24fb26804dc" />


---

#### 📊 Detalle de Ejecución: Caso 34 (Auditoría Activa)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-034** | Actividad de login registrada con auditoría activa | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se registra actividad de login en el sistema de auditoría. | El disparador del observer `event/activity` persistió el inicio de sesión en las tablas globales. |

**Evidencia de Pruebas:**
<img width="885" height="65" alt="image" src="https://github.com/user-attachments/assets/411b2ec5-3857-44f3-a288-46d93e61d2cd" />



---

#### 📊 Detalle de Ejecución: Caso 35 (Cierre de Sesión Completo)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-035** | Logout destruye la sesión del cliente | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sesión destruida, customer_token invalidado, cliente redirigido. | Ejecución del ciclo de destrucción de cookies de sesión y borrado de tokens de navegación. |

**Evidencia de Pruebas:**
<img width="202" height="197" alt="image" src="https://github.com/user-attachments/assets/9e5b2576-1175-4049-9ab4-03d914c44c5b" />
<img width="898" height="257" alt="image" src="https://github.com/user-attachments/assets/382caa5f-ae1f-42c0-8b6b-468c73b7af12" />



---

#### 📊 Detalle de Ejecución: Caso 36 (Protección de Rutas tras Logout)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-L-036** | Acceso a rutas protegidas tras logout es denegado | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema redirige a account/login sin mostrar datos privados. | El sistema arrojó la alerta esperada de forma correcta bloqueando el acceso al historial por falta de privilegios activos. |

**Evidencia de Pruebas:**

<img width="1442" height="668" alt="image" src="https://github.com/user-attachments/assets/71200265-402a-40a5-a150-2adbcfa35008" />

