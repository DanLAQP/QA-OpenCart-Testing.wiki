# Pruebas de Integración (QA OpenCart)

**Sistema Bajo Prueba (SUT):** OpenCart v.3.x / 4.x <br>
**Nivel de Prueba:** Pruebas de Integración (Integration Testing) <br>
**Fecha:** Junio 2026 <br>

---

> **Navegación Rápida:**
> - [1. Plan de Pruebas de Integración](./1-Plan-de-Pruebas-de-Integración)
> - [2. Diseño de Casos de Prueba](./2-diseño-de-casos-de-prueba)
> - [3. Informe de Resultados](./3-informe-de-resultados)

---

## 1. Plan de Pruebas de Integración

### 1.1. Alcance y Contexto
El enfoque validará la correcta comunicación e intercambio de datos entre la capa lógica (Controladores), la capa de abstracción de datos (Modelos) y la persistencia en la Base de Datos MySQL/MariaDB. Se evaluará cómo el sistema maneja inserciones, actualizaciones y lecturas compartidas entre los distintos módulos internos.

### 1.2. Riesgos y Mitigación

| N° | Riesgo Identificado | Mitigación |
| :--- | :--- | :--- |
| **1** | Diferencias de comportamiento entre ambiente local y producción. | Usar la misma versión del motor MySQL y documentar limitaciones. |
| **2** | Falta de datos de prueba en la base de datos vacía. | Crear scripts *seeders* para poblar la BD antes de ejecutar las pruebas. |
| **3** | Conflictos de llaves foráneas al eliminar registros. | Respetar el orden de eliminación en cascada durante la configuración del entorno. |

### 1.3. Matriz de Responsabilidades (RACI) //falta definir es un borrador

| Rol y Asignación | Planificación | Diseño de Casos | Entorno (BD) | Ejecución |
| :--- | :--- | :--- | :--- | :--- |
| **Test Lead** (Mariana) | Aprobador | Aprobador | Informado | Aprobador |
| **Test Architect** (Daniel) | Consultado | Consultado | Responsable | Informado |
| **Test Design** (Alexander) | Responsable | Responsable | Consultado | Informado |
| **Test Analyst** (Alvaro) | Consultado | Responsable | Consultado | Responsable |
| **Test Analyst** (Garlet) | Consultado | Responsable | Consultado | Responsable |
*(R=Responsable, A=Aprobador, C=Consultado, I=Informado)*

---

## 2. Diseño de Casos de Prueba
Especificación detallada de los escenarios de integración entre módulos y base de datos.

| ID Caso | Módulo | Descripción / Escenario | Entrada (Input) | Persistencia Esperada (BD) |
| :--- | :--- | :--- | :--- | :--- |
| **PI-001** | Autenticación | Registro de nuevo cliente e inserción en base de datos. | Datos válidos del formulario POST. | Registro creado en la tabla `oc_customer` con hash de clave. |
| **PI-002** | Inventario | Aprobación de orden y descuento de stock. | ID de Orden, Estado "Completado". | El campo `quantity` en la tabla `oc_product` disminuye en la cantidad comprada. |
| **PI-003** | Localización | Carga de tipo de cambio de moneda activa. | Selección de "USD" a "EUR". | El modelo extrae el valor `value` correcto de la tabla `oc_currency`. |

---

## 3. Informe de Resultados
Registro oficial de la ejecución de los casos de prueba de integración en el Sprint actual.

| ID Caso | Ejecutor | Fecha Ejecución | Estado | Observaciones Técnicas |
| :--- | :--- | :--- | :--- | :--- |
| PI-001 | Garlet | --/06/2026 | 🟢 **Exitoso** | ------------ |
| PI-002 | Alvaro | --/06/2026 | 🔴 **Fallido** | ------------ |
| PI-003 | Mariana | --/06/2026 | 🟡 **Pendiente** | -------------------- |