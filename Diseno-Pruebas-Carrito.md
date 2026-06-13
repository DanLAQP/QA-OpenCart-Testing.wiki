# 🛠️ DISEÑO DE CASOS DE PRUEBA: CARRITO DE COMPRAS

Este documento detalla el análisis analítico y el diseño de pruebas unitarias para los componentes del módulo **Carrito de Compras** de OpenCart, aplicando de forma estricta las técnicas de **Partición de Equivalencia (PE)** y **Análisis de Valores Límite (AVL)**.

---

## 📐 1. COMPONENTE: VISUALIZACIÓN DEL CARRITO

### A) Partición de Equivalencia (PE) - Visualización

| Cod. Clase | Campo / Condición de Entrada | Clase Válida (Pistas de Éxito) | Clase No Válida (Pistas de Error / Advertencia) |
| :--- | :--- | :--- | :--- |
| **RF-CART-001-PE01** | Estado del carrito | Carrito con productos. <br>*Esperado:* Muestra la pantalla del carrito. | Carrito vacío. <br>*Esperado:* Muestra una lista vacía o mensaje correspondiente. |
| **RF-CART-002-PE01** | Productos agregados | Productos existentes en el carrito. <br>*Esperado:* Construye la vista listada de productos. | Sin productos registrados. <br>*Esperado:* La lista aparece vacía. |
| **RF-CART-003-PE01** | Breadcrumbs de navegación | Usuario accede al carrito. <br>*Esperado:* Muestra Home > Carrito. | Ruta inexistente o inválida. <br>*Esperado:* No construye los breadcrumbs. |
| **RF-CART-004-PE01** | Mensajes almacenados en sesión | Existe mensaje de éxito o error. <br>*Esperado:* Muestra la notificación correspondiente. | No existen mensajes almacenados. <br>*Esperado:* No muestra alertas. |
| **RF-CART-005-PE01** | Estado de stock | Productos con stock suficiente. <br>*Esperado:* No muestra advertencias. | Producto sin stock. <br>*Esperado:* Muestra advertencia de falta de stock. |
| **RF-CART-006-PE01** | Restricción de precios | Usuario autenticado o precios públicos. <br>*Esperado:* Muestra precios. | Usuario no autenticado con precios restringidos. <br>*Esperado:* Solicita login o registro. |
| **RF-CART-007-PE01** | Visualización del peso | Configuración habilitada. <br>*Esperado:* Muestra peso total del carrito. | Configuración deshabilitada. <br>*Esperado:* No muestra peso. |
| **RF-CART-008-PE01** | Imagen del producto | Producto con imagen asociada. <br>*Esperado:* Muestra la imagen correspondiente. | Producto sin imagen. <br>*Esperado:* Utiliza imagen por defecto. |
| **RF-CART-009-PE01** | Opciones seleccionadas | Opciones válidas registradas. <br>*Esperado:* Muestra color, talla y demás opciones. | No existen opciones. <br>*Esperado:* No muestra información adicional. |
| **RF-CART-010-PE01** | Opciones tipo archivo | upload_id válido. <br>*Esperado:* Resuelve y muestra el nombre del archivo. | upload_id inexistente. <br>*Esperado:* No puede recuperar el nombre del archivo. |
| **RF-CART-011-PE01** | Longitud de opciones | Valores con longitud normal. <br>*Esperado:* Se muestran completos. | Valores excesivamente largos. <br>*Esperado:* Se truncan visualmente. |
| **RF-CART-012-PE01** | Información de suscripción | Producto asociado a un plan. <br>*Esperado:* Muestra información de la suscripción. | Producto sin plan asociado. <br>*Esperado:* No muestra información adicional. |
| **RF-CART-013-PE01** | Estado individual del stock | Producto disponible. <br>*Esperado:* Muestra disponibilidad. | Producto agotado. <br>*Esperado:* Indica indisponibilidad. |
| **RF-CART-014-PE01** | Cantidad mínima requerida | Cantidad igual o superior al mínimo. <br>*Esperado:* No muestra advertencias. | Cantidad inferior al mínimo. <br>*Esperado:* Muestra advertencia. |
| **RF-CART-015-PE01** | Política de visualización de precios | Política permite mostrar precios. <br>*Esperado:* Muestra precio unitario y total. | Política restringe precios. <br>*Esperado:* No muestra valores monetarios. |
| **RF-CART-016-PE01** | Enlace al producto | Producto existente. <br>*Esperado:* Genera enlace al detalle del producto. | Producto eliminado o inexistente. <br>*Esperado:* El enlace deja de ser válido. |
| **RF-CART-017-PE01** | Enlace de eliminación | Producto presente en el carrito. <br>*Esperado:* Genera enlace para eliminarlo. | Producto inexistente. <br>*Esperado:* La acción no tiene efecto. |

