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




# Evidencia de Pruebas E2E Manuales

## Información general

| Campo | Detalle |
|---|---|
| **Sistema bajo prueba** | OpenCart |
| **URL del entorno** | `https://drug-disposition-expired-sponsor.trycloudflare.com/index.php?route=common/home&language=en-gb` |

---


## E2E-01 — Registro e Inicio de Sesión Completo

> **Módulo:** Login y Registro · **RF:** RF-LR-001, RF-LR-002, RF-LR-019 al RF-LR-026, RF-LR-032, RF-LR-037
> **Precondición:** El sistema está desplegado. El usuario NO tiene cuenta registrada.

### Registro con datos válidos

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 1 | Abrir `https://drug-disposition-expired-sponsor.trycloudflare.com/` | Se muestra la página principal de la tienda | _completar_ | |
| 2 | Hacer clic en `My Account → Register` | Se muestra el formulario con campos First Name, Last Name, E-Mail, Password, Newsletter y Privacy Policy | _completar_ | |
| 3 | Completar: First Name=`Juan`, Last Name=`Pérez`, Email=`juan@test.com`, Password=`Password123!` | Los campos aceptan los datos sin errores | _completar_ | |
| 4 | Activar el toggle de Privacy Policy | El toggle cambia visualmente a activado | _completar_ | |
| 5 | Hacer clic en `Continue` | El sistema crea la cuenta y redirige a `account/success` | _completar_ | |

**Capturas:**
<img width="1540" height="973" alt="image" src="https://github.com/user-attachments/assets/e7fffe6b-8d45-458d-aba6-116fbe0e397f" />
<img width="1003" height="645" alt="image" src="https://github.com/user-attachments/assets/4ca16a46-b08f-4e6b-bb8a-9bab626ac770" />
<img width="1003" height="641" alt="image" src="https://github.com/user-attachments/assets/21990945-c434-450a-b89d-fab1666ade36" />
<img width="1138" height="551" alt="image" src="https://github.com/user-attachments/assets/84600551-6f0d-4566-a2fc-d8707cd919b5" />



### Registro rechazado con campos vacíos

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 6 | Ir al formulario de registro y dejarlo vacío. Hacer clic en `Continue` | El sistema muestra mensajes de error en cada campo obligatorio. No se crea ninguna cuenta | _completar_ | |

**Capturas:**
<img width="1153" height="922" alt="image" src="https://github.com/user-attachments/assets/41251393-a9db-4747-ba24-486ef68a5d9d" />


### Registro rechazado con email duplicado

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 7 | Intentar registrarse nuevamente con el email `juan@test.com` ya registrado | El sistema muestra mensaje de email ya registrado. No crea cuenta duplicada | _completar_ | |

**Capturas:**
<img width="1165" height="831" alt="image" src="https://github.com/user-attachments/assets/c2bbdd35-3889-4d30-a8e6-fc4a68fc0d78" />
<img width="660" height="115" alt="image" src="https://github.com/user-attachments/assets/a6e2feab-7afb-4731-af96-8a8db3bad9f9" />



### Login exitoso

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 8 | Ir a `My Account → Login` | Se muestra el formulario con E-Mail Address, Password y enlace Forgotten Password | _completar_ | |
| 9 | Ingresar `juan@test.com` y `Password123!`. Hacer clic en `Login` | El sistema autentica al cliente y redirige a `My Account` mostrando el nombre del usuario | _completar_ | |

**Capturas:**
<img width="1141" height="659" alt="image" src="https://github.com/user-attachments/assets/cc064979-dea7-4b62-ad34-13fd8ccebd59" />
<img width="495" height="399" alt="image" src="https://github.com/user-attachments/assets/2882db23-646d-4d08-8eba-f18aee5d341b" />
<img width="870" height="840" alt="image" src="https://github.com/user-attachments/assets/d2fb99b6-367b-4e78-b17b-1854385c6cdc" />



### Login rechazado con contraseña incorrecta

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 10 | Cerrar sesión y volver al login. Ingresar email correcto con password `incorrecta999`. Hacer clic en `Login` | El sistema muestra error genérico sin especificar qué campo falló. No inicia sesión | _completar_ | |

