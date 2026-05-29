## Objetivo

Definir los casos de prueba unitarios para los módulos críticos de OpenCart utilizando técnicas de diseño de pruebas que permitan maximizar la cobertura y detectar defectos de manera eficiente.

---

## Técnicas Utilizadas

### Partición de Equivalencia

Permite dividir los datos de entrada en clases válidas e inválidas para reducir el número de pruebas sin perder cobertura funcional.

### Análisis de Valores Límite (AVL)

Permite evaluar el comportamiento del sistema en los límites mínimo y máximo aceptados por cada entrada.

---

# 🔐 Módulo: Login y Registro

## Caso 01 — Inicio de Sesión Válido

**Técnica:** Partición de Equivalencia (Clase Válida)

| Campo | Valor |
|---|---|
| Entrada | Usuario registrado y contraseña correcta |
| Resultado esperado | Inicio de sesión exitoso |
| Estado | ⏳ Pendiente |

---

## Caso 02 — Contraseña Incorrecta

**Técnica:** Partición de Equivalencia (Clase Inválida)

| Campo | Valor |
|---|---|
| Entrada | Usuario válido y contraseña incorrecta |
| Resultado esperado | Mensaje de error |
| Estado | ⏳ Pendiente |

---

## Caso 03 — Contraseña Menor al Límite

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Contraseña de 7 caracteres |
| Resultado esperado | Error de validación |
| Estado | ⏳ Pendiente |

---

## Caso 04 — Contraseña en el Límite Mínimo

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Contraseña de 8 caracteres |
| Resultado esperado | Registro exitoso |
| Estado | ⏳ Pendiente |

---

# 🛒 Módulo: Carrito de Compras

## Caso 05 — Agregar Producto Disponible

**Técnica:** Partición de Equivalencia (Clase Válida)

| Campo | Valor |
|---|---|
| Entrada | Producto con stock disponible |
| Resultado esperado | Producto agregado correctamente |
| Estado | ⏳ Pendiente |

---

## Caso 06 — Agregar Producto Sin Stock

**Técnica:** Partición de Equivalencia (Clase Inválida)

| Campo | Valor |
|---|---|
| Entrada | Producto agotado |
| Resultado esperado | Mensaje de stock insuficiente |
| Estado | ⏳ Pendiente |

---

## Caso 07 — Cantidad Mínima Permitida

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Cantidad = 1 |
| Resultado esperado | Producto agregado correctamente |
| Estado | ⏳ Pendiente |

---

## Caso 08 — Cantidad Inválida

**Técnica:** Análisis de Valores Límite

| Campo | Valor |
|---|---|
| Entrada | Cantidad = 0 |
| Resultado esperado | Mensaje de error |
| Estado | ⏳ Pendiente |

---

## Resumen de Cobertura

| Módulo | Partición de Equivalencia | Valores Límite |
|---------|---------|---------|
| Login y Registro | ⏳ | ⏳ |
| Carrito de Compras | ⏳ | ⏳ |
| Checkout / Pago | ⏳ | ⏳ |
| Catálogo y Búsqueda | ⏳ | ⏳ |
| Gestión de Inventario | ⏳ | ⏳ |
| Sistema de Reseñas | ⏳ | ⏳ |