### B) Análisis de Valores Límite (AVL) - Visualización

| Cod. Límite | Límite Evaluado | Caso Válido (Dentro de Rango) | Caso No Válido (Fuera de Rango) |
| :--- | :--- | :--- | :--- |
| **RF-CART-011-VL01** | Longitud de valores de opciones | Valor con longitud menor o igual al límite permitido. <br>*Esperado:* Se muestra completo. | Valor que supera el límite visual permitido. <br>*Esperado:* El texto se trunca. |
| **RF-CART-014-VL01** | Cantidad mínima requerida | Cantidad exactamente igual al mínimo definido. <br>*Esperado:* No genera advertencia. | Cantidad una unidad inferior al mínimo. <br>*Esperado:* Muestra advertencia de cantidad mínima. |

---
## 📐 2. COMPONENTE: TOTALES Y CÁLCULO DEL CARRITO

### A) Partición de Equivalencia (PE) - Totales y Cálculo

| Cod. Clase | Campo / Condición de Entrada | Clase Válida (Pistas de Éxito) | Clase No Válida (Pistas de Error / Advertencia) |
| :--- | :--- | :--- | :--- |
| **RF-CART-018-PE01** | Impuestos aplicables | Producto con clase de impuesto válida. <br>*Esperado:* Calcula correctamente los impuestos. | Producto sin clase de impuesto asociada. <br>*Esperado:* No se aplican impuestos. |
| **RF-CART-019-PE01** | Total general del carrito | Carrito con productos válidos. <br>*Esperado:* Calcula subtotal, impuestos y total general. | Carrito vacío. <br>*Esperado:* El total es igual a cero. |
| **RF-CART-020-PE01** | Líneas de totales | Existen subtotales, impuestos y cargos adicionales. <br>*Esperado:* Muestra todas las líneas calculadas. | No existen valores calculados. <br>*Esperado:* No muestra líneas de totales. |
| **RF-CART-021-PE01** | Extensiones de tipo total | Extensiones habilitadas y configuradas. <br>*Esperado:* Integra descuentos, envío y demás conceptos. | Extensiones deshabilitadas o inexistentes. <br>*Esperado:* No agrega líneas adicionales. |
| **RF-CART-022-PE01** | Módulos adicionales del carrito | Módulos disponibles y cargados correctamente. <br>*Esperado:* Muestra módulos complementarios. | Error en carga del módulo o módulo inexistente. <br>*Esperado:* No se muestran módulos adicionales. |

### B) Análisis de Valores Límite (AVL) - Totales y Cálculo

| Cod. Límite | Límite Evaluado | Caso Válido (Dentro de Rango) | Caso No Válido (Fuera de Rango) |
| :--- | :--- | :--- | :--- |
| **RF-CART-019-VL01** | Monto total del carrito | Total mayor a 0 con productos existentes. <br>*Esperado:* Se calcula correctamente. | Total igual a 0 debido a ausencia de productos. <br>*Esperado:* Carrito sin importe acumulado. |
| **RF-CART-018-VL01** | Cantidad de clases de impuestos aplicables | Una o más clases de impuesto válidas. <br>*Esperado:* Se acumulan correctamente. | Ninguna clase de impuesto válida. <br>*Esperado:* No se generan impuestos. |

---

## 📐 3. COMPONENTE: NAVEGACIÓN DESDE EL CARRITO

### A) Partición de Equivalencia (PE) - Navegación

