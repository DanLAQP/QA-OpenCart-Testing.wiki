## 3.1 Objetivo

Definir los casos de prueba unitarios para los módulos críticos de OpenCart utilizando **Partición de Equivalencia** y **Análisis de Valores Límite (AVL)**.

---

## 3.2 Técnicas Utilizadas

### Partición de Equivalencia

Divide los datos de entrada en clases válidas e inválidas.

### Análisis de Valores Límite (AVL)

Evalúa el comportamiento del sistema en los límites mínimos y máximos permitidos.

---
## 3.3 Modulos
## Módulo: Login y Registro

### Caso 01 — Inicio de Sesión Válido

**Técnica:** Partición de Equivalencia

| Campo | Valor |
|---|---|
| Entrada | Usuario registrado y contraseña correcta |
| Resultado esperado | Inicio de sesión exitoso |
| Responsable | Mariana |
| Estado | ⏳ Pendiente |

---

### Caso 02 — Contraseña Incorrecta

**Técnica:** Partición de Equivalencia

| Campo | Valor |
|---|---|
| Entrada | Usuario válido y contraseña incorrecta |
| Resultado esperado | Mensaje de error |
| Responsable | Mariana |
| Estado | ⏳ Pendiente |

---

### Caso 03 — Contraseña Menor al Límite

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Contraseña de 7 caracteres |
| Resultado esperado | Error de validación |
| Responsable | Mariana |
| Estado | ⏳ Pendiente |

---

### Caso 04 — Contraseña en el Límite Mínimo

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Contraseña de 8 caracteres |
| Resultado esperado | Registro exitoso |
| Responsable | Mariana |
| Estado | ⏳ Pendiente |

---

## 🛒 Módulo: Carrito de Compras

### Caso 05 — Agregar Producto Disponible

**Técnica:** Partición de Equivalencia

| Campo | Valor |
|---|---|
| Entrada | Producto con stock disponible |
| Resultado esperado | Producto agregado correctamente |
| Responsable | Alvaro |
| Estado | ⏳ Pendiente |

---

### Caso 06 — Agregar Producto Sin Stock

**Técnica:** Partición de Equivalencia

| Campo | Valor |
|---|---|
| Entrada | Producto agotado |
| Resultado esperado | Mensaje de stock insuficiente |
| Responsable | Alvaro |
| Estado | ⏳ Pendiente |

---

### Caso 07 — Cantidad Mínima Permitida

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Cantidad = 1 |
| Resultado esperado | Producto agregado correctamente |
| Responsable | Alvaro |
| Estado | ⏳ Pendiente |

---

### Caso 08 — Cantidad Inválida

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Cantidad = 0 |
| Resultado esperado | Mensaje de error |
| Responsable | Alvaro |
| Estado | ⏳ Pendiente |

---

## 💳 Módulo: Checkout / Pago

### Caso 09 — Checkout con Datos Válidos

**Técnica:** Partición de Equivalencia

| Campo | Valor |
|---|---|
| Entrada | Datos válidos de cliente, dirección y método de pago |
| Resultado esperado | Pedido procesado correctamente |
| Responsable | Garlet |
| Estado | ⏳ Pendiente |

---

### Caso 10 — Checkout con Datos de Facturación Incompletos

**Técnica:** Partición de Equivalencia

| Campo | Valor |
|---|---|
| Entrada | Dirección o datos de facturación incompletos |
| Resultado esperado | Mensaje de validación |
| Responsable | Garlet |
| Estado | ⏳ Pendiente |

---

### Caso 11 — Monto Total en Límite Mínimo

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Total de compra = 0 |
| Resultado esperado | No se permite procesar el pago |
| Responsable | Garlet |
| Estado | ⏳ Pendiente |

---

### Caso 12 — Monto Total Mayor a Cero

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Total de compra = 0.01 |
| Resultado esperado | Se permite continuar con el pago |
| Responsable | Garlet |
| Estado | ⏳ Pendiente |

---

## 🔎 Módulo: Catálogo y Búsqueda

### Caso 13 — Búsqueda con Producto Existente

