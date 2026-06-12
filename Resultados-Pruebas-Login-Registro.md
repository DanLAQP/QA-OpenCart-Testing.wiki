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


---

### 📝 COMPONENTE 2: FORMULARIO DE REGISTRO 

#### 📊 Detalle de Ejecución: Caso 37 (Visualizar Registro)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-001** | Formulario visible para usuario no autenticado | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se muestra el formulario con campos First Name, Last Name, E-Mail, Password, Newsletter y Privacy Policy. | El sistema renderizó la vista de registro limpia con la totalidad de inputs solicitados. |

**Evidencia de Pruebas:**

<img width="908" height="820" alt="image" src="https://github.com/user-attachments/assets/a1599ecd-f491-478f-8d91-4db9081f7c8c" />


---

#### 📊 Detalle de Ejecución: Caso 38 (Registro con Sesión Activa)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-002** | Cliente autenticado es redirigido desde registro | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema redirige a account/account sin mostrar el formulario. | Interceptor de rutas detectó sesión activa y aplicó re-enrutamiento al panel privado de manera inmediata. |

**Evidencia de Pruebas:**

<img width="1125" height="98" alt="image" src="https://github.com/user-attachments/assets/27180a6c-6dee-46d3-9ecc-22c3efde8482" />
<img width="297" height="702" alt="image" src="https://github.com/user-attachments/assets/129142f0-ef0e-42c5-8b1e-2db17afd7589" />


---

#### 📊 Detalle de Ejecución: Caso 39 (Token CSRF Registro)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-003** | register_token generado al cargar formulario | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se genera register_token de exactamente 26 caracteres en sesión. | Cadena única inyectada exitosamente en el contexto de carga del formulario de registro. |

**Evidencia de Pruebas:**
<img width="329" height="34" alt="image" src="https://github.com/user-attachments/assets/0bc719d8-160e-4131-9711-b61ebd3b5891" />



---

#### 📊 Detalle de Ejecución: Caso 40 (Registro sin Token)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-004** | Registro sin register_token es rechazado | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema redirige a account/register sin procesar los datos. | Envío crudo vía POST interceptado y descartado por fallas en la validación de seguridad contra CSRF. |

**Evidencia de Pruebas:**

<img width="264" height="85" alt="image" src="https://github.com/user-attachments/assets/631d9bd0-ae19-43e1-a854-1ad57fca31b6" />
<img width="545" height="655" alt="image" src="https://github.com/user-attachments/assets/de98318d-36eb-411b-854b-dc5a12540e2a" />
<img width="700" height="806" alt="image" src="https://github.com/user-attachments/assets/74b32f3a-bffe-41c9-8f43-d525a40a679a" />



---

