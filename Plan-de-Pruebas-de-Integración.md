# Documento de Plan de Pruebas: Integración

**Sistema Bajo Prueba (SUT):** OpenCart v.3.x / 4.x <br>
**Nivel de Prueba:** Pruebas de Integración (Integration Testing) <br>
**Fecha:** Junio 2026 <br>

---

## 1. Introducción

### 1.1. Alcance
[cite_start]Este plan proporciona el marco necesario para planificar, gestionar y ejecutar las pruebas [cite: 27] de integración del ecosistema OpenCart. El enfoque estará en validar la correcta comunicación e intercambio de datos entre la capa lógica (Controladores), la capa de abstracción de datos (Modelos) y la persistencia en la Base de Datos (MySQL/MariaDB).

### 1.2. Referencias
* [cite_start]Norma ISO/IEC/IEEE 29119[cite: 29].
* Repositorio Oficial y Documentación de OpenCart.
* Documentación técnica del framework de pruebas PHPUnit.

### 1.3. Glosario
[cite_start]En este documento se utilizan los siguientes términos abreviados[cite: 35]:
* **MVC-L:** Model-View-Controller-Language (Arquitectura de OpenCart).
* **DB:** DataBase (Base de Datos).
* **CI/CD:** Continuous Integration / Continuous Deployment (Integración y Despliegue Continuo).
* [cite_start]**CRUD:** Create, Read, Update, Delete (Crear, Leer, Actualizar, Eliminar)[cite: 41].

---

## 2. Contexto de las Pruebas

### 2.1. Subprocesos de Prueba y Módulos
[cite_start]El sistema consta de los siguientes módulos principales [cite: 48] asignados al equipo de 5 integrantes:
1. **Módulo de Clientes y Autenticación** (Integración de sesiones y registros en BD).
2. **Módulo de Catálogo y Búsqueda** (Consultas de filtros y stock en BD).
3. **Módulo de Carrito y Checkout** (Persistencia temporal de órdenes).
4. **Módulo de Ventas e Inventario** (Actualización en cascada de stock y estados).
5. **Módulo de Localización e Impuestos** (Carga de configuraciones desde la BD).

### 2.2. Elementos de Prueba
[cite_start]Se realizarán pruebas a los siguientes elementos[cite: 74]:
* **Backend (PHP):** Interacción directa entre Controladores y Modelos de OpenCart.
* **Base de Datos (MySQL):** Verificación de inserciones (INSERT), actualizaciones (UPDATE) y eliminaciones (DELETE) tras ejecutar acciones en el código.
* **Integración:** Comunicación entre los distintos módulos internos (ej. El módulo de Checkout actualizando el módulo de Inventario).

### 2.3. Suposiciones y Restricciones
**Suposiciones:**
* [cite_start]El ambiente de pruebas será una réplica del ambiente de desarrollo[cite: 116].
* [cite_start]Los datos de prueba representarán escenarios reales [cite: 117] (ej. compras con diferentes tipos de moneda e impuestos).

**Restricciones:**
* [cite_start]La configuración del entorno local estará limitada por la complejidad de replicar [cite: 126] [cite_start]un servidor web completo, requiriendo el uso de una base de datos de prueba aislada y configuraciones manuales adicionales[cite: 126].

### 2.4. Partes Interesadas
* [cite_start]**Instructor/Docente:** Aprobación de criterios de aceptación académicos[cite: 128].
* [cite_start]**Test Lead:** Liderazgo y coordinación del equipo de pruebas, planificación y supervisión[cite: 128].
* [cite_start]**Test Architect:** Definición de la arquitectura de pruebas, diseño de estrategias[cite: 128].
* [cite_start]**Test Design:** Diseño detallado de casos de prueba, creación de datos de prueba[cite: 128].
* [cite_start]**Test Analyst:** Análisis de requisitos para pruebas, diseño y ejecución de casos[cite: 128].

---

## 3. Comunicación de las Pruebas