| Cod. Clase | Campo / Condición de Entrada | Clase Válida (Pistas de Éxito) | Clase No Válida (Pistas de Error / Advertencia) |
| :--- | :--- | :--- | :--- |
| **RF-CART-023-PE01** | Continuar comprando | Usuario con carrito activo. <br>*Esperado:* Permite volver al catálogo o página principal. | Ruta de navegación inválida. <br>*Esperado:* No se genera el enlace correctamente. |
| **RF-CART-024-PE01** | Acceso al checkout | Carrito con al menos un producto. <br>*Esperado:* Permite continuar al proceso de compra. | Carrito vacío. <br>*Esperado:* Impide avanzar al checkout. |

### B) Análisis de Valores Límite (AVL) - Navegación

| Cod. Límite | Límite Evaluado | Caso Válido (Dentro de Rango) | Caso No Válido (Fuera de Rango) |
| :--- | :--- | :--- | :--- |
| **RF-CART-024-VL01** | Cantidad de productos necesaria para checkout | Un producto en el carrito. <br>*Esperado:* Se habilita el checkout. | Cero productos en el carrito. <br>*Esperado:* Se bloquea el checkout. |

---
## 📐 4. COMPONENTE: AGREGAR PRODUCTOS AL CARRITO

### A) Partición de Equivalencia (PE) - Agregar Productos

| Cod. Clase | Campo / Condición de Entrada | Clase Válida (Pistas de Éxito) | Clase No Válida (Pistas de Error / Bloqueo) |
| :--- | :--- | :--- | :--- |
| **RF-CART-025-PE01** | Solicitud de agregado | Producto enviado desde el frontend. <br>*Esperado:* Se procesa la solicitud de agregado. | Solicitud inválida o incompleta. <br>*Esperado:* Se rechaza la operación. |
| **RF-CART-026-PE01** | Datos recibidos del producto | product_id, cantidad y opciones válidas. <br>*Esperado:* Se construye correctamente el producto a agregar. | product_id inexistente o datos faltantes. <br>*Esperado:* Se genera error. |
| **RF-CART-027-PE01** | Existencia del producto | Producto existente en la base de datos. <br>*Esperado:* Continúa el proceso de agregado. | Producto inexistente. <br>*Esperado:* Se devuelve error de producto. |
| **RF-CART-028-PE01** | Producto variante | Variante asociada a un producto maestro. <br>*Esperado:* Se resuelve correctamente el producto principal. | Variante sin relación válida. <br>*Esperado:* No se completa el agregado. |
| **RF-CART-029-PE01** | Combinación de variantes y opciones | Opciones compatibles con la variante. <br>*Esperado:* Se combinan correctamente. | Opciones incompatibles. <br>*Esperado:* Se produce inconsistencia y error. |
| **RF-CART-030-PE01** | Opciones obligatorias | Todas las opciones requeridas fueron enviadas. <br>*Esperado:* Permite agregar el producto. | Falta una opción obligatoria. <br>*Esperado:* Se devuelve error de validación. |
| **RF-CART-031-PE01** | Validación por expresión regular | El valor ingresado cumple la expresión definida. <br>*Esperado:* La validación es exitosa. | El valor no cumple la expresión regular. <br>*Esperado:* Se genera error. |
| **RF-CART-032-PE01** | Plan de suscripción | Se selecciona una suscripción válida. <br>*Esperado:* Continúa el proceso. | No se selecciona una suscripción requerida o es inválida. <br>*Esperado:* Se genera error. |
| **RF-CART-033-PE01** | Resultado del agregado | Todas las validaciones son correctas. <br>*Esperado:* El producto se agrega al carrito. | Alguna validación falla. <br>*Esperado:* El producto no se agrega. |
| **RF-CART-034-PE01** | Mensaje de éxito | Operación completada correctamente. <br>*Esperado:* Devuelve mensaje de éxito y enlaces al carrito y producto. | Error durante el agregado. <br>*Esperado:* No se genera mensaje de éxito. |
| **RF-CART-035-PE01** | Redirección por fallo | Todas las validaciones son satisfactorias. <br>*Esperado:* Permanece en el flujo normal. | Alguna validación falla. <br>*Esperado:* Redirige al detalle del producto. |
| **RF-CART-036-PE01** | Métodos de pago y envío previos | Existían métodos calculados previamente. <br>*Esperado:* Se eliminan y recalculan. | No existen métodos almacenados. <br>*Esperado:* Continúa sin errores. |