#### 📊 Detalle de Ejecución: Caso 41 (Token Registro Incorrecto)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-005** | Registro con register_token incorrecto rechazado | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema redirige a account/register sin crear la cuenta. | El sistema arrojó la alerta esperada de forma correcta al validar que los valores diferían. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 42 (First Name: Mínimo Exacto)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-006** | Nombre de exactamente 1 carácter (límite mínimo) | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length() retorna true, campo válido. | Validación de longitud aceptó el ingreso minimalista por encajar en el límite inferior. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 43 (First Name: Vacío)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-007** | Nombre vacío (por debajo del mínimo) | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Error en campo firstname, registro rechazado. | El sistema arrojó la alerta esperada de forma correcta indicando longitud insuficiente. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 44 (First Name: Máximo Exacto)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-008** | Nombre de 32 caracteres (límite máximo) | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length() retorna true, campo válido. | Cadena larga al tope admisible fue procesada de manera correcta por los validadores del core. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 45 (First Name: Desborde Máximo)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-009** | Nombre de 33 caracteres (máximo+1) | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Error en campo firstname, registro rechazado. | El sistema contuvo el desborde en base de datos deteniendo el envío por exceder el límite establecido. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 46 (First Name: Flujo Estándar)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-010** | Nombre dentro del rango válido | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length() retorna true, campo válido. | Cadena convencional aceptada con normalidad y sin gatillar filtros reactivos. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 47 (Last Name: Vacío)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-011** | Apellido vacío (por debajo del mínimo) | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Error en campo lastname, registro rechazado. | El validador detectó el string vacío e interrumpió el envío transaccional. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 48 (Last Name: Mínimo Exacto)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-012** | Apellido de 1 carácter (límite mínimo) | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length() retorna true, campo válido. | Carácter aislado admitido y considerado un apellido válido según la lógica del core. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 49 (Last Name: Máximo Exacto)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-013** | Apellido de 32 caracteres (límite máximo) | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length() retorna true, campo válido. | Aceptación conforme de un string de exactamente 32 unidades en el apellido. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 50 (Last Name: Desborde Máximo)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-014** | Apellido de 33 caracteres (máximo+1) | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Error en campo lastname, registro rechazado. | El sistema detuvo la creación por desborde superior bloqueando la inserción insegura. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 51 (Email: Sintaxis Válida)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-015** | Email con formato válido | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_email() retorna true, email aceptado. | La expresión regular interna dio conformidad a la estructura del correo provisto. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 52 (Email: Omisión de Arroba)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-016** | Email sin arroba | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_email() retorna false, error en campo email. | El validador reconoció la anomalía estructural y bloqueó el envío de datos. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 53 (Email: Omisión de Dominio)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-017** | Email sin dominio | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_email() retorna false, error en campo email. | El sistema arrojó la alerta esperada de forma correcta al faltar los componentes posteriores al `@`. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 54 (Email: Entrada Vacía)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-018** | Email vacío | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_email() retorna false, error en campo email. | Solicitud cancelada inline debido a la ausencia total de datos en el campo. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 55 (Email: Estructura Mínima Válida)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-019** | Email mínimo válido | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_email() retorna true, email aceptado. | Correo sintéticamente corto pero correcto (`a@b.co`) procesado exitosamente por la Regex. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 56 (Email Duplicado)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-020** | Registro con email ya registrado | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| getTotalCustomersByEmail() retorna >0, se muestra error_exists, no se crea cuenta. | La base de datos impidió la duplicidad lanzando la excepción de correo ya en uso. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 57 (Email Único)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-021** | Registro con email único | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| getTotalCustomersByEmail() retorna 0, registro procede. | Confirmación de disponibilidad absoluta del identificador de correo en el sistema. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 58 (Email Duplicado Case-Insensitive)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-022** | Email duplicado en mayúsculas (case-insensitive) | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| LCASE() detecta el duplicado, muestra error_exists. | El formateo de cadenas a minúsculas en consultas de comprobación contuvo la duplicidad encubierta. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 59 (Teléfono Obligatorio Vacío)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-023** | Teléfono vacío con campo obligatorio | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length(3,32) retorna false, error en campo telephone. | Con la regla obligatoria activa, el sistema interceptó la omisión de datos. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 60 (Teléfono: Longitud Insuficiente)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-024** | Teléfono de 2 caracteres (mínimo-1) | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length(3,32) retorna false, error en campo telephone. | El sistema arrojó la alerta esperada de forma correcta al ingresar una cadena inferior a 3 dígitos. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 61 (Teléfono: Mínimo Exacto)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-025** | Teléfono de 3 caracteres (mínimo exacto) | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length(3,32) retorna true, campo válido. | Validación conforme al ingresar un número telefónico de exactamente 3 caracteres. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 62 (Teléfono Opcional Vacío)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-026** | Teléfono vacío con campo opcional | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| No se genera error, registro puede continuar. | Al estar deshabilitada la obligatoriedad, el proceso avanzó ignorando el campo en blanco. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 63 (Contraseña: Mínimo Exacto)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-027** | Contraseña en el mínimo exacto | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length() retorna true, contraseña válida. | Longitud de password aceptada al equiparar exactamente la variable `config_password_length`. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 64 (Contraseña: Tamaño Insuficiente)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-028** | Contraseña un carácter menos del mínimo | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length() retorna false, error en campo password. | Sistema bloqueó la operación indicando que la contraseña ingresada es demasiado corta. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 65 (Contraseña: Máximo Exacto)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-029** | Contraseña de 40 caracteres (máximo exacto) | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length() retorna true, contraseña válida. | Cadena extensa al tope del límite de almacenamiento procesada sin generar recortes. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 66 (Contraseña: Desborde Máximo)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-030** | Contraseña de 41 caracteres (máximo+1) | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length() retorna false, error en campo password. | Intercepción conforme de desborde mitigando problemas de truncamiento en columnas de BD. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 67 (Contraseña Vacía)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-031** | Contraseña vacía | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length() retorna false, error en campo password. | La omisión de datos en el campo de seguridad impidió el procesamiento del registro. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 68 (Complejidad: Falta Mayúscula)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-032** | Sin mayúscula con regla activa | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Error específico por falta de mayúscula. | El evaluador por expresiones regulares detuvo el alta por ausencia de caracteres capitales. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 69 (Complejidad: Falta Minúscula)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-033** | Sin minúscula con regla activa | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Error específico por falta de minúscula. | El sistema arrojó la alerta esperada de forma correcta al validar la composición de la clave. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 70 (Complejidad: Falta Número)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-034** | Sin número con regla activa | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Error específico por falta de número. | Entrada rechazada de forma segura por carecer de elementos numéricos integrados. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 71 (Complejidad: Falta Símbolo)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-035** | Sin símbolo con regla activa | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Error específico por falta de símbolo. | El validador contuvo la clave al no emparejar símbolos especiales o de puntuación. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 72 (Complejidad Complacida)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-036** | Contraseña cumple todas las reglas activas | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sin errores de complejidad, contraseña válida. | String evaluado como seguro y apto para ser procesado por los drivers de encriptación. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 73 (Omisión de Políticas de Privacidad)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-037** | Registro sin aceptar Privacy Policy | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Error con nombre del documento, registro bloqueado. | El sistema detuvo la creación de la cuenta debido a la falta de aceptación legal obligatoria. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 74 (Aceptación de Políticas Conforme)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-038** | Registro aceptando Privacy Policy | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sin error de términos, registro puede continuar. | Flujo de aprobación legal validado correctamente (`agree=1`), dando vía libre a la creación. |

