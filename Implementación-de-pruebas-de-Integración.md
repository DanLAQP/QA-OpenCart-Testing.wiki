```md
# 6. Implementación de Pruebas de Integración

**Sistema Bajo Prueba (SUT):** OpenCart 4.x  
**Nivel de Prueba:** Pruebas de Integración (Integration Testing)  
**Fecha de Ejecución:** Junio 2026

---

## 6.1. Introducción

Este documento describe la implementación y ejecución de las pruebas de integración definidas en el Plan de Pruebas. El objetivo principal fue validar la correcta interacción entre los distintos módulos de OpenCart, verificando el intercambio de información entre controladores, modelos y la base de datos, así como la integridad de los procesos que involucran múltiples componentes del sistema.

---

## 6.2. Entorno de Ejecución

Las pruebas fueron ejecutadas en un entorno controlado de desarrollo con las siguientes características:

| Componente | Versión |
|------------|----------|
| OpenCart | 4.x |
| PHP | 8.x |
| MySQL | 8.x |
| PHPUnit | 11.x |
| Git | Última versión estable |
| GitHub Actions | Configurado |
| Sistema Operativo | Windows/Linux |

Se utilizó una base de datos de pruebas independiente para garantizar la integridad de los datos y evitar impactos sobre entornos productivos.

---

## 6.3. Casos de Integración Implementados

Los siguientes escenarios fueron implementados y ejecutados para validar la comunicación entre módulos:

| ID | Escenario de Integración | Módulos Involucrados |
|----|--------------------------|----------------------|
| INT-01 | Registro de cliente y persistencia de datos | Clientes - Base de Datos |
| INT-02 | Inicio de sesión y recuperación de información | Autenticación - Base de Datos |
| INT-03 | Agregar productos al carrito | Catálogo - Carrito |
| INT-04 | Generación de una orden de compra | Carrito - Checkout - Ventas |
| INT-05 | Actualización automática de inventario | Ventas - Inventario |
| INT-06 | Aplicación de impuestos durante la compra | Localización - Checkout |

---

## 6.4. Procedimiento de Ejecución

Para cada caso de integración se siguió el siguiente flujo:

1. Configuración del entorno de pruebas.
2. Preparación de datos iniciales en la base de datos.
3. Ejecución del escenario mediante PHPUnit.
4. Validación de los resultados obtenidos.
5. Registro de incidencias detectadas.
6. Corrección y re-ejecución de pruebas cuando fue necesario.

Las pruebas fueron ejecutadas localmente y mediante los flujos automatizados configurados en GitHub Actions.

---

## 6.5. Resultados de Ejecución

### 6.5.1. Resumen General

| Métrica | Valor |
|----------|--------|
| Casos Planificados | XX |
| Casos Ejecutados | XX |
| Casos Aprobados | XX |
| Casos Fallidos | XX |
| Casos Bloqueados | XX |

### 6.5.2. Resultados por Caso

| ID | Resultado Esperado | Resultado Obtenido | Estado |
|----|-------------------|-------------------|--------|
| INT-01 | Cliente registrado correctamente | Conforme | ✅ Aprobado |
| INT-02 | Inicio de sesión exitoso | Conforme | ✅ Aprobado |
| INT-03 | Producto agregado al carrito | Conforme | ✅ Aprobado |
| INT-04 | Orden creada correctamente | Conforme | ✅ Aprobado |
| INT-05 | Inventario actualizado | Conforme | ✅ Aprobado |
| INT-06 | Impuestos calculados correctamente | Conforme | ✅ Aprobado |

---

## 6.6. Defectos Encontrados

Durante la ejecución de las pruebas de integración se registraron las siguientes incidencias:

| ID | Descripción | Severidad | Estado |
|----|-------------|-----------|--------|
| BUG-01 | Describir defecto encontrado | Media | Corregido |
| BUG-02 | Describir defecto encontrado | Baja | Corregido |

Los defectos fueron documentados mediante GitHub Issues y posteriormente corregidos por el equipo de desarrollo.

---

## 6.7. Evidencias de Ejecución

### Evidencia 1: Ejecución de PHPUnit

![Ejecución PHPUnit](./evidencias/phpunit-execution.png)

### Evidencia 2: Ejecución en GitHub Actions

![GitHub Actions](./evidencias/github-actions.png)

### Evidencia 3: Verificación en Base de Datos

![Base de Datos](./evidencias/database-validation.png)

### Evidencia 4: Registro de Defectos

![GitHub Issues](./evidencias/github-issues.png)

---

## 6.8. Re-testing y Regresión

Después de corregir los defectos identificados, se ejecutaron nuevamente los casos afectados para confirmar la solución de los problemas reportados.

Asimismo, se ejecutó una suite de regresión con el objetivo de verificar que las correcciones implementadas no introdujeran nuevos defectos en otros módulos relacionados.

---

## 6.9. Conclusiones

La implementación de las pruebas de integración permitió validar satisfactoriamente la comunicación entre los principales módulos de OpenCart. Los resultados obtenidos evidencian que los procesos críticos mantienen la consistencia de los datos y funcionan de acuerdo con los requisitos establecidos.

Las incidencias identificadas fueron corregidas y verificadas mediante actividades de re-testing, obteniendo un nivel adecuado de estabilidad para continuar con las siguientes etapas del proceso de aseguramiento de calidad.
```