### B) Análisis de Valores Límite (AVL) - Agregar Productos

| Cod. Límite | Límite Evaluado | Caso Válido (Dentro de Rango) | Caso No Válido (Fuera de Rango) |
| :--- | :--- | :--- | :--- |
| **RF-CART-026-VL01** | Cantidad solicitada | Cantidad = 1. <br>*Esperado:* Se agrega correctamente. | Cantidad = 0. <br>*Esperado:* No se agrega el producto. |
| **RF-CART-030-VL01** | Número de opciones obligatorias | Todas las opciones requeridas presentes. <br>*Esperado:* Validación satisfactoria. | Falta al menos una opción obligatoria. <br>*Esperado:* Se produce error. |
| **RF-CART-031-VL01** | Longitud o formato del texto | Valor exactamente dentro del patrón permitido. <br>*Esperado:* Aceptado. | Valor fuera del patrón definido. <br>*Esperado:* Rechazado. |
| **RF-CART-032-VL01** | Selección de suscripción | Identificador de suscripción válido. <br>*Esperado:* Se acepta. | Identificador inexistente o vacío. <br>*Esperado:* Se genera error. |

---
## 📐 5. COMPONENTE: EDICIÓN DE PRODUCTOS DEL CARRITO

### A) Partición de Equivalencia (PE) - Edición de Productos

| Cod. Clase | Campo / Condición de Entrada | Clase Válida (Pistas de Éxito) | Clase No Válida (Pistas de Error / Bloqueo) |
| :--- | :--- | :--- | :--- |
| **RF-CART-037-PE01** | Actualización de cantidad | Producto existente y cantidad válida. <br>*Esperado:* Se actualiza la cantidad del producto. | Producto inexistente o identificador inválido. <br>*Esperado:* No se realiza la actualización. |
| **RF-CART-038-PE01** | Identificación del producto | Clave interna (key/cart_id) válida. <br>*Esperado:* Se localiza correctamente el producto del carrito. | Clave inexistente. <br>*Esperado:* No encuentra el producto. |
| **RF-CART-039-PE01** | Confirmación de actualización | El carrito conserva productos después de la edición. <br>*Esperado:* Devuelve mensaje de actualización exitosa. | Error durante la actualización. <br>*Esperado:* No devuelve confirmación. |
| **RF-CART-040-PE01** | Estado posterior a la actualización | El carrito continúa conteniendo productos. <br>*Esperado:* Permanece en el carrito. | La actualización deja el carrito sin productos. <br>*Esperado:* Redirige al carrito vacío. |
| **RF-CART-041-PE01** | Información previa de compra | Existen datos de pedido, envío o pago almacenados. <br>*Esperado:* Se eliminan para forzar recálculo. | No existen datos almacenados. <br>*Esperado:* Continúa sin errores. |

### B) Análisis de Valores Límite (AVL) - Edición de Productos

| Cod. Límite | Límite Evaluado | Caso Válido (Dentro de Rango) | Caso No Válido (Fuera de Rango) |
| :--- | :--- | :--- | :--- |
| **RF-CART-037-VL01** | Cantidad actualizada | Cantidad = 1. <br>*Esperado:* El producto permanece en el carrito. | Cantidad = 0. <br>*Esperado:* Puede provocar carrito vacío. |
| **RF-CART-040-VL01** | Número de productos restantes | 1 o más productos después de editar. <br>*Esperado:* Permanece en el carrito. | 0 productos después de editar. <br>*Esperado:* Redirección al carrito. |

---

## 📐 6. COMPONENTE: ELIMINACIÓN DE PRODUCTOS DEL CARRITO

### A) Partición de Equivalencia (PE) - Eliminación de Productos