**Evidencia de Pruebas:**

---

#### 📊 Detalle de Ejecución: Caso 75 (Creación Completa y Exitosa)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-039** | Registro exitoso con todos los datos válidos | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Cliente creado en BD, email en minúsculas, redirige a account/success. | Ciclo transaccional completado: fila insertada con éxito y redirección del usuario al panel de bienvenida. |

**Evidencia de Pruebas:**
> Redirección final y visualización de la pantalla de confirmación exitosa de cuenta.

---

#### 📊 Detalle de Ejecución: Caso 76 (Criptografía de Contraseña)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-040** | Contraseña almacenada como hash | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| BD almacena hash bcrypt, no el texto plano. password_verify() retorna true con la original. | Verificación de encriptación conforme; protección total del string plano en persistencia. |

**Evidencia de Pruebas:**
> Registro en BD mostrando la cadena encriptada de tipo `$2y$...` bajo el campo `password`.

---

#### 📊 Detalle de Ejecución: Caso 77 (Verificación de Diferencia de Hash)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-041** | Hash es diferente al texto plano | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| hash !== 'MiPass123!', el hash es una cadena bcrypt diferente. | Asertividad confirmada: la cadena guardada difiere por completo de la clave de origen digitada. |

**Evidencia de Pruebas:**
> Resultado de prueba unitaria verificando la nula coincidencia de texto plano en base de datos.

---

#### 📊 Detalle de Ejecución: Caso 78 (Flujo de Aprobación Pendiente)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-042** | Cuenta creada en estado pendiente con grupo que requiere aprobación | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| status=0 en BD, se genera registro de aprobación con addApproval(). | Bifurcación aplicada con éxito colocando al usuario en espera e insertando fila en cola de revisión. |

**Evidencia de Pruebas:**
> Inspección SQL mostrando registro del nuevo cliente en la tabla `customer_approval`.

