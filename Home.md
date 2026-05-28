![Logo](https://www.opencart.com/application/view/image/icon/opencart-logo.png)

# 1. Plan de Pruebas Unitarias 

## 1.1. Objetivo
Asegurar la calidad y el correcto funcionamiento a nivel de código de los componentes individuales de OpenCart. Se validará que las funciones y métodos de los módulos seleccionados retornen los valores esperados ante diferentes escenarios (datos válidos, inválidos y casos extremos).

## 1.2. Alcance (Scope)
El plan cubrirá exclusivamente la capa lógica (controladores y modelos) de los siguientes 6 módulos críticos del sistema:
1. **Login y Registro** (Autenticación, validación de contraseñas, sesiones).
2. **Carrito de Compras** (Cálculo de subtotales, impuestos, agregar/eliminar items).
3. **Checkout / Pago** (Procesamiento de datos de facturación y envío).
4. **Catálogo y Búsqueda** (Filtros de productos, paginación, cálculo de precios con descuento).
5. **Gestión de Inventario** (Actualización de stock tras una compra).
6. **Sistema de Reseñas** (Validación de longitud de comentarios y puntuación).

## 1.3. Herramientas y Entorno
* **Framework de Pruebas:** PHPUnit (Estándar para proyectos en PHP como OpenCart).
* **Gestión de Tareas:** GitHub Projects (Tablero Kanban del repositorio).
* **Control de Versiones:** Repositorio en GitHub.

## 1.4. Asignación del Equipo
Para garantizar la participación equitativa, cada integrante será responsable de redactar, codificar y ejecutar las pruebas unitarias de un módulo específico:

| Módulo Asignado | Responsable | Estado |
| :--- | :--- | :--- |
| 1. Login y Registro | Mariana  | ⏳ Pendiente |
| 2. Carrito de Compras | Alvaro | ⏳ Pendiente |
| 3. Checkout / Pago | Garlet | ⏳ Pendiente |
| 4. Catálogo y Búsqueda | Alexander | ⏳ Pendiente |
| 5. Gestión de Inventario | Aguero | ⏳ Pendiente |
| 6. Sistema de Reseñas | - | ⏳ Pendiente |

## 1.5. Criterios de Éxito
Una prueba unitaria se considerará finalizada cuando:
- El código de la prueba cubra rutas de éxito y rutas de error.
- La ejecución en PHPUnit retorne un estado verde (Aprobado).
- Esté registrada como una *Issue* cerrada en el *GitHub Project*.