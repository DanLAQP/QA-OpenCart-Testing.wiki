![Logo](https://www.opencart.com/application/view/image/icon/opencart-logo.png)

## 1. Presentación del Producto de Software: ¿Qué es OpenCart?

**OpenCart** es un sistema de gestión de contenidos (CMS) de código abierto diseñado específicamente para el comercio electrónico. Proporciona una base profesional y fiable para construir una tienda online exitosa `[1]`. 

Está desarrollado utilizando el lenguaje de programación **PHP** y sistemas de gestión de bases de datos **MySQL/MariaDB**. Su arquitectura sigue el patrón de diseño **MVC-L (Model-View-Controller-Language)**, una variante del MVC tradicional que separa de forma estricta la lógica de negocio, la interfaz de usuario y los archivos de traducción para la internacionalización `[1]`. 

A nivel de características globales, OpenCart destaca por su ligereza y por permitir la capacidad de gestionar múltiples tiendas desde un único panel de administración (multitienda), además de poseer un extenso mercado de extensiones y pasarelas de pago integradas.

### 1.1. Reseña Histórica de la Plataforma
OpenCart fue creado originalmente en **1998** por **Christopher G. Mann** como una aplicación de comercio electrónico mucho más sencilla. La primera versión pública fue lanzada el 11 de mayo de 1999 y estaba escrita en el lenguaje *Perl*. 

Debido a la falta de actualizaciones, esta primera versión fue descontinuada. El proyecto fue retomado en el año **2009** por el desarrollador británico **Daniel Kerr**, quien al ver el potencial de la aplicación decidió reescribir OpenCart por completo desde cero, migrando el sistema del lenguaje obsoleto Perl hacia PHP `[2]`.

---

## 2. Justificación de la Elección del Producto de Software

La selección de OpenCart como el Sistema Bajo Prueba (SUT) se fundamenta bajo el cumplimiento técnico de los criterios y exigencias de la rúbrica de evaluación:

* **Compatibilidad de Licencia:** OpenCart está distribuido bajo la licencia **GNU General Public License (GPLv3)** `[1]`. Esta licencia de código abierto cumple con el requisito de permitir el *forking*, la modificación del código fuente y el uso libre sin ningún tipo de restricciones académicas o legales, permitiendo al equipo de QA la inyección de las suites de pruebas sin inconvenientes.
* **Dominio Comercial Altamente Transaccional (PyMEs):** El dominio de la plataforma corresponde al comercio electrónico (*e-commerce*), enfocado directamente en soluciones empresariales para pequeñas y medianas empresas (PyMEs) `[3]`. Desde la perspectiva de QA, este dominio posee flujos de ejecución críticos (gestión de sesiones, carrito de compras, cálculo automatizado de impuestos y pasarelas de pago). De acuerdo con las metodologías de ingeniería de software `[4]`, los entornos altamente transaccionales son los candidatos primarios para el aseguramiento de calidad, ya que un fallo menor impacta directamente en el aspecto financiero del negocio.
* **Stack Tecnológico Vigente en la Industria:** El producto utiliza un stack basado en PHP y MySQL/MariaDB bajo la arquitectura MVC-L `[1]`. Según los principios de diseño modular `[5]`, la clara separación de responsabilidades facilita el aislamiento de componentes. Esto permite implementar **pruebas unitarias (*Unit Testing*)** efectivas sin la necesidad de levantar dependencias complejas de la interfaz gráfica, utilizando herramientas estándar de la industria como **PHPUnit**.
* **Complejidad Arquitectónica y Volumetría Adecuada (KLOC):** OpenCart clasifica como un proyecto de complejidad mediana, ideal para un entorno académico controlado. Cuenta con un rango de líneas de código fuente que oscila entre las **25 KLOC y 45 KLOC** (Miles de Líneas de Código) en su núcleo ejecutable, cumpliendo con el estándar requerido. Asimismo, posee de manera explícita más de 5 módulos *core* claramente definidos:
    * Módulo de Catálogo y Productos.
    * Módulo de Clientes y Autenticación.
    * Módulo de Carrito de Compras y Checkout.
    * Módulo de Extensiones y Pasarelas de Pago.
    * Panel de Administración y Reportes.
* **Infraestructura DevOps Adaptable (CI/CD):** Siguiendo las directrices de desarrollo ágil y mantenible `[6]`, la estructura del código de OpenCart facilita su contenedorización. El proyecto permite una integración nativa con herramientas como **Docker y Docker Compose** para empaquetar el servidor web (Apache/Nginx), el motor PHP y la base de datos MySQL. Esta arquitectura adaptable es indispensable para facilitar la posterior configuración de un pipeline automatizado en **GitHub Actions** que ejecute las pruebas en cada *Pull Request*.
* **Idoneidad para Pruebas de Regresión:** Al ser un software maduro pero en constante actualización, OpenCart es idóneo para simular escenarios reales donde la introducción de nuevas extensiones o parches requiere un conjunto robusto de **pruebas de regresión** para asegurar que las características núcleo no se corrompan a lo largo de los diferentes Sprints.

---