---

#### 📊 Detalle de Ejecución: Caso 79 (Flujo de Aprobación Inmediata)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-R-043** | Cuenta creada activa con grupo sin aprobación | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| status=1 en BD, cliente inicia sesión automáticamente. | Alta directa sin pasos de moderación; sesión generada automáticamente tras confirmación. |

**Evidencia de Pruebas:**
> Registro con `status=1` en tabla `customer` y paso inmediato al panel del cliente.

---

### 🔄 COMPONENTE 3: RECUPERACIÓN Y RESTABLECIMIENTO (CP-RC-001 al CP-RC-026)

#### 📊 Detalle de Ejecución: Caso 80 (Pantalla Recuperación)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-001** | Acceso a pantalla de recuperación desde login | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema muestra pantalla de recuperación en account/forgotten con campo email. | El enlace redirigió al formulario de restablecimiento mostrando correctamente el input de correo. |

**Evidencia de Pruebas:**
> Interfaz visible de la sección "Forgotten Password" cargada de forma conforme.

---

#### 📊 Detalle de Ejecución: Caso 81 (Acceso Restringido Recuperación)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-002** | Cliente autenticado redirigido desde recuperación | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema redirige a account/account sin mostrar el formulario. | Interceptor protegió la ruta impidiendo el acceso a recuperación a cuentas ya logueadas. |

**Evidencia de Pruebas:**
> Redirección inmediata hacia el panel principal al intentar forzar el acceso a la ruta de recuperación.

---

#### 📊 Detalle de Ejecución: Caso 82 (Solicitud con Email Registrado)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-003** | Solicitar recuperación con email registrado | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema inicia proceso, genera token y redirige al login. | Proceso ejecutado con éxito: generación de clave temporal en BD y confirmación en pantalla. |

**Evidencia de Pruebas:**
> Mensaje de éxito informando que se ha enviado un enlace de confirmación al correo del usuario.

---

#### 📊 Detalle de Ejecución: Caso 83 (Solicitud con Email Inexistente)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-004** | Solicitar recuperación con email no registrado | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema muestra mensaje de error, no genera token. | Solicitud cancelada de forma segura al no encontrar registros coincidentes en la base de datos. |

**Evidencia de Pruebas:**
> Alerta en pantalla notificando que la dirección de correo no fue encontrada en los registros.

---

#### 📊 Detalle de Ejecución: Caso 84 (Solicitud con Email Vacío)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-005** | Solicitar recuperación con email vacío | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema rechaza con error de campo requerido. | El sistema arrojó la alerta esperada de forma correcta frenando el procesamiento de strings vacíos. |

**Evidencia de Pruebas:**
> Resaltado de validación obligatoria sobre el input de ingreso de correo electrónico.

---

#### 📊 Detalle de Ejecución: Caso 85 (Unicidad y Reemplazo de Token)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-006** | Generación de token de recuperación único | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| addToken() genera token de tipo 'password', elimina token previo del mismo tipo. | Purga transaccional exitosa; remoción de claves previas garantizando un solo token activo por cuenta. |

**Evidencia de Pruebas:**
> Consulta en BD demostrando la existencia de un único registro vigente tras múltiples solicitudes.

---

#### 📊 Detalle de Ejecución: Caso 86 (Longitud Token Recuperación)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-007** | Longitud exacta del token de recuperación | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| El token tiene exactamente 26 caracteres. | Conteo criptográfico arrojó coincidencia exacta con los 26 caracteres configurados en el core. |

**Evidencia de Pruebas:**
> Registro de traza de pruebas de software aprobando el tamaño de la cadena generada.

---

#### 📊 Detalle de Ejecución: Caso 87 (Concurrencia de Tokens)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-008** | Un solo token activo por cliente | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| addToken() elimina el token previo antes de insertar el nuevo, solo existe 1 token activo. | Control de concurrencia impidió la acumulación de múltiples llaves válidas para una misma cuenta. |

**Evidencia de Pruebas:**
> Sobreescritura exitosa de filas de autenticación temporal verificada por query SQL.