**Técnica:** Partición de Equivalencia

| Campo | Valor |
|---|---|
| Entrada | Nombre de producto existente |
| Resultado esperado | Se muestran productos relacionados |
| Responsable | Alexander |
| Estado | ⏳ Pendiente |

---

### Caso 14 — Búsqueda sin Resultados

**Técnica:** Partición de Equivalencia

| Campo | Valor |
|---|---|
| Entrada | Nombre de producto inexistente |
| Resultado esperado | Mensaje indicando que no hay resultados |
| Responsable | Alexander |
| Estado | ⏳ Pendiente |

---

### Caso 15 — Página Mínima de Paginación

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Página = 1 |
| Resultado esperado | Se muestra la primera página de resultados |
| Responsable | Alexander |
| Estado | ⏳ Pendiente |

---

### Caso 16 — Página Inválida de Paginación

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Página = 0 |
| Resultado esperado | Se redirige o muestra error controlado |
| Responsable | Alexander |
| Estado | ⏳ Pendiente |

---

## 📦 Módulo: Gestión de Inventario

### Caso 17 — Descontar Stock con Compra Válida

**Técnica:** Partición de Equivalencia

| Campo | Valor |
|---|---|
| Entrada | Compra confirmada de producto con stock |
| Resultado esperado | Stock actualizado correctamente |
| Responsable | Aguero |
| Estado | ⏳ Pendiente |

---

### Caso 18 — Compra con Stock Insuficiente

**Técnica:** Partición de Equivalencia

| Campo | Valor |
|---|---|
| Entrada | Cantidad solicitada mayor al stock disponible |
| Resultado esperado | Mensaje de stock insuficiente |
| Responsable | Aguero |
| Estado | ⏳ Pendiente |

---

### Caso 19 — Stock en Límite Mínimo

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Stock = 1 y cantidad comprada = 1 |
| Resultado esperado | Stock actualizado a 0 |
| Responsable | Aguero |
| Estado | ⏳ Pendiente |

---

### Caso 20 — Stock Cero

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Stock = 0 |
| Resultado esperado | No permite realizar la compra |
| Responsable | Aguero |
| Estado | ⏳ Pendiente |

---

## ⭐ Módulo: Sistema de Reseñas

### Caso 21 — Reseña Válida

**Técnica:** Partición de Equivalencia

| Campo | Valor |
|---|---|
| Entrada | Comentario válido y puntuación entre 1 y 5 |
| Resultado esperado | Reseña registrada correctamente |
| Responsable | Por asignar |
| Estado | ⏳ Pendiente |

---

### Caso 22 — Reseña con Comentario Vacío

**Técnica:** Partición de Equivalencia

| Campo | Valor |
|---|---|
| Entrada | Comentario vacío |
| Resultado esperado | Mensaje de validación |
| Responsable | Por asignar |
| Estado | ⏳ Pendiente |

---

### Caso 23 — Puntuación Mínima

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Puntuación = 1 |
| Resultado esperado | Reseña aceptada |
| Responsable | Por asignar |
| Estado | ⏳ Pendiente |

---

### Caso 24 — Puntuación Fuera del Límite

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Puntuación = 6 |
| Resultado esperado | Mensaje de error |
| Responsable | Por asignar |
| Estado | ⏳ Pendiente |

---

## 📊 Resumen de Cobertura

| Nº | Módulo | Responsable | Partición de Equivalencia | AVL | Estado |
|---|---|---|---|---|---|
| 1 | Login y Registro | Mariana | ✅ | ✅ | ⏳ Pendiente |
| 2 | Carrito de Compras | Alvaro | ✅ | ✅ | ⏳ Pendiente |
| 3 | Checkout / Pago | Garlet | ✅ | ✅ | ⏳ Pendiente |
| 4 | Catálogo y Búsqueda | Alexander | ✅ | ✅ | ⏳ Pendiente |
| 5 | Gestión de Inventario | Aguero | ✅ | ✅ | ⏳ Pendiente |
| 6 | Sistema de Reseñas | Por asignar | ✅ | ✅ | ⏳ Pendiente |