**Capturas:**
<img width="678" height="423" alt="image" src="https://github.com/user-attachments/assets/bf8b0560-27f6-4c00-8d15-f8440fa01029" />


### Cierre de sesión

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 11 | Estando autenticado hacer clic en `Logout` | La sesión se cierra y el sistema redirige a la página principal. El menú vuelve a mostrar `My Account` sin datos del usuario | _completar_ | |

**Capturas:**
<img width="597" height="836" alt="image" src="https://github.com/user-attachments/assets/1b3eb6b2-5733-4fe7-99b3-a5be9d3a4b97" />
<img width="1012" height="193" alt="image" src="https://github.com/user-attachments/assets/f5126f96-d5af-4669-ba7e-037ea0f37789" />

> **Resultado E2E-01:** ✅ Aprobado 

---


## E2E-02 — Búsqueda y Visualización de Producto

> **Módulo:** Catálogo y Búsqueda · **RF:** RF-CAT-009, RF-CAT-010, RF-CAT-013, RF-CAT-014, RF-CAT-017, RF-CAT-018
> **Precondición:** El sistema tiene al menos 5 productos cargados en el catálogo.

### Búsqueda con resultados

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 1 | Ingresar `mac` en la barra de búsqueda y presionar Enter | Se muestran productos relacionados. El título de la página incluye el término buscado | _completar_ | |
| 2 | Buscar `xyzproductoinexistente999` | El sistema muestra mensaje de sin resultados sin errores ni pantalla en blanco | _completar_ | |
| 3 | Buscar con la barra vacía | El sistema responde de forma controlada sin generar error fatal | _completar_ | |

**Capturas:**
<img width="1252" height="877" alt="image" src="https://github.com/user-attachments/assets/afb0192a-de79-47d9-b225-571b080230a3" /> 
<img width="1254" height="489" alt="image" src="https://github.com/user-attachments/assets/01a30cfb-a511-491f-8d43-1fee2b109008" />
<img width="1261" height="519" alt="image" src="https://github.com/user-attachments/assets/62a67bbd-25b1-4db7-a8cd-83465d3aec5b" />


### Navegación por categorías

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 4 | Hacer clic en una categoría del menú (ej. `Desktops`) | Se muestra la lista de productos con nombre, imagen y precio | _completar_ | |
| 5 | Hacer clic en una subcategoría | Se muestran los productos de la subcategoría. El breadcrumb refleja la ruta completa | _completar_ | |

**Capturas:**
<img width="379" height="281" alt="image" src="https://github.com/user-attachments/assets/85994809-aaf9-41f0-9236-a0ae9dd7d819" />
<img width="1298" height="795" alt="image" src="https://github.com/user-attachments/assets/7b2dd35b-9229-4668-acb3-6918acbd74bf" />


### Ordenamiento y paginación

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 6 | Usar `Sort By → Name (A - Z)` | Los productos se reordenan alfabéticamente de A a Z | _completar_ | |
| 7 | Cambiar a `Price (Low > High)` | Los productos se reordenan de menor a mayor precio | _completar_ | |
| 8 | Usar la paginación para ir a la página 2 (si aplica) | Se muestra la segunda página de productos sin errores | _completar_ | |

**Capturas:**
<img width="916" height="610" alt="image" src="https://github.com/user-attachments/assets/10fe5eff-4f60-4167-a1cf-a43a64a2e349" />
<img width="964" height="753" alt="image" src="https://github.com/user-attachments/assets/6285dc4b-6f33-4053-97c9-38f5bfa54cb8" />

### Detalle de producto

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 9 | Hacer clic en un producto de los resultados | Se muestra la ficha completa con nombre, descripción, precio, imagen y botón `Add to Cart` | _completar_ | |
| 10 | Verificar el breadcrumb en el detalle del producto | Muestra: Inicio → Categoría → Nombre del producto | _completar_ | |

**Capturas:**
<img width="1171" height="845" alt="image" src="https://github.com/user-attachments/assets/90c73b97-b3d6-448e-a626-b52cf8856df0" />