---

#### 📊 Detalle de Ejecución: Caso 88 (Redirección Post-Solicitud)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-009** | Redirección al login tras solicitud exitosa | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema redirige a account/login tras generar el token. | Flujo de enrutamiento limpio devolviendo al usuario al login tras el procesamiento del formulario. |

**Evidencia de Pruebas:**
> Redirección conforme y carga de la vista base de login con mensaje informativo.

---

#### 📊 Detalle de Ejecución: Caso 89 (Apertura de Formulario Reset)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-010** | Abrir formulario reset con código válido | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema muestra formulario para ingresar nueva contraseña. | Ficha URL decodificada correctamente, desbloqueando los inputs para la nueva contraseña. |

**Evidencia de Pruebas:**
> Pantalla de ingreso de nueva contraseña cargada de forma exitosa tras procesar un link válido.

---

#### 📊 Detalle de Ejecución: Caso 90 (Ficha Reset Inválida)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-011** | Código de reset inválido rechazado | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema invalida el token, muestra error y redirige al login. | Intento de uso de código falso bloqueado preventivamente; redirección inmediata aplicada. |

**Evidencia de Pruebas:**
> Rechazo del flujo al intentar inyectar la cadena `codigoinvalido` en los parámetros de la URL.

---

#### 📊 Detalle de Ejecución: Caso 91 (Ficha Reset Caducada)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-012** | Código de reset vencido (más de 10 min) rechazado | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| getTokenByCode() elimina el token expirado, sistema rechaza y redirige al login. | El control de tiempo identificó la inactividad de 11 minutos y purgó de forma segura el registro. |

**Evidencia de Pruebas:**
> Destrucción de la fila expirada en base de datos y redirección al área pública del sitio.

---

#### 📊 Detalle de Ejecución: Caso 92 (Ficha Reset en Ventana Útil)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-013** | Código válido dentro de los 10 minutos | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| getTokenByCode() retorna el token, sistema muestra formulario de reset. | Validación conforme al datar el token de hace 9 minutos, permitiendo el ingreso al cambio. |

**Evidencia de Pruebas:**
> Carga exitosa del formulario al encontrarse dentro del margen temporal permitido.

---

#### 📊 Detalle de Ejecución: Caso 93 (Expiración en Límite Exacto)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-014** | Token expira exactamente a los 10 minutos | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| DATE_ADD(date_added, INTERVAL 10 MINUTE) = NOW(), token eliminado como expirado. | El sistema arrojó la alerta esperada de forma correcta al cumplirse el minuto diez de forma exacta. |

**Evidencia de Pruebas:**
> Bloqueo del proceso por caducidad en el límite exacto del intervalo de tiempo configurado.

---

#### 📊 Detalle de Ejecución: Caso 94 (Vigencia en Límite Superior)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-015** | Token válido a los 9 minutos | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Token no expirado, getTokenByCode() lo retorna correctamente. | Evaluación matemática positiva confirmando la existencia de tiempo de gracia restante. |

**Evidencia de Pruebas:**
> Aprobación y retorno conforme del registro de autenticación por marcas de tiempo en BD.

---

#### 📊 Detalle de Ejecución: Caso 95 (Protección de Envío de Nueva Clave)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-016** | Cambio de contraseña protegido con reset_token de sesión | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| POST de nueva contraseña sin reset_token en sesión | Sistema interceptó y bloqueó el intento de guardado directo evadiendo el paso de validación. |

**Evidencia de Pruebas:**
> Intento de inyección remota bloqueado con código HTTP 403 / Redirección segura.

---

#### 📊 Detalle de Ejecución: Caso 96 (Nueva Clave: Mínimo Exacto)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-017** | Nueva contraseña con longitud mínima exacta | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length() retorna true, longitud válida. | El nuevo string cumplió con la medida base inferior permitida por la configuración del sistema. |

**Evidencia de Pruebas:**
> Formulario procesando la nueva contraseña de tamaño mínimo de forma correcta.

---

