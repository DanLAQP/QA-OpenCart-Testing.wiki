<html>
<body>
<!--StartFragment--><html><head></head><body><h1><img src="https://www.opencart.com/application/view/image/icon/opencart-logo.png" alt="Logo"></h1><h1>Plan de Pruebas Unitarias - OpenCart</h1><p><img src="https://img.shields.io/badge/PHP-8.2-blue" alt="PHP"><br><img src="https://img.shields.io/badge/Test-PHPUnit-green" alt="PHPUnit"><br><img src="https://img.shields.io/badge/Estado-En%20Proceso-yellow" alt="Estado"><br><img src="https://img.shields.io/badge/QA-Testing-orange" alt="QA"></p><hr><h1>Índice</h1><ul><li><p><a href="https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#1-plan-de-pruebas-unitarias">1. Plan de Pruebas Unitarias</a></p><ul><li><p><a href="https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#11-objetivo">1.1 Objetivo</a></p></li><li><p><a href="https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#12-alcance">1.2 Alcance</a></p></li><li><p><a href="https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#13-herramientas-y-entorno">1.3 Herramientas y Entorno</a></p></li><li><p><a href="https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#14-estrategia-de-pruebas">1.4 Estrategia de Pruebas</a></p></li><li><p><a href="https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#15-cobertura-esperada">1.5 Cobertura Esperada</a></p></li><li><p><a href="https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#16-estructura-del-proyecto">1.6 Estructura del Proyecto</a></p></li><li><p><a href="https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#17-casos-de-prueba">1.7 Casos de Prueba</a></p></li><li><p><a href="https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#18-asignaci%C3%B3n-del-equipo">1.8 Asignación del Equipo</a></p></li><li><p><a href="https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#19-flujo-de-trabajo-en-github">1.9 Flujo de Trabajo en GitHub</a></p></li><li><p><a href="https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#110-criterios-de-%C3%A9xito">1.10 Criterios de Éxito</a></p></li></ul></li></ul><hr><h1>1. Plan de Pruebas Unitarias</h1><h2>1.1. Objetivo</h2><p>Asegurar la calidad y el correcto funcionamiento de los componentes individuales de OpenCart mediante pruebas automatizadas unitarias.</p><p>Se verificará el comportamiento funcional de métodos y componentes críticos del sistema validando:</p><ul><li><p>Entradas válidas</p></li><li><p>Entradas inválidas</p></li><li><p>Casos límite</p></li><li><p>Manejo de excepciones</p></li><li><p>Integridad de resultados esperados</p></li></ul><p>El objetivo principal es detectar errores tempranos en la lógica del sistema y garantizar estabilidad durante futuras modificaciones del código.</p><hr><h2>1.2. Alcance</h2><p>El presente plan cubrirá exclusivamente pruebas unitarias orientadas a la capa lógica del sistema (Modelos y Controladores) de los siguientes módulos críticos de OpenCart:</p><h3>Módulos incluidos</h3><ol><li><p><strong>Login y Registro</strong></p><ul><li><p>Validación de credenciales</p></li><li><p>Sesiones de usuario</p></li><li><p>Validación de contraseñas</p></li><li><p>Recuperación de acceso</p></li></ul></li><li><p><strong>Carrito de Compras</strong></p><ul><li><p>Agregar productos</p></li><li><p>Eliminar productos</p></li><li><p>Actualización de cantidades</p></li><li><p>Cálculo de subtotales e impuestos</p></li></ul></li><li><p><strong>Checkout / Pago</strong></p><ul><li><p>Validación de datos de facturación</p></li><li><p>Procesamiento de órdenes</p></li><li><p>Métodos de envío</p></li><li><p>Confirmación de compra</p></li></ul></li><li><p><strong>Catálogo y Búsqueda</strong></p><ul><li><p>Filtros de productos</p></li><li><p>Paginación</p></li><li><p>Búsqueda por palabras clave</p></li><li><p>Descuentos y promociones</p></li></ul></li><li><p><strong>Gestión de Inventario</strong></p><ul><li><p>Actualización de stock</p></li><li><p>Validación de disponibilidad</p></li><li><p>Control de inventario tras compra</p></li></ul></li><li><p><strong>Sistema de Reseñas</strong></p><ul><li><p>Validación de comentarios</p></li><li><p>Longitud mínima y máxima</p></li><li><p>Puntuación de productos</p></li></ul></li></ol><h3>Exclusiones</h3><p>No se incluirán:</p><ul><li><p>Pruebas de interfaz gráfica (UI Testing)</p></li><li><p>Pruebas de integración</p></li><li><p>Pruebas de rendimiento</p></li><li><p>Pruebas de seguridad</p></li><li><p>Pruebas end-to-end</p></li></ul><hr><h2>1.3. Herramientas y Entorno</h2>
Herramienta | Propósito
-- | --
PHPUnit | Framework principal de pruebas unitarias
GitHub | Control de versiones
GitHub Projects | Gestión de tareas y tablero Kanban
GitHub Wiki | Documentación del proyecto
PHP 8.x | Entorno de ejecución
Composer | Gestión de dependencias

