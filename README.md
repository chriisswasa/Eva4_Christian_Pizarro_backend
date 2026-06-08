# Sistema de API RESTful - TodoCamisetas B2B

Este repositorio contiene el backend desarrollado en Laravel para la plataforma de gestión de inventario y distribución mayorista **TodoCamisetas**. La solución implementa un servicio API REST robusto bajo el patrón de arquitectura Modelo-Vista-Controlador (MVC), asegurando la persistencia, integridad atómica de los datos y la optimización de reglas de negocio logísticas.

---

##  Información del Desarrollador
* **Nombre del Estudiante:** [Tu Nombre Completo Aquí]
* **Institución:** [Nombre de tu Institución/Universidad]
* **Evaluación:** Examen Práctico de Backend - API RESTful Laravel

---

##  Características del Proyecto

El sistema está diseñado para cumplir con los estándares institucionales de desarrollo y arquitectura de software, destacando los siguientes módulos técnicos:

1. **Persistencia e Integridad de Datos:** Base de datos relacional MySQL normalizada con tablas controladoras de Clientes B2B, Camisetas e inventario de Tallas mediante una tabla pivote intermedia.
2. **Transacciones Atómicas (ACID):** Uso explícito de cláusulas `DB::transaction` en el controlador para asegurar el almacenamiento conjunto de entidades dependientes. Si el registro de las tallas asociadas falla, el sistema aplica un Rollback automático para evitar la corrupción del inventario.
3. **Optimización Logística de Precios:** Algoritmo dinámico en el backend que evalúa la categoría del cliente logueado o consultante en tiempo real. Aplica de manera automática el precio de oferta preferencial si corresponde al cliente estratégico calificado, o el valor base para clientes estándar.
4. **Validaciones de Seguridad Operacional:** Bloqueos controlados a nivel de controlador (`Exception Handling`) para impedir la eliminación accidental de registros clave que poseen contratos o dependencias comerciales activas (Integridad Referencial Lógica).

---

##  Requisitos del Entorno e Instalación

El proyecto se ejecuta sobre un entorno local controlado (Laragon o XAMPP).

### Requisitos Técnicos
* PHP >= 8.2
* Laravel >= 11.x / 12.x
* MySQL >= 8.0
* Composer

### Pasos para el Despliegue Local

1. **Clonar el repositorio o montar los archivos en el servidor local:**
   Asegurar que el proyecto esté ubicado dentro de la ruta correspondiente de su entorno de desarrollo.

2. **Configurar el archivo de entorno (`.env`):**
   Verificar las credenciales de conexión a la base de datos en el archivo raíz:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=todocamisetas_db
   DB_USERNAME=root
   DB_PASSWORD=