#### 📊 Detalle de Ejecución: Caso 97 (Nueva Clave: Tamaño Insuficiente)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-018** | Nueva contraseña por debajo del mínimo | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| oc_validate_length() retorna false, error de longitud. | El validador detuvo la actualización exigiendo una cadena de mayor extensión. |

**Evidencia de Pruebas:**
> Alerta inline notificando que la nueva clave no cumple con la extensión mínima obligatoria.

---

#### 📊 Detalle de Ejecución: Caso 98 (Nueva Clave: Complejidad Conforme)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-019** | Nueva contraseña cumple todas las reglas activas | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sin errores de complejidad, contraseña válida para el reset. | La clave provista sorteó con éxito la totalidad de validaciones estructurales requeridas. |

**Evidencia de Pruebas:**
> Aprobación del string robusto para iniciar el ciclo final de guardado y hash.

---

#### 📊 Detalle de Ejecución: Caso 99 (Nueva Clave: Falta Símbolo)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-020** | Nueva contraseña sin símbolo con regla activa | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Error específico por falta de símbolo. | Modificación cancelada debido a la ausencia de elementos especiales obligatorios. |

**Evidencia de Pruebas:**
> Mensaje indicando la obligatoriedad de añadir un carácter especial en el cambio de clave.

---

#### 📊 Detalle de Ejecución: Caso 100 (Confirmación Coincidente)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-021** | Confirmación coincide con nueva contraseña | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sin error de confirmation, proceso puede continuar. | Verificación de simetría exitosa entre ambos campos de entrada de contraseñas. |

**Evidencia de Pruebas:**
> Campos validados conforme habilitando el envío final del formulario de actualización.

---

#### 📊 Detalle de Ejecución: Caso 101 (Confirmación Asimétrica)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-022** | Confirmación no coincide con nueva contraseña | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Error: la confirmación no coincide con la nueva contraseña. | El sistema arrojó la alerta esperada de forma correcta al detectar discordancia en el string. |

**Evidencia de Pruebas:**
> Alerta inline indicando que las contraseñas ingresadas no coinciden entre sí.

---

#### 📊 Detalle de Ejecución: Caso 102 (Confirmación Vacía)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-023** | Confirmación vacía | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Error: campo de confirmación requerido. | La omisión del segundo campo bloqueó la actualización por reglas de seguridad de formulario. |

**Evidencia de Pruebas:**
> Input de confirmación destacado con alerta de campo obligatorio faltante.

---

#### 📊 Detalle de Ejecución: Caso 103 (Persistencia del Cambio)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-024** | Contraseña actualizada correctamente tras reset válido | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| editPassword() actualiza el hash en BD, login con nueva contraseña es exitoso. | Inyección y guardado exitoso del nuevo hash en la base de datos reemplazando el registro anterior. |

**Evidencia de Pruebas:**
> Inicio de sesión exitoso usando las nuevas credenciales modificadas tras el reset.

---

#### 📊 Detalle de Ejecución: Caso 104 (Destrucción de Ficha Usada)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-025** | Token de reset eliminado tras uso exitoso | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| deleteTokenByCode() elimina el token, no puede usarse nuevamente. | Destrucción inmediata del registro temporal en BD tras consolidarse la reestructuración. |

**Evidencia de Pruebas:**
> Ejecución de la función purga confirmada por la ausencia de filas en tablas relacionales.

---

#### 📊 Detalle de Ejecución: Caso 105 (Prevención de Replay Attack)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-RC-026** | Token ya usado no puede reutilizarse | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| getTokenByCode() no retorna el token (ya fue eliminado), sistema rechaza. | Bloqueo estricto ante intentos de reutilización del mismo link de recuperación. |

**Evidencia de Pruebas:**
> Intento de re-ingreso al enlace devolviendo un rebote directo hacia la página de login.

---

### ✉️ COMPONENTE 4: CORREOS Y ALERTAS (CP-E-001 al CP-E-009)

#### 📊 Detalle de Ejecución: Caso 106 (Envío de Correo de Bienvenida)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-E-001** | Envío de correo de bienvenida tras registro exitoso | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se envía correo al email del cliente registrado. | El motor de correo procesó y despachó la plantilla hacia la bandeja de entrada correspondiente. |