* [cite_start]**Comunicación Interna:** Se usará WhatsApp para conversaciones rápidas, reuniones sincrónicas por Google Meet, y documentos colaborativos [cite: 140] (en este caso, la Wiki de GitHub y el tablero Kanban en GitHub Projects).
* [cite_start]**Comunicación Externa:** Se notificará al docente mediante los servicios de correo institucional o plataforma virtual de aprendizaje[cite: 141].
* **Resolución de Conflictos:** Se gestionará en primera instancia por el Test Lead. [cite_start]Si no se resuelve, se eleva al Docente[cite: 142].

---

## 4. Registro de Riesgos

| N° | Riesgos | Probabilidad (1-5) | Impacto (1-5) | Severidad | Plan de Mitigación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [cite_start]Incompatibilidad entre versiones de PHP y dependencias[cite: 167]. | 2 | 4 | 8 | [cite_start]Mantener documentación de versiones exactas [cite: 167] en el repositorio. |
| 2 | [cite_start]Diferencias en el comportamiento entre ambiente local y producción[cite: 167]. | 4 | 4 | 16 | [cite_start]Documentar limitaciones del ambiente local [cite: 167] y usar GitHub Actions. |
| 3 | [cite_start]Falta de datos de prueba representativos o insuficientes[cite: 167]. | 3 | 3 | 9 | Desarrollar una estrategia robusta de generación de datos de prueba (Seeders). |
| 4 | [cite_start]Retrasos en la corrección de defectos debido a la disponibilidad del equipo[cite: 169]. | 3 | 4 | 12 | [cite_start]Priorizar los defectos encontrados en base a su impacto y severidad[cite: 169]. |

---

## 5. Estrategia de Prueba

### 5.1. Entregables de Prueba
[cite_start]Los principales entregables de prueba son[cite: 180]:
* [cite_start]Plan de pruebas[cite: 181].
* [cite_start]Casos de prueba [cite: 182] en la Wiki.
* Scripts de automatización en PHPUnit.
* [cite_start]Registro de defectos [cite: 184] mediante *Issues* en GitHub.
* [cite_start]Reportes de estado e Informe final[cite: 185, 186].

### 5.2. Técnicas de diseño de Prueba
* [cite_start]**Casos de uso:** Se construyen escenarios de prueba según los flujos del usuario [cite: 191] (ej. Flujo completo de agregar al carrito y comprar).
* [cite_start]**Transición de estados:** Verifican los cambios entre distintos estados del sistema [cite: 195] (ej. De pedido "Pendiente" a "Completado" en la BD).

### 5.3. Criterio de Finalización
[cite_start]Se consideran finalizadas las pruebas cuando se ejecutan el 100% de los casos de prueba definidos para los requisitos de prioridad alta [cite: 199, 200] [cite_start]y el Test Lead ha aprobado el informe final de pruebas[cite: 205].

### 5.4. Requisitos del Entorno
* **Framework:** PHPUnit con extensión para Bases de Datos (`DbUnit` o aserciones de BD).
* **Infraestructura:** Repositorio en GitHub y GitHub Actions para integración continua.
* **Base de datos:** Instancia de MySQL de prueba, aislada de la producción.

### 5.5. Re-testing y Regresión
[cite_start]Se deben realizar pruebas de confirmación (re-testing) para validar que los defectos corregidos han sido efectivamente solucionados[cite: 224]. [cite_start]Se ejecutará una suite automatizada de regresión tras cada nueva integración o cambio relevante [cite: 229] mediante los flujos de GitHub Actions.

---

## 6. Personal (Roles y Responsabilidades)

[cite_start]Para asegurar un proceso bien organizado, se utiliza una matriz RACI para indicar quién es Responsable (R), Aprobador (A), Consultado (C) e Informado (I)[cite: 284, 285].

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

[cite_start]El cronograma con las actividades detalladas de las pruebas se encuentra documentado [cite: 310] [cite_start]y gestionado de manera dinámica mediante el **Tablero Kanban (GitHub Projects)** del equipo, donde se puede visualizar cada fase del proceso de validación, asegurando una ejecución ordenada y controlada [cite: 310, 313] de este Sprint de Integración.