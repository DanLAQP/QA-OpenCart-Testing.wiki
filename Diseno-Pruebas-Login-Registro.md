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