<hr><h1>Observaciones Finales</h1><p>El presente documento podrá actualizarse conforme avance el desarrollo de pruebas y se identifiquen nuevos requerimientos o mejoras en el proceso de aseguramiento de calidad.</p></body></html><!--EndFragment-->
</body>
</html># ![Logo](https://www.opencart.com/application/view/image/icon/opencart-logo.png)

# Plan de Pruebas Unitarias - OpenCart

![PHP](https://img.shields.io/badge/PHP-8.2-blue)
![PHPUnit](https://img.shields.io/badge/Test-PHPUnit-green)
![Estado](https://img.shields.io/badge/Estado-En%20Proceso-yellow)
![QA](https://img.shields.io/badge/QA-Testing-orange)

---

# Índice

* [[1. Plan de Pruebas Unitarias](https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#1-plan-de-pruebas-unitarias)](#1-plan-de-pruebas-unitarias)

  * [[1.1 Objetivo](https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#11-objetivo)](#11-objetivo)
  * [[1.2 Alcance](https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#12-alcance)](#12-alcance)
  * [[1.3 Herramientas y Entorno](https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#13-herramientas-y-entorno)](#13-herramientas-y-entorno)
  * [[1.4 Estrategia de Pruebas](https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#14-estrategia-de-pruebas)](#14-estrategia-de-pruebas)
  * [[1.5 Cobertura Esperada](https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#15-cobertura-esperada)](#15-cobertura-esperada)
  * [[1.6 Estructura del Proyecto](https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#16-estructura-del-proyecto)](#16-estructura-del-proyecto)
  * [[1.7 Casos de Prueba](https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#17-casos-de-prueba)](#17-casos-de-prueba)
  * [[1.8 Asignación del Equipo](https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#18-asignaci%C3%B3n-del-equipo)](#18-asignación-del-equipo)
  * [[1.9 Flujo de Trabajo en GitHub](https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#19-flujo-de-trabajo-en-github)](#19-flujo-de-trabajo-en-github)
  * [[1.10 Criterios de Éxito](https://chatgpt.com/c/6a18dc1a-4d10-8329-b643-d84ba938bb68#110-criterios-de-%C3%A9xito)](#110-criterios-de-éxito)

---

# 1. Plan de Pruebas Unitarias

## 1.1. Objetivo

Asegurar la calidad y el correcto funcionamiento de los componentes individuales de OpenCart mediante pruebas automatizadas unitarias.

Se verificará el comportamiento funcional de métodos y componentes críticos del sistema validando:

* Entradas válidas
* Entradas inválidas
* Casos límite
* Manejo de excepciones
* Integridad de resultados esperados

El objetivo principal es detectar errores tempranos en la lógica del sistema y garantizar estabilidad durante futuras modificaciones del código.

---

## 1.2. Alcance

El presente plan cubrirá exclusivamente pruebas unitarias orientadas a la capa lógica del sistema (Modelos y Controladores) de los siguientes módulos críticos de OpenCart:

### Módulos incluidos

1. **Login y Registro**

   * Validación de credenciales
   * Sesiones de usuario
   * Validación de contraseñas
   * Recuperación de acceso

2. **Carrito de Compras**

   * Agregar productos
   * Eliminar productos
   * Actualización de cantidades
   * Cálculo de subtotales e impuestos

3. **Checkout / Pago**

   * Validación de datos de facturación
   * Procesamiento de órdenes
   * Métodos de envío
   * Confirmación de compra

4. **Catálogo y Búsqueda**

   * Filtros de productos
   * Paginación
   * Búsqueda por palabras clave
   * Descuentos y promociones

5. **Gestión de Inventario**

   * Actualización de stock
   * Validación de disponibilidad
   * Control de inventario tras compra

6. **Sistema de Reseñas**

   * Validación de comentarios
   * Longitud mínima y máxima
   * Puntuación de productos

### Exclusiones

No se incluirán:

* Pruebas de interfaz gráfica (UI Testing)
* Pruebas de integración
* Pruebas de rendimiento
* Pruebas de seguridad
* Pruebas end-to-end

---

## 1.3. Herramientas y Entorno

| Herramienta     | Propósito                                |
| --------------- | ---------------------------------------- |
| PHPUnit         | Framework principal de pruebas unitarias |
| GitHub          | Control de versiones                     |
| GitHub Projects | Gestión de tareas y tablero Kanban       |
| GitHub Wiki     | Documentación del proyecto               |
| PHP 8.x         | Entorno de ejecución                     |
| Composer        | Gestión de dependencias                  |

### Entorno de desarrollo

* Sistema Operativo: Windows / Linux
* Servidor local: XAMPP / Laragon
* Base de datos: MySQL
* IDE recomendado: Visual Studio Code

---

## 1.4. Estrategia de Pruebas

Las pruebas unitarias seguirán el patrón:

# Arrange – Act – Assert (AAA)

### 1. Arrange

Preparación de datos, objetos y dependencias necesarias para la prueba.

### 2. Act

Ejecución del método o función a evaluar.

### 3. Assert

Validación de los resultados esperados.

---

### Estrategia técnica

Las pruebas deberán:

* Ser independientes entre sí
* Ejecutarse automáticamente
* Evitar dependencias externas innecesarias
* Cubrir escenarios positivos y negativos
* Utilizar mocks cuando sea necesario

---

### Tipos de validación

Se probarán:

* Valores esperados
* Manejo de errores
* Validaciones de entrada
* Excepciones
* Casos extremos

---

## 1.5. Cobertura Esperada

Se establece como meta mínima de cobertura:

| Componente         | Cobertura Esperada |
| ------------------ | ------------------ |
| Modelos            | 80%                |
| Controladores      | 70%                |
| Funciones críticas | 90%                |

La cobertura será evaluada utilizando las herramientas de PHPUnit.

---

## 1.6. Estructura del Proyecto

```plaintext
/tests
│
├── LoginTest.php
├── CartTest.php
├── CheckoutTest.php
├── CatalogTest.php
├── InventoryTest.php
└── ReviewTest.php
```

### Convenciones

* Cada archivo de prueba deberá finalizar con `Test.php`
* Cada método de prueba comenzará con `test`
* Los nombres deberán describir claramente el comportamiento probado

Ejemplo:

```php
public function testUserCanLoginSuccessfully()
{
    // código de prueba
}
```

---

## 1.7. Casos de Prueba

### Caso de Prueba 1 – Login Correcto

| Campo              | Descripción                  |
| ------------------ | ---------------------------- |
| ID                 | CP-LOGIN-001                 |
| Módulo             | Login                        |
| Entrada            | Usuario y contraseña válidos |
| Resultado Esperado | Inicio de sesión exitoso     |
| Estado             | Pendiente                    |

---

### Caso de Prueba 2 – Contraseña Incorrecta

| Campo              | Descripción           |
| ------------------ | --------------------- |
| ID                 | CP-LOGIN-002          |
| Módulo             | Login                 |
| Entrada            | Contraseña incorrecta |
| Resultado Esperado | Mensaje de error      |
| Estado             | Pendiente             |

---

### Caso de Prueba 3 – Agregar Producto al Carrito

| Campo              | Descripción                     |
| ------------------ | ------------------------------- |
| ID                 | CP-CART-001                     |
| Módulo             | Carrito                         |
| Entrada            | Producto válido                 |
| Resultado Esperado | Producto agregado correctamente |
| Estado             | Pendiente                       |

---

### Caso de Prueba 4 – Actualización de Inventario

| Campo              | Descripción                  |
| ------------------ | ---------------------------- |
| ID                 | CP-INV-001                   |
| Módulo             | Inventario                   |
| Entrada            | Compra realizada             |
| Resultado Esperado | Reducción correcta del stock |
| Estado             | Pendiente                    |

---

## 1.8. Asignación del Equipo

| Módulo Asignado          | Responsable            | Estado      |
| ------------------------ | ---------------------- | ----------- |
| 1. Login y Registro      | Mariana                | ⏳ Pendiente |
| 2. Carrito de Compras    | Alvaro                 | ⏳ Pendiente |
| 3. Checkout / Pago       | Garlet                 | ⏳ Pendiente |
| 4. Catálogo y Búsqueda   | Alexander              | ⏳ Pendiente |
| 5. Gestión de Inventario | Aguero                 | ⏳ Pendiente |
| 6. Sistema de Reseñas    | Integrante por definir | ⏳ Pendiente |

---

## 1.9. Flujo de Trabajo en GitHub

El flujo de trabajo seguirá el siguiente proceso:

1. Crear una Issue para cada módulo.
2. Asignar responsable.
3. Crear rama de desarrollo.
4. Implementar pruebas unitarias.
5. Ejecutar PHPUnit.
6. Subir cambios mediante Pull Request.
7. Revisar y aprobar código.
8. Cerrar Issue correspondiente.

---

### Convención de ramas

```plaintext
feature/testing-login
feature/testing-cart
feature/testing-checkout
```

---

### Convención de commits

```bash
git commit -m "test: add unit tests for login module"
```

---

## 1.10. Criterios de Éxito

Una prueba unitaria se considerará finalizada cuando:

* Cubra rutas de éxito y error
* PHPUnit retorne estado aprobado
* El código pase revisión del equipo
* Exista evidencia de ejecución
* La Issue correspondiente sea cerrada
* El Pull Request haya sido aprobado

---

# Evidencias y Recursos

## Repositorio

```plaintext
https://github.com/opencart/opencart
```

## Documentación PHPUnit

```plaintext
https://phpunit.de/documentation.html
```

## GitHub Project

```plaintext
Agregar enlace del tablero Kanban aquí
```

---

# Estado General del Proyecto

| Módulo                | Avance |
| --------------------- | ------ |
| Login y Registro      | 0%     |
| Carrito de Compras    | 0%     |
| Checkout / Pago       | 0%     |
| Catálogo y Búsqueda   | 0%     |
| Gestión de Inventario | 0%     |
| Sistema de Reseñas    | 0%     |

---

# Observaciones Finales

El presente documento podrá actualizarse conforme avance el desarrollo de pruebas y se identifiquen nuevos requerimientos o mejoras en el proceso de aseguramiento de calidad.