| Cod. Clase | Campo / Condición de Entrada | Clase Válida (Pistas de Éxito) | Clase No Válida (Pistas de Error / Bloqueo) |
| :--- | :--- | :--- | :--- |
| **RF-CART-042-PE01** | Eliminación de producto | Producto existente en el carrito. <br>*Esperado:* El producto es eliminado correctamente. | Producto inexistente. <br>*Esperado:* No se modifica el carrito. |
| **RF-CART-043-PE01** | Confirmación de eliminación | Permanecen productos en el carrito. <br>*Esperado:* Devuelve mensaje de eliminación exitosa. | Error durante la eliminación. <br>*Esperado:* No devuelve confirmación. |
| **RF-CART-044-PE01** | Estado final del carrito | Aún quedan productos en el carrito. <br>*Esperado:* Continúa en la vista actual. | Se elimina el último producto. <br>*Esperado:* Muestra carrito vacío o redirección correspondiente. |
| **RF-CART-045-PE01** | Limpieza de información asociada | Existen datos de pedido, envío, pago o recompensas. <br>*Esperado:* Se eliminan para recalcular información. | No existen datos previos. <br>*Esperado:* Continúa normalmente. |

### B) Análisis de Valores Límite (AVL) - Eliminación de Productos

| Cod. Límite | Límite Evaluado | Caso Válido (Dentro de Rango) | Caso No Válido (Fuera de Rango) |
| :--- | :--- | :--- | :--- |
| **RF-CART-044-VL01** | Cantidad de productos restantes | Queda exactamente 1 producto después de eliminar. <br>*Esperado:* El carrito continúa activo. | Quedan 0 productos después de eliminar. <br>*Esperado:* Carrito vacío. |
| **RF-CART-042-VL01** | Número de productos a eliminar | Eliminación de un producto existente. <br>*Esperado:* Operación exitosa. | Eliminación de producto inexistente. <br>*Esperado:* Sin cambios en el carrito. |

---
## 📐 7. COMPONENTE: PERSISTENCIA Y COMPORTAMIENTO INTERNO DEL CARRITO

### A) Partición de Equivalencia (PE) - Persistencia y Comportamiento Interno

| Cod. Clase | Campo / Condición de Entrada | Clase Válida (Pistas de Éxito) | Clase No Válida (Pistas de Error / Bloqueo) |
| :--- | :--- | :--- | :--- |
| **RF-CART-046-PE01** | Asociación del carrito | Store ID, Customer ID y Session ID válidos. <br>*Esperado:* El carrito se almacena correctamente. | Alguno de los identificadores es inválido. <br>*Esperado:* No se recupera el carrito correctamente. |
| **RF-CART-047-PE01** | Vigencia del carrito | Carrito de visitante dentro del período permitido. <br>*Esperado:* Permanece almacenado. | Carrito expirado. <br>*Esperado:* Se elimina automáticamente. |
| **RF-CART-048-PE01** | Recuperación del carrito | Existe información persistida. <br>*Esperado:* Se restauran los productos almacenados. | No existe información previa. <br>*Esperado:* Se inicia un carrito vacío. |
| **RF-CART-049-PE01** | Migración de carrito | Usuario invitado inicia sesión con productos almacenados. <br>*Esperado:* Los productos se transfieren a la cuenta autenticada. | No existe carrito previo. <br>*Esperado:* No se realiza transferencia. |
| **RF-CART-050-PE01** | Limpieza de información obsoleta | Registros antiguos identificados. <br>*Esperado:* Se eliminan automáticamente. | No existen registros obsoletos. <br>*Esperado:* No se realiza ninguna acción. |

### B) Análisis de Valores Límite (AVL) - Persistencia y Comportamiento Interno

| Cod. Límite | Límite Evaluado | Caso Válido (Dentro de Rango) | Caso No Válido (Fuera de Rango) |
| :--- | :--- | :--- | :--- |
| **RF-CART-047-VL01** | Tiempo de expiración del carrito | Carrito dentro del tiempo permitido. <br>*Esperado:* Sigue disponible. | Carrito fuera del tiempo permitido. <br>*Esperado:* Es eliminado. |
| **RF-CART-050-VL01** | Antigüedad de registros | Registro dentro del período de conservación. <br>*Esperado:* Se mantiene. | Registro que supera el período permitido. <br>*Esperado:* Se elimina. |

---

## 📐 8. COMPONENTE: VALIDACIONES DE STOCK Y OPCIONES

### A) Partición de Equivalencia (PE) - Stock y Opciones

