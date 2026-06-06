# Documento de Plan de Pruebas: Integración

**Sistema Bajo Prueba (SUT):** OpenCart v.3.x / 4.x <br>
**Nivel de Prueba:** Pruebas de Integración (Integration Testing) <br>
**Fecha:** Junio 2026 <br>

---

## 1. Introducción

### 1.1. Alcance
Este plan proporciona el marco necesario para planificar, gestionar y ejecutar las pruebas de integración del ecosistema OpenCart. El enfoque estará en validar la correcta comunicación e intercambio de datos entre la capa lógica (Controladores), la capa de abstracción de datos (Modelos) y la persistencia en la Base de Datos (MySQL/MariaDB).

### 1.2. Referencias
* Norma ISO/IEC/IEEE 29119.
* Repositorio Oficial y Documentación de OpenCart.
* Documentación técnica del framework de pruebas PHPUnit.

### 1.3. Glosario
En este documento se utilizan los siguientes términos abreviados:
* **MVC-L:** Model-View-Controller-Language (Arquitectura de OpenCart).
* **DB:** DataBase (Base de Datos).
* **CI/CD:** Continuous Integration / Continuous Deployment (Integración y Despliegue Continuo).
* **CRUD:** Create, Read, Update, Delete (Crear, Leer, Actualizar, Eliminar).

---

## 2. Contexto de las Pruebas

### 2.1. Subprocesos de Prueba y Módulos
El sistema consta de los siguientes módulos principales asignados al equipo de 5 integrantes:
1. **Módulo de Clientes y Autenticación** (Integración de sesiones y registros en BD).
2. **Módulo de Catálogo y Búsqueda** (Consultas de filtros y stock en BD).
3. **Módulo de Carrito y Checkout** (Persistencia temporal de órdenes).
4. **Módulo de Ventas e Inventario** (Actualización en cascada de stock y estados).
5. **Módulo de Localización e Impuestos** (Carga de configuraciones desde la BD).

### 2.2. Elementos de Prueba
Se realizarán pruebas a los siguientes elementos:
* **Backend (PHP):** Interacción directa entre Controladores y Modelos de OpenCart.
* **Base de Datos (MySQL):** Verificación de inserciones (INSERT), actualizaciones (UPDATE) y eliminaciones (DELETE) tras ejecutar acciones en el código.
* **Integración:** Comunicación entre los distintos módulos internos (ej. El módulo de Checkout actualizando el módulo de Inventario).

### 2.3. Suposiciones y Restricciones
**Suposiciones:**
* El ambiente de pruebas será una réplica del ambiente de desarrollo.
* Los datos de prueba representarán escenarios reales (ej. compras con diferentes tipos de moneda e impuestos).

**Restricciones:**
* La configuración del entorno local estará limitada por la complejidad de replicar un servidor web completo, requiriendo el uso de una base de datos de prueba aislada y configuraciones manuales adicionales.

### 2.4. Partes Interesadas
* **Instructor/Docente:** Aprobación de criterios de aceptación académicos.
* **Test Lead:** Liderazgo y coordinación del equipo de pruebas, planificación y supervisión.
* **Test Architect:** Definición de la arquitectura de pruebas, diseño de estrategias.
* **Test Design:** Diseño detallado de casos de prueba, creación de datos de prueba.
* **Test Analyst:** Análisis de requisitos para pruebas, diseño y ejecución de casos.

---

## 3. Comunicación de las Pruebas

* **Comunicación Interna:** Se usará WhatsApp para conversaciones rápidas, reuniones sincrónicas por Google Meet, y documentos colaborativos (en este caso, la Wiki de GitHub y el tablero Kanban en GitHub Projects).
* **Comunicación Externa:** Se notificará al docente mediante los servicios de correo institucional o plataforma virtual de aprendizaje.
* **Resolución de Conflictos:** Se gestionará en primera instancia por el Test Lead. Si no se resuelve, se eleva al Docente.

---

## 4. Registro de Riesgos

| N° | Riesgos | Probabilidad (1-5) | Impacto (1-5) | Severidad | Plan de Mitigación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Incompatibilidad entre versiones de PHP y dependencias. | 2 | 4 | 8 | Mantener documentación de versiones exactas en el repositorio. |
| 2 | Diferencias en el comportamiento entre ambiente local y producción. | 4 | 4 | 16 | Documentar limitaciones del ambiente local  y usar GitHub Actions. |
| 3 | Falta de datos de prueba representativos o insuficientes. | 3 | 3 | 9 | Desarrollar una estrategia robusta de generación de datos de prueba (Seeders). |
| 4 | Retrasos en la corrección de defectos debido a la disponibilidad del equipo. | 3 | 4 | 12 |Priorizar los defectos encontrados en base a su impacto y severidad. |

---

## 5. Estrategia de Prueba

### 5.1. Entregables de Prueba
Los principales entregables de prueba son:
* Plan de pruebas.
* Casos de prueba  en la Wiki.
* Scripts de automatización en PHPUnit.
* Registro de defectos  mediante *Issues* en GitHub.
* Reportes de estado e Informe final.

### 5.2. Técnicas de diseño de Prueba
* **Casos de uso:** Se construyen escenarios de prueba según los flujos del usuario  (ej. Flujo completo de agregar al carrito y comprar).
* **Transición de estados:** Verifican los cambios entre distintos estados del sistema (ej. De pedido "Pendiente" a "Completado" en la BD).

### 5.3. Criterio de Finalización
Se consideran finalizadas las pruebas cuando se ejecutan el 100% de los casos de prueba definidos para los requisitos de prioridad alta el Test Lead ha aprobado el informe final de pruebas.

### 5.4. Requisitos del Entorno
* **Framework:** PHPUnit con extensión para Bases de Datos (DbUnit o aserciones de BD).
* **Infraestructura:** Repositorio en GitHub y GitHub Actions para integración continua.
* **Base de datos:** Instancia de MySQL de prueba, aislada de la producción.

### 5.5. Re-testing y Regresión
Se deben realizar pruebas de confirmación (re-testing) para validar que los defectos corregidos han sido efectivamente solucionados. Se ejecutará una suite automatizada de regresión tras cada nueva integración o cambio relevante mediante los flujos de GitHub Actions.

---

## 6. Personal (Roles y Responsabilidades) `Borrador aun no esta definido`

Para asegurar un proceso bien organizado, se utiliza una matriz RACI para indicar quién es Responsable (R), Aprobador (A), Consultado (C) e Informado (I).

*(Nota: Los roles han sido asignados como ejemplo. El equipo puede rotarlos según sus fortalezas).*

| Rol y Asignación | Definición del Plan | Diseño de Casos | Creación Entorno (BD) | Ejecución de Pruebas |
| :--- | :--- | :--- | :--- | :--- |
| **Instructor** | I | I | I | I |
| **Test Lead** (Mariana) | A | A | I | A |
| **Test Architect** (Daniel) | C | C | R | I |
| **Test Design** (Alexander) | R | R | C | I |
| **Test Analyst** (Alvaro) | C | R | C | R |
| **Test Analyst** (Garlet) | C | R | C | R |

*(R=Responsable, A=Aprobador, C=Consultado, I=Informado).*

---

## 7. Cronograma

El cronograma con las actividades detalladas de las pruebas se encuentra documentado y gestionado de manera dinámica mediante el **Tablero Kanban (GitHub Projects)** del equipo, donde se puede visualizar cada fase del proceso de validación, asegurando una ejecución ordenada y controlada de este Sprint de Integración.