> **Resultado E2E-02:** ✅ Aprobado 

---

## E2E-03 — Agregar Producto al Carrito

> **Módulo:** Carrito de Compras
> **Precondición:** El sistema tiene productos disponibles con stock > 0.

### Agregar y verificar carrito

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 1 | Ir al detalle de un producto disponible | Se muestra la ficha del producto con botón `Add to Cart` activo | _completar_ | |
| 2 | Seleccionar cantidad `1` y hacer clic en `Add to Cart` | El sistema muestra notificación de éxito. El contador del carrito en el header se actualiza | _completar_ | |
| 3 | Ir a `Shopping Cart` | El producto aparece con nombre, cantidad `1`, precio unitario y subtotal correctos | _completar_ | |

**Capturas:**
<img width="643" height="200" alt="image" src="https://github.com/user-attachments/assets/b23c3f9b-df53-48b2-97ee-84e60d74eb1a" />
<img width="579" height="104" alt="image" src="https://github.com/user-attachments/assets/e11cfc67-25e2-4ac2-acfb-2e8db9d6c710" />
<img width="1230" height="466" alt="image" src="https://github.com/user-attachments/assets/2b6cf2c4-da59-4636-9566-9222c9eb4b69" />


### Modificar cantidad y eliminar

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 4 | Cambiar la cantidad a `3` y actualizar | El subtotal y el total del carrito se actualizan correctamente | _completar_ | |
| 5 | Agregar un segundo producto diferente | El carrito muestra ambos productos con totales correctos | _completar_ | |
| 6 | Hacer clic en el botón eliminar de uno de los productos | El producto desaparece del carrito y el total se recalcula | _completar_ | |
| 7 | Eliminar todos los productos | El carrito queda vacío con mensaje de carrito vacío | _completar_ | |

**Capturas:**
<img width="1213" height="333" alt="image" src="https://github.com/user-attachments/assets/cd77712f-54c3-4b03-b5c9-419d0e2c4fb9" />
<img width="1236" height="646" alt="image" src="https://github.com/user-attachments/assets/335dfbc6-3ddb-4869-abc0-5810ce87cd8b" />
<img width="1292" height="340" alt="image" src="https://github.com/user-attachments/assets/5d5b0877-de76-46c4-97cb-d5832cab2119" />

> **Resultado E2E-03:** ✅ Aprobado 

---

## E2E-04 — Flujo Completo de Compra

> **Módulo:** Checkout / Pago
> **Precondición:** Usuario autenticado con al menos un producto en el carrito y dirección configurada.

### Proceso de checkout

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 1 | Con productos en el carrito hacer clic en `Checkout` | El sistema inicia el proceso de checkout mostrando los pasos a seguir | _completar_ | |
| 2 | Intentar checkout con el carrito vacío | El sistema muestra mensaje de carrito vacío y no permite continuar | _completar_ | |
| 3 | Seleccionar o ingresar la dirección de envío | La dirección queda seleccionada y el sistema permite avanzar | _completar_ | |
| 4 | Seleccionar método de envío (ej. `Flat Rate`) | El método queda seleccionado con su costo en el resumen | _completar_ | |
| 5 | Seleccionar método de pago (ej. `Cash On Delivery`) | El método queda seleccionado y permite avanzar a confirmación | _completar_ | |
| 6 | Revisar el resumen del pedido | Muestra productos, cantidades, precio, envío, impuestos y total final correctos | _completar_ | |
| 7 | Hacer clic en `Confirm Order` | El sistema procesa el pedido y muestra la confirmación con número de orden único | _completar_ | |
| 8 | Ir a `My Account → Order History` | La orden aparece en el historial con estado, fecha y total correctos | _completar_ | |

**Capturas:**
<img width="1202" height="918" alt="image" src="https://github.com/user-attachments/assets/046fdf3f-a94e-432b-b764-4ff3c368d54f" />
<img width="720" height="842" alt="image" src="https://github.com/user-attachments/assets/be1a7d82-d36f-4cd2-9395-22dc83314586" />
<img width="1228" height="220" alt="image" src="https://github.com/user-attachments/assets/8511a11d-6d44-4ea6-9d76-07e0e79a6c69" />
<img width="922" height="425" alt="image" src="https://github.com/user-attachments/assets/6bde3881-6030-4684-bebd-2012b250aa7f" />