**Evidencia de Pruebas:**
> Log de transacciones SMTP confirmando salida de correo hacia la dirección del cliente.

---

#### 📊 Detalle de Ejecución: Caso 107 (Tolerancia a Driver de Correo Desactivado)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-E-002** | Sin correo si motor no está configurado | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| No se genera error, el registro procede sin enviar correo. | Excepción controlada en el bloque catch; la cuenta se creó ignorando el envío fallido. |

**Evidencia de Pruebas:**
> Registro de usuario completado de forma limpia a pesar de contar con el driver SMTP deshabilitado.

---

#### 📊 Detalle de Ejecución: Caso 108 (Hipervínculos en Correos)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-E-003** | Correo incluye enlace de login | Manual | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| El cuerpo del correo contiene un enlace funcional a la página de login. | Renderización limpia de la plantilla HTML portando la URL absoluta de redirección al sitio. |

**Evidencia de Pruebas:**
> Captura del correo electrónico recibido portando el link funcional hacia `account/login`.

---

#### 📊 Detalle de Ejecución: Caso 109 (Notificación de Cuenta Pendiente)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-E-004** | Correo indica cuenta pendiente de aprobación | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| El correo indica explícitamente que la cuenta requiere aprobación del administrador. | El sistema inyectó dinámicamente la cláusula de restricción por la naturaleza del grupo. |

**Evidencia de Pruebas:**
> Cuerpo del mensaje recibido portando el aviso de revisión obligatoria de administración.

---

#### 📊 Detalle de Ejecución: Caso 110 (Notificación de Acceso Inmediato)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-E-005** | Correo no indica aprobación para cuentas activas | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| El correo no menciona aprobación pendiente, indica acceso inmediato. | Despacho de la plantilla estándar confirmando operatividad total e inmediata de la cuenta. |

**Evidencia de Pruebas:**
> Captura del correo de bienvenida limpio de advertencias de moderación.

---

#### 📊 Detalle de Ejecución: Caso 111 (Alerta Principal de Administración)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-E-006** | Alerta enviada al admin con alerta habilitada | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se envía correo de alerta al correo principal del administrador. | El trigger de creación disparó de forma complementaria la alerta hacia el email maestro del sistema. |

**Evidencia de Pruebas:**
> Log de salida SMTP portando la notificación de nueva cuenta enviada a la casilla de administración.

---

#### 📊 Detalle de Ejecución: Caso 112 (Alerta de Administración Deshabilitada)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-E-007** | Sin alerta al admin cuando está deshabilitada | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| No se envía correo al administrador, sin errores. | El sistema omitió la sub-rutina de forma limpia al detectar el flag de configuración en apagado. |

**Evidencia de Pruebas:**
> Creación de usuario completada omitiendo alertas al administrador de manera programada.

---

#### 📊 Detalle de Ejecución: Caso 113 (Alertas Administrativas Secundarias)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-E-008** | Alerta enviada a correos administrativos adicionales válidos | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Se envía alerta a cada correo administrativo adicional válido. | Procesamiento en bucle recorriendo y despachando correos a las casillas secundarias configuradas. |

**Evidencia de Pruebas:**
> Traza de logs SMTP confirmando envíos concurrentes a las cuentas de soporte adicionales.

---

#### 📊 Detalle de Ejecución: Caso 114 (Tolerancia a Correos Secundarios Inválidos)
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **CP-E-009** | Correos adicionales inválidos no generan error crítico | Automatizado | **Exitoso** | No se encontraron defectos |

| Resultado esperado | Resultado obtenido |
| :--- | :--- |
| Sistema ignora correos inválidos y envía a los válidos sin generar error crítico. | Filtrado preventivo omitió strings corruptos en la lista, completando los envíos útiles sin romper la ejecución. |

**Evidencia de Pruebas:**
> Registro transaccional exitoso demostrando el descarte de direcciones erróneas sin afectar la experiencia de usuario.


