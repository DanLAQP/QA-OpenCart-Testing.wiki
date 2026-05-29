![Logo](https://www.opencart.com/application/view/image/icon/opencart-logo.png)

---

## 1. Plan de Pruebas Unitarias

### 1.1 Objetivo

Garantizar la calidad, estabilidad y correcto funcionamiento de los componentes internos de OpenCart mediante la ejecución de pruebas unitarias sobre módulos críticos del sistema.

Las pruebas verificarán que los métodos, funciones y procesos lógicos respondan correctamente ante:

- Datos válidos
- Datos inválidos
- Casos límite (*edge cases*)
- Errores de validación
- Escenarios excepcionales

---

### 1.2 Alcance

El plan cubrirá exclusivamente la capa lógica de negocio, principalmente **modelos y controladores**, de los siguientes módulos críticos de OpenCart:

| Nº | Módulo | Funcionalidades evaluadas |
|---|---|---|
| 1 | Login y Registro | Autenticación, validación de contraseñas y sesiones |
| 2 | Carrito de Compras | Subtotales, impuestos, agregar y eliminar productos |
| 3 | Checkout / Pago | Procesamiento de datos de facturación y envío |
| 4 | Catálogo y Búsqueda | Filtros, paginación y descuentos |
| 5 | Gestión de Inventario | Actualización y control de stock |
| 6 | Sistema de Reseñas | Validación de comentarios y puntuaciones |

---

### 1.3 Herramientas y Entorno

| Herramienta | Uso |
|---|---|
| PHPUnit | Framework para pruebas unitarias en PHP |
| GitHub Projects | Gestión de tareas mediante tablero Kanban |
| GitHub | Control de versiones, ramas, commits y Pull Requests |
| PHP | Entorno principal de desarrollo |
| MySQL | Base de datos del sistema |

---

### 1.4 Asignación del Equipo

Cada integrante será responsable de diseñar, implementar, ejecutar y documentar las pruebas unitarias del módulo asignado.

| Nº | Módulo asignado | Responsable | Estado |
|---|---|---|---|
| 1 | Login y Registro | Mariana | ⏳ Pendiente |
| 2 | Carrito de Compras | Alvaro | ⏳ Pendiente |
| 3 | Checkout / Pago | Garlet | ⏳ Pendiente |
| 4 | Catálogo y Búsqueda | Alexander | ⏳ Pendiente |
| 5 | Gestión de Inventario | Aguero | ⏳ Pendiente |
| 6 | Sistema de Reseñas | Por asignar | ⏳ Pendiente |

---

### 1.5 Criterios de Éxito

Una prueba unitaria será considerada finalizada cuando cumpla con los siguientes criterios:

- El código de prueba cubre rutas exitosas y rutas de error.
- Se validan entradas válidas, inválidas y casos límite.
- La ejecución en PHPUnit retorna estado aprobado.
- La tarea está registrada como *Issue* en GitHub.
- La *Issue* correspondiente se encuentra cerrada.
- El código fue revisado mediante *Pull Request*.

---

### 1.6 Flujo de Trabajo

1. Definir el caso de prueba.
2. Crear la *Issue* correspondiente en GitHub.
3. Implementar la prueba unitaria.
4. Ejecutar PHPUnit.
5. Corregir errores si la prueba falla.
6. Registrar evidencia del resultado.
7. Cerrar la *Issue* en GitHub Projects.

---

### 1.7 Estrategia de Cobertura

| Tipo de cobertura | Objetivo |
|---|---|
| Cobertura funcional | Validar el comportamiento esperado del módulo |
| Cobertura de errores | Verificar respuestas ante datos incorrectos |
| Cobertura de datos | Evaluar entradas válidas e inválidas |
| Cobertura de límites | Probar casos extremos |
| Cobertura de regresión | Evitar que cambios futuros rompan funcionalidades existentes |

---

### 1.8 Resultados Esperados

Al finalizar el proceso de pruebas unitarias se espera:

- Reducir errores en producción.
- Mejorar la estabilidad del sistema.
- Aumentar la confiabilidad de los módulos críticos.
- Facilitar futuras integraciones.
- Mantener una base de código más robusta y mantenible.

---

### 1.9 Estado General del Proyecto

| Fase | Estado |
|---|---|
| Planeación | ✅ Completado |
| Diseño de casos de prueba | ⏳ En progreso |
| Implementación de pruebas | ⏳ Pendiente |
| Ejecución de pruebas | ⏳ Pendiente |
| Validación final | ⏳ Pendiente |

---

### 1.10 Referencias

- [OpenCart Official Website](https://www.opencart.com/)
- [Repositorio OpenCart en GitHub](https://github.com/opencart/opencart)
- [PHPUnit Documentation](https://phpunit.de/documentation.html)
- [GitHub Projects Documentation](https://docs.github.com/en/issues/planning-and-tracking-with-projects)

---

© 2026 — Proyecto de Calidad de Software sobre OpenCart.