| Cod. Clase | Campo / Condición de Entrada | Clase Válida (Pistas de Éxito) | Clase No Válida (Pistas de Error / Bloqueo) |
| :--- | :--- | :--- | :--- |
| **RF-CART-051-PE01** | Stock del producto | Stock suficiente para la cantidad solicitada. <br>*Esperado:* El producto permanece disponible. | Stock insuficiente. <br>*Esperado:* Se marca como no disponible. |
| **RF-CART-052-PE01** | Stock de opciones | Inventario suficiente en las opciones seleccionadas. <br>*Esperado:* La opción permanece disponible. | Inventario insuficiente. <br>*Esperado:* La opción se marca como agotada. |
| **RF-CART-053-PE01** | Cantidad mínima por producto | Cantidad igual o superior al mínimo definido. <br>*Esperado:* El producto es válido. | Cantidad inferior al mínimo requerido. <br>*Esperado:* Se genera advertencia. |
| **RF-CART-054-PE01** | Estado del producto | Producto activo y disponible. <br>*Esperado:* Puede permanecer en el carrito. | Producto deshabilitado. <br>*Esperado:* Se considera inválido. |
| **RF-CART-055-PE01** | Existencia del producto | Producto existente en catálogo. <br>*Esperado:* Puede recuperarse normalmente. | Producto eliminado del catálogo. <br>*Esperado:* No puede recuperarse. |
| **RF-CART-056-PE01** | Disponibilidad final del producto | Producto activo y con stock suficiente. <br>*Esperado:* Se procesa normalmente. | Producto inactivo o sin stock. <br>*Esperado:* Se excluye o marca como inválido. |

### B) Análisis de Valores Límite (AVL) - Stock y Opciones

| Cod. Límite | Límite Evaluado | Caso Válido (Dentro de Rango) | Caso No Válido (Fuera de Rango) |
| :--- | :--- | :--- | :--- |
| **RF-CART-051-VL01** | Stock disponible | Cantidad solicitada exactamente igual al stock disponible. <br>*Esperado:* Producto disponible. | Cantidad solicitada superior al stock. <br>*Esperado:* Producto sin disponibilidad. |
| **RF-CART-052-VL01** | Inventario de opciones | Cantidad igual al inventario disponible de la opción. <br>*Esperado:* Opción válida. | Cantidad superior al inventario disponible. <br>*Esperado:* Opción agotada. |
| **RF-CART-053-VL01** | Cantidad mínima requerida | Cantidad exactamente igual al mínimo configurado. <br>*Esperado:* Producto válido. | Cantidad una unidad inferior al mínimo. <br>*Esperado:* Se genera advertencia. |
| **RF-CART-056-VL01** | Estado de disponibilidad | Producto con stock mínimo suficiente. <br>*Esperado:* Disponible. | Producto con stock insuficiente. <br>*Esperado:* No disponible. |

---
## 📐 9. COMPONENTE: API DEL CARRITO

### A) Partición de Equivalencia (PE) - API del Carrito