> **Resultado E2E-04:** ✅ Aprobado 

---

## E2E-05 — Dejar Reseña de Producto

> **Módulo:** Sistema de Reseñas
> **Precondición:** Usuario autenticado. Producto disponible en el catálogo.

### Escribir y enviar reseña

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 1 | Iniciar sesión y navegar al detalle de un producto | Se muestra la ficha del producto con la pestaña `Reviews` visible | _completar_ | |
| 2 | Hacer clic en la pestaña `Reviews` | Se muestra el formulario con campos: nombre, reseña y calificación (1-5 estrellas) | _completar_ | |
| 3 | Completar el formulario con datos válidos y hacer clic en `Continue` | El sistema confirma el envío indicando que la reseña está pendiente de aprobación | _completar_ | |
| 4 | Intentar enviar con el campo de texto vacío | El sistema muestra error indicando que el campo es obligatorio | _completar_ | |
| 5 | Intentar enviar sin seleccionar calificación | El sistema muestra error indicando que la calificación es obligatoria | _completar_ | |

**Capturas:**
<img width="1265" height="591" alt="image" src="https://github.com/user-attachments/assets/3252ae54-9d5c-4b7b-a7d6-dae2846339e3" />
<img width="619" height="152" alt="image" src="https://github.com/user-attachments/assets/c4817d4e-6982-4892-b711-bfafae1888bc" />
<img width="1236" height="464" alt="image" src="https://github.com/user-attachments/assets/41463c1d-665e-42e6-abd3-f70a949c1d83" />

> **Resultado E2E-05:** ✅ Aprobado 

---

## E2E-06 — Gestión de Inventario

> **Módulo:** Gestión de Inventario
> **Precondición:** Acceso al panel de administración con credenciales válidas.

### Crear producto

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 1 | Iniciar sesión en el panel admin | Acceso al dashboard de administración | _completar_ | |
| 2 | Ir a `Catalog → Products` y hacer clic en `+` | Se muestra el formulario de creación de producto | _completar_ | |
| 3 | Completar: Name=`Producto Test E2E`, Price=`99.99`, Quantity=`10` y asignar categoría. Guardar | El producto se guarda y aparece en la lista del admin | _completar_ | |
| 4 | Ir a la tienda y buscar `Producto Test E2E` | El producto aparece en resultados con nombre y precio correctos | _completar_ | |

**Capturas:**
<img width="1455" height="907" alt="image" src="https://github.com/user-attachments/assets/5b4a7ce7-f2e6-44e9-8ea7-3367a23e5cd4" />
<img width="567" height="80" alt="image" src="https://github.com/user-attachments/assets/f953bf91-edab-46ef-804a-4a1fc26fcfa1" />
<img width="890" height="879" alt="image" src="https://github.com/user-attachments/assets/c0bb1bb3-0a53-4521-8643-2324b2c7e53e" />

### Editar y gestionar stock

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 5 | Editar el producto y cambiar el precio a `149.99`. Guardar | El producto muestra el nuevo precio `$149.99` en la tienda | _completar_ | |
| 6 | Establecer `Quantity = 0` y guardar. Verificar en la tienda | El producto muestra `Out of Stock` y no permite agregarlo al carrito | _completar_ | |
| 7 | Cambiar `Status = Disabled` y guardar | El producto deja de ser visible en la tienda pero sigue en el admin | _completar_ | |
| 8 | Seleccionar el producto y hacer clic en `Delete`. Confirmar | El producto desaparece del admin y de la tienda | _completar_ | |

