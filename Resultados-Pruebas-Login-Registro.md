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