| Cod. Clase | Campo / Condición de Entrada | Clase Válida (Pistas de Éxito) | Clase No Válida (Pistas de Error / Bloqueo) |
| :--- | :--- | :--- | :--- |
| **RF-CART-057-PE01** | Solicitud de agregado múltiple | Productos válidos enviados mediante la API. <br>*Esperado:* Se procesan correctamente. | Solicitud mal formada o incompleta. <br>*Esperado:* Se devuelve error. |
| **RF-CART-058-PE01** | Product ID recibido | Product ID existente. <br>*Esperado:* Se identifica correctamente el producto. | Product ID inexistente. <br>*Esperado:* Se genera error. |
| **RF-CART-059-PE01** | Producto variante | Variante asociada correctamente al producto principal. <br>*Esperado:* Se obtiene el producto correspondiente. | Variante inválida o inexistente. <br>*Esperado:* Se produce error. |
| **RF-CART-060-PE01** | Combinación variante-opciones | Opciones compatibles con la variante seleccionada. <br>*Esperado:* Se procesan correctamente. | Opciones incompatibles. <br>*Esperado:* Se genera error. |
| **RF-CART-061-PE01** | Opciones enviadas por API | Todas las opciones pertenecen al producto. <br>*Esperado:* Validación satisfactoria. | Alguna opción no pertenece al producto. <br>*Esperado:* Se devuelve error de opción. |
| **RF-CART-062-PE01** | Validación por expresión regular | Valor recibido cumple la expresión regular. <br>*Esperado:* Se acepta la entrada. | Valor recibido fuera del patrón definido. <br>*Esperado:* Se rechaza la entrada. |
| **RF-CART-063-PE01** | Plan de suscripción | Identificador de suscripción válido. <br>*Esperado:* Se asocia correctamente al producto. | Suscripción inexistente o inválida. <br>*Esperado:* Se genera error. |
| **RF-CART-064-PE01** | Cantidad mínima requerida | Cantidad igual o superior al mínimo configurado. <br>*Esperado:* El producto es válido. | Cantidad inferior al mínimo permitido. <br>*Esperado:* Se genera advertencia. |
| **RF-CART-065-PE01** | Disponibilidad de stock | Stock suficiente para la cantidad solicitada. <br>*Esperado:* El producto es aceptado. | Stock insuficiente. <br>*Esperado:* Se devuelve error. |
| **RF-CART-066-PE01** | Resultado del procesamiento | Todas las validaciones son correctas. <br>*Esperado:* Los productos se agregan al carrito. | Alguna validación falla. <br>*Esperado:* No se agregan los productos afectados. |
| **RF-CART-067-PE01** | Respuesta de éxito | Operación completada correctamente. <br>*Esperado:* Se devuelve mensaje de éxito. | Operación fallida. <br>*Esperado:* No se devuelve mensaje de éxito. |
| **RF-CART-068-PE01** | Respuesta de error | Existen errores de validación. <br>*Esperado:* Se devuelve estructura detallada de errores. | No existen errores. <br>*Esperado:* No se genera respuesta de error. |
| **RF-CART-069-PE01** | Resultado global de la operación | Todos los productos son válidos. <br>*Esperado:* Respuesta general satisfactoria. | Existen productos inválidos. <br>*Esperado:* Respuesta general con errores. |
| **RF-CART-070-PE01** | Estado final del carrito | Productos procesados exitosamente. <br>*Esperado:* El carrito refleja los cambios realizados. | Ningún producto pudo procesarse. <br>*Esperado:* El carrito permanece sin cambios. |

### B) Análisis de Valores Límite (AVL) - API del Carrito

| Cod. Límite | Límite Evaluado | Caso Válido (Dentro de Rango) | Caso No Válido (Fuera de Rango) |
| :--- | :--- | :--- | :--- |
| **RF-CART-058-VL01** | Identificador del producto | Product ID correspondiente a un producto existente. <br>*Esperado:* Se procesa correctamente. | Product ID inexistente. <br>*Esperado:* Se devuelve error. |
| **RF-CART-061-VL01** | Número de opciones asociadas | Todas las opciones pertenecen al producto. <br>*Esperado:* Validación satisfactoria. | Al menos una opción no pertenece al producto. <br>*Esperado:* Error de validación. |
| **RF-CART-062-VL01** | Longitud o formato del valor recibido | Valor exactamente dentro del patrón permitido. <br>*Esperado:* Se acepta. | Valor fuera del patrón definido. <br>*Esperado:* Se rechaza. |
| **RF-CART-063-VL01** | Identificador de suscripción | Suscripción válida y existente. <br>*Esperado:* Se acepta. | Identificador inexistente o vacío. <br>*Esperado:* Se genera error. |
| **RF-CART-064-VL01** | Cantidad mínima requerida | Cantidad exactamente igual al mínimo configurado. <br>*Esperado:* Producto válido. | Cantidad una unidad inferior al mínimo. <br>*Esperado:* Se devuelve advertencia. |
| **RF-CART-065-VL01** | Stock disponible | Cantidad solicitada igual al stock disponible. <br>*Esperado:* El producto es aceptado. | Cantidad solicitada superior al stock disponible. <br>*Esperado:* Se devuelve error de stock. |
| **RF-CART-066-VL01** | Cantidad de productos válidos | Todos los productos cumplen las validaciones. <br>*Esperado:* Se agregan correctamente. | Existe al menos un producto inválido. <br>*Esperado:* Se informa el error correspondiente. |
| **RF-CART-070-VL01** | Estado final del carrito | Al menos un producto agregado exitosamente. <br>*Esperado:* El carrito es actualizado. | Ningún producto agregado. <br>*Esperado:* El carrito permanece sin modificaciones. |

---