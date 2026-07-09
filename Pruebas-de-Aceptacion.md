# Pruebas de Aceptación

Esta página documenta las pruebas de aceptación (User Acceptance Testing — UAT) del proyecto,
cubriendo los 6 módulos funcionales: **Login y Registro**, **Catálogo y Búsqueda**, **Carrito
de Compras**, **Checkout y Pago**, **Gestión de Inventario** y **Sistema de Reseñas**. Todo el
contenido detallado (historias de usuario, criterios de aceptación y reportes de incidente)
está versionado en el repositorio, en
[`tests/aceptacion/`](https://github.com/DanLAQP/QA-OpenCart-Testing/tree/main/tests/aceptacion).

---

## 1. Plan de Pruebas de Aceptación

Ver el documento completo:
[Plan de Pruebas de Aceptación](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/aceptacion/README.md).

### 1.1 Alcance

A diferencia de las pruebas unitarias, de integración y de sistema (que verifican **cómo**
funciona el software técnicamente), las pruebas de aceptación verifican que el sistema
**cumple lo que el negocio pidió**, desde la perspectiva de un usuario final o de un
cliente/Product Owner que aprueba (o rechaza) la entrega.

| Nivel | Pregunta que responde | Quién lo valida |
|---|---|---|
| Unitarias | ¿La función/clase hace lo que debería, aislada? | El equipo de desarrollo |
| Integración | ¿Los módulos se comunican correctamente entre sí y con la BD? | El equipo de QA |
| Sistema | ¿El sistema completo (funcional + no funcional) cumple los requisitos técnicos? | El equipo de QA |
| **Aceptación** | **¿El sistema resuelve el problema de negocio tal como lo pidió el cliente?** | **El cliente / usuario final / Product Owner** |

### 1.2 Ambiente evaluado

Igual que en las pruebas de sistema y no funcionales, las pruebas de aceptación se ejecutan
contra `upload/` (no `opencart/`, que tiene plantillas desincronizadas y no renderiza HTML
real).

### 1.3 Técnica de diseño

Cada módulo se documenta como un conjunto de **historias de usuario**, cada una con sus
**criterios de aceptación** en formato Gherkin (`Dado / Cuando / Entonces`), trazables a los
requisitos funcionales técnicos ya documentados en
[`docs/Requisitos-funcionales/`](https://github.com/DanLAQP/QA-OpenCart-Testing/tree/main/docs/Requisitos-funcionales).

---

## 2. Diseño de Casos de Prueba

Cada módulo tiene su propio documento con las historias de usuario y sus criterios de
aceptación:

| Módulo | Historias de usuario | Documento |
|---|---|---|
| 1. Login y Registro | 5 | [1-Login-y-Registro.md](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/aceptacion/1-Login-y-Registro.md) |
| 2. Catálogo y Búsqueda | 5 | [2-Catalogo-y-Busqueda.md](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/aceptacion/2-Catalogo-y-Busqueda.md) |
| 3. Carrito de Compras | 5 | [3-Carrito-de-Compras.md](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/aceptacion/3-Carrito-de-Compras.md) |
| 4. Checkout y Pago | 5 | [4-Checkout-y-Pago.md](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/aceptacion/4-Checkout-y-Pago.md) |
| 5. Gestión de Inventario | 5 | [5-Gestion-de-Inventario.md](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/aceptacion/5-Gestion-de-Inventario.md) |
| 6. Sistema de Reseñas | 4 | [6-Sistema-de-Resenas.md](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/aceptacion/6-Sistema-de-Resenas.md) |

**Total: 29 historias de usuario** con sus respectivos criterios de aceptación en formato
Given/When/Then.

---

## 3. Informe de Resultados

Resumen consolidado del estado de ejecución de las 29 historias de usuario. El detalle completo
de cada escenario y su evidencia está en el "Registro de Ejecución" al final de cada documento
de módulo (enlazado en la sección 2).

### 3.1 Resumen por módulo

| Módulo | ✅ Cumple | ⚠️ Riesgo / Parcial | ⏳ Pendiente | 🔴 No cumple |
|---|---|---|---|---|
| 1. Login y Registro | 2 | 1 | 1 | 1 |
| 2. Catálogo y Búsqueda | 5 | 0 | 0 | 0 |
| 3. Carrito de Compras | 4 | 0 | 1 | 0 |
| 4. Checkout y Pago | 1 | 1 | 2 | 0 |
| 5. Gestión de Inventario | 4 | 1 | 0 | 0 |
| 6. Sistema de Reseñas | 2 | 0 | 2 | 0 |

### 3.2 Hallazgos documentados

| ID | Severidad | Módulo | Resumen |
|---|---|---|---|
| [INC-ACEPT-001](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/aceptacion/incident-reports/INC-ACEPT-001-registro-sin-confirmar-password.md) | Alta | Login y Registro | El registro de cuenta no valida que la contraseña y su confirmación coincidan — se crea la cuenta igual, dejando al usuario sin poder acceder con la contraseña que cree haber puesto |

Este hallazgo está relacionado con
[INC-USAB-001](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/usabilidad/incident-reports/INC-USAB-001-sin-validacion-confirmar-password.md)
(documentado originalmente desde la perspectiva de usabilidad) y se referencia también en la
historia de Checkout y Pago junto con
[INC-DISP-001](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/disponibilidad/incident-reports/INC-DISP-001-error-no-controlado-sin-bd.md)
(riesgo de pantalla de error técnica en vez de una pantalla de fallo amigable si la base de
datos falla durante el checkout).

### 3.3 Pendientes de verificación manual

Varios criterios quedaron marcados ⏳ porque requieren navegación manual completa (flujos de
varias pantallas con estado de sesión, cuentas con direcciones guardadas, aprobación de
reseñas desde el panel admin, configuración de zonas de envío) que no se pueden verificar solo
con peticiones HTTP aisladas. Se recomienda completarlos con una sesión de pruebas exploratorias
guiada, actualizando el "Registro de Ejecución" de cada documento de módulo correspondiente.

### 3.4 Conclusión

De las 29 historias de usuario evaluadas, **18 cumplen completamente** sus criterios de
aceptación, **3 presentan un riesgo o cumplimiento parcial** documentado, **1 no cumple** (con
su incidente correspondiente), y **6 quedan pendientes** de una verificación manual más
profunda que excede el alcance de pruebas automatizadas por HTTP.