**Capturas:**
<img width="463" height="489" alt="image" src="https://github.com/user-attachments/assets/bb17b0b5-07c5-4ab1-bc23-144dbac08908" /
<img width="541" height="515" alt="image" src="https://github.com/user-attachments/assets/3f2ed65e-3f84-49dc-9ae9-f5c5913dd812" />
<img width="589" height="336" alt="image" src="https://github.com/user-attachments/assets/1e59acfd-e77e-4c41-88c1-c9214b549563" />
<img width="636" height="161" alt="image" src="https://github.com/user-attachments/assets/8c021a9a-88a1-4cf1-9cae-aaa0a7d63cb5" />


> **Resultado E2E-06:** ✅ Aprobado 

---

## E2E-07 — Recuperación de Contraseña

> **Módulo:** Login y Registro · **RF:** RF-LR-043 al RF-LR-060
> **Precondición:** Usuario registrado con email válido accesible.

### Solicitar recuperación

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 1 | Ir al login y hacer clic en `Forgotten Password` | El sistema redirige a `account/forgotten` con campo de email | _completar_ | |
| 2 | Ingresar email registrado y hacer clic en `Continue` | El sistema muestra confirmación de envío del enlace de recuperación | _completar_ | |
| 3 | Intentar recuperación con email no registrado | El sistema muestra error indicando que el email no existe | _completar_ | |
| 4 | Intentar recuperación con email vacío | El sistema muestra error de campo requerido | _completar_ | |

**Capturas:**
- Paso 1 — Formulario de recuperación: 
- Paso 2 — Confirmación de envío: 
- Paso 3 — Error email no registrado: 

### Restablecer contraseña

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 5 | Abrir el correo y hacer clic en el enlace de recuperación | El sistema muestra el formulario para ingresar la nueva contraseña | _completar_ | |
| 6 | Ingresar contraseña que no cumple las reglas de complejidad | El sistema muestra mensajes específicos por cada regla incumplida | _completar_ | |
| 7 | Ingresar confirmación diferente a la contraseña nueva | El sistema muestra error de confirmación no coincide | _completar_ | |
| 8 | Ingresar `NuevaPass123!` y confirmar correctamente. Hacer clic en `Continue` | El sistema actualiza la contraseña y redirige al login | _completar_ | |
| 9 | Intentar usar el mismo enlace de recuperación por segunda vez | El sistema rechaza el enlace indicando que ya fue usado o es inválido | _completar_ | |

**Capturas:**
- Paso 5 — Formulario de nueva contraseña: 
- Paso 6 — Errores de complejidad: 
- Paso 8 — Redirección al login: 
- Paso 9 — Enlace inválido al reusar: 

### Verificar acceso con nueva contraseña

| # | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 10 | Ir al login e ingresar email y la nueva contraseña `NuevaPass123!` | El login es exitoso y redirige a `My Account` | _completar_ | |
| 11 | Intentar iniciar sesión con la contraseña anterior | El sistema rechaza el intento con mensaje de error genérico | _completar_ | |

**Capturas:**
- Paso 10 — Login exitoso con nueva contraseña: 
- Paso 11 — Error con contraseña anterior: 

> **Resultado E2E-07:** ✅ Aprobado / ❌ Fallido / ⚠️ Con observaciones
> **Observaciones:** _completar_

---

## Resumen general

| Flujo | Módulo | Total pasos | ✅ Aprobados | ❌ Fallidos | ⚠️ Con obs. | Estado final |
|---|---|---|---|---|---|---|
| E2E-01 | Login y Registro | 11 | | | | |
| E2E-02 | Catálogo y Búsqueda | 10 | | | | |
| E2E-03 | Carrito de Compras | 7 | | | | |
| E2E-04 | Checkout / Pago | 8 | | | | |
| E2E-05 | Sistema de Reseñas | 9 | | | | |
| E2E-06 | Gestión de Inventario | 8 | | | | |
| E2E-07 | Recuperación de Contraseña | 11 | | | | |
| **Total** | | **64** | | | | |

---

## Defectos encontrados

> Completar si algún paso falla. Registrar también como Issue en GitHub.

| ID | Flujo | Paso | Descripción | Severidad | Issue GitHub |
|---|---|---|---|---|---|
| DEF-001 | | | | Alta / Media / Baja | #_ |
| DEF-002 | | | | Alta / Media / Baja | #_ |



