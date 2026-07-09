# 8. Evidencias y Resultados de Pruebas de Sistema

Este documento presenta los resultados obtenidos al ejecutar el plan de pruebas de sistema
definido en [Plan de Pruebas de Sistema](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/sistema/README.md),
específicamente la sección **4. Requisitos No Funcionales (RNF)**. Toda la evidencia detallada
(checklists completos, scripts, capturas y reportes de incidente) está versionada en el
repositorio, en [`tests/no-funcionales/`](https://github.com/DanLAQP/QA-OpenCart-Testing/tree/main/tests/no-funcionales).

**Ambiente evaluado**: OpenCart instalado en `upload/` (XAMPP local) — es la copia del código
con las plantillas `.twig` correctas y sincronizadas con el framework (`opencart/` tiene
plantillas desincronizadas y no se usó para estas pruebas).

---

## 8.1 RNF-01 — Rendimiento

**Herramienta**: [k6](https://k6.io/)
**Resultado**: ✅ **Todos los umbrales cumplidos**

Se ejecutaron 2 escenarios de carga cubriendo los 6 módulos funcionales del proyecto (Login y
Registro, Catálogo y Búsqueda, Carrito, Checkout, Gestión de Inventario, Reseñas), simulando
hasta 59 usuarios virtuales concurrentes combinados.

| Métrica | Umbral | Resultado |
|---|---|---|
| Tiempo de respuesta HTTP global (p95) | < 800 ms | 257.39 ms ✅ |
| Tasa de errores HTTP | < 1% | 0.00% ✅ |
| Tasa de errores de negocio | < 5% | 0.00% ✅ |
| Login y Registro (p95) | < 700 ms | 264.13 ms ✅ |
| Catálogo y Búsqueda (p95) | < 500 ms | 371.31 ms ✅ |
| Carrito de compras (p95) | < 600 ms | 104.37 ms ✅ |
| Checkout y Pago (p95) | < 700 ms | 207.68 ms ✅ |
| Gestión de Inventario (p95) | < 600 ms | 215.78 ms ✅ |
| Listado admin de inventario (p95) | < 1000 ms | 119.48 ms ✅ |
| Reseñas (p95) | < 500 ms | 223.13 ms ✅ |

**Evidencia**: [reporte baseline completo](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/reports/baseline-2026-07-08.md) ·
[script de carga](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/k6/seis-modulos-carga.js) ·
![Evidencia k6](https://raw.githubusercontent.com/DanLAQP/QA-OpenCart-Testing/main/docs/evidencias/no_funcionales/prueba_rendimiento_con_k6_1.png)

---

## 8.2 RNF-02 — Seguridad

**Herramienta**: Checklist OWASP Top 10 (2021) + script de verificación en Node.js
**Resultado**: ⚠️ **3 hallazgos** (12 checks pass, 3 warn, 2 fail)

| ID | Severidad | Hallazgo |
|---|---|---|
| [INC-SEG-003](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/seguridad/incident-reports/INC-SEG-003-directory-listing-storage.md) | Alta | Directory listing habilitado en `system/storage/`, expone backups, logs y sesiones |
| [INC-SEG-002](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/seguridad/incident-reports/INC-SEG-002-sin-rate-limiting-login.md) | Alta (no confirmada) | No se observó bloqueo tras múltiples intentos fallidos de login admin |
| [INC-SEG-001](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/seguridad/incident-reports/INC-SEG-001-headers-seguridad-ausentes.md) | Media | Faltan headers de seguridad HTTP (X-Frame-Options, CSP, etc.) |

Verificado correctamente (✅): contraseñas con hash bcrypt (RNF-02-01), cookie de sesión con
`HttpOnly`/`SameSite` (RNF-02-02 parcial), sin exposición de errores SQL ante inyección, XSS
reflejado escapado correctamente.

**Evidencia**: [checklist completo](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/seguridad/checklist-owasp.md) ·
[script de verificación](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/seguridad/scripts/verificacion-seguridad.js)

---

## 8.3 RNF-03 — Usabilidad

**Herramienta**: Evaluación heurística (10 heurísticas de Nielsen)
**Resultado**: ⚠️ **1 hallazgo**

| ID | Severidad | Hallazgo |
|---|---|---|
| [INC-USAB-001](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/usabilidad/incident-reports/INC-USAB-001-sin-validacion-confirmar-password.md) | Alta | El registro de cuenta no valida que la contraseña y su confirmación coincidan — se verificó enviando una petición directa con ambos campos distintos y la cuenta se creó sin advertencia |

Verificado correctamente (✅): mensajes de error claros que señalan el campo afectado
(RNF-03-01), confirmación visible al agregar productos al carrito y al enviar reseñas.

**Evidencia**: [checklist completo](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/usabilidad/checklist-usabilidad.md)

---

## 8.4 RNF-05 — Adaptabilidad / Responsive

**Herramienta**: [Responsively App](https://responsively.app/) (iPhone 12 Pro 390×844, iPad 768×1024, MacBook Pro 1440×900)
**Resultado**: ✅ **Sin hallazgos**

Se verificaron 4 vistas clave en los 3 viewports simultáneamente: home de la tienda, dashboard
del panel admin, formulario de pedidos en admin, y login de admin. En los 3 tamaños el menú
colapsa correctamente en móvil, no hay overflow horizontal, y los formularios se mantienen
usables.

**Evidencia**: [checklist completo](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/responsive/checklist-responsive.md)

![Home responsive](https://raw.githubusercontent.com/DanLAQP/QA-OpenCart-Testing/main/docs/evidencias/no_funcionales/prueba_resposive_con_responsively_cliente.png)

![Admin responsive](https://raw.githubusercontent.com/DanLAQP/QA-OpenCart-Testing/main/docs/evidencias/no_funcionales/prueba_resposive_con_responsively.png)

---

## 8.5 RNF-06 — Disponibilidad

**Herramienta**: Prueba de recuperación ante caída controlada de MySQL
**Resultado**: ⚠️ **1 hallazgo**, recuperación exitosa

Se detuvo el servicio MySQL manualmente y se midió el comportamiento del sitio, luego se
reinició y se midió el tiempo de recuperación.

| Verificación | Resultado |
|---|---|
| El sitio se recupera automáticamente al restablecer MySQL, sin reiniciar Apache | ✅ Recuperación inmediata (~0.12s tras reconexión) |
| El sitio responde con un código de error apropiado (503) mientras la BD no está disponible | 🔴 No — responde HTTP 200 con un stack trace de PHP expuesto |

| ID | Severidad | Hallazgo |
|---|---|---|
| [INC-DISP-001](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/disponibilidad/incident-reports/INC-DISP-001-error-no-controlado-sin-bd.md) | Alta | Sin base de datos disponible, el sitio expone un stack trace completo de PHP con rutas absolutas del servidor, en vez de una página de mantenimiento controlada |

**Evidencia**: [checklist completo](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/disponibilidad/checklist-disponibilidad.md)

![Cliente sin BD](https://raw.githubusercontent.com/DanLAQP/QA-OpenCart-Testing/main/docs/evidencias/no_funcionales/cliente_opencart_sinDB.png)

![Admin sin BD](https://raw.githubusercontent.com/DanLAQP/QA-OpenCart-Testing/main/docs/evidencias/no_funcionales/admin_opencart_sinDB.png)

---

## 8.6 RNF-07 — Mantenibilidad

**Herramienta**: Revisión de cobertura de PHPUnit existente + revisión del pipeline de CI
**Resultado**: ⚠️ **2 hallazgos**

| Métrica | Cobertura global | Detalle |
|---|---|---|
| Líneas | 27.48% | 554 / 2016 |
| Métodos | 28.45% | 101 / 355 |

Desglosando por clase de negocio (una por módulo funcional), la cobertura real es mucho mejor
de lo que sugiere el número global:

| Módulo | Cobertura (líneas) |
|---|---|
| Login y Registro | 89.04% |
| Carrito de compras | 94.44% |
| Catálogo y Búsqueda | 100% |
| Checkout y Pago | 100% |
| Gestión de Inventario | 100% |
| Reseñas | 86.30% |

| ID | Severidad | Hallazgo |
|---|---|---|
| [INC-MANT-002](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/mantenibilidad/incident-reports/INC-MANT-002-pipeline-lint-roto.md) | Alta | El workflow de CI `Lint-4.yml` ejecuta PHPStan y php-cs-fixer desde `tools/*.phar`, archivos que no existen en el repositorio |
| [INC-MANT-001](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/mantenibilidad/incident-reports/INC-MANT-001-cobertura-global-enganosa.md) | Media | La cobertura global (27.48%) mezcla código de negocio bien probado con infraestructura del framework sin pruebas, lo que puede llevar a conclusiones erróneas si se cita sin contexto |

**Evidencia**: [checklist completo](https://github.com/DanLAQP/QA-OpenCart-Testing/blob/main/tests/no-funcionales/mantenibilidad/checklist-mantenibilidad.md)

---

## 8.7 Resumen General

| RNF | Categoría | Estado | Hallazgos |
|---|---|---|---|
| RNF-01 | Rendimiento | ✅ Completo | 0 |
| RNF-02 | Seguridad | ✅ Completo | 3 |
| RNF-03 | Usabilidad | ✅ Completo | 1 |
| RNF-05 | Adaptabilidad / Responsive | ✅ Completo | 0 |
| RNF-06 | Disponibilidad | ✅ Completo | 1 |
| RNF-07 | Mantenibilidad | ✅ Completo | 2 |

**Total**: 6 categorías evaluadas, 7 hallazgos documentados con causa raíz y recomendación de
corrección en sus respectivos `incident-reports/`.
