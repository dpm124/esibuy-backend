# 🛒 esiBuy Backend · API REST y Lógica de Negocio

[![Java](https://img.shields.io/badge/Java-17%2B-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Database](https://img.shields.io/badge/Database-MongoDB-47A248.svg)](https://www.mongodb.com/)
[![CI/CD](https://img.shields.io/badge/CI%2FCD-Azure%20Pipelines-0078D7.svg)](https://azure.microsoft.com/services/devops/)
[![Code Quality](https://img.shields.io/badge/Quality-SonarQube-4E9BCD.svg)](https://www.sonarqube.org/)

Servicio backend y API REST de la plataforma de comercio electrónico **esiBuy**, desarrollado bajo metodología ágil **Scrum** en la **Escuela Superior de Informática (UCLM)**.

---

## 🏛️ Contexto Académico y Metodología

Este proyecto integra de forma práctica las competencias de 4 asignaturas oficiales del Grado en Ingeniería Informática (UCLM - ESI):

* 🛡️ **Seguridad del Software:** Autenticación multifactor (MFA/2FA), mitigación CSRF/CORS, cookies particionadas y sanitización de datos.
* 📊 **Calidad de Sistemas:** Análisis estático de código continuo mediante **SonarQube**, cobertura de pruebas unitarias/integración y refactorización orientada a la reducción de deuda técnica.
* 🎯 **Gestión de Proyectos:** Planificación y ejecución ágil en **Scrum** a lo largo de 3 Sprints con estimación de historias de usuario (HDUs) y gestión de backlog.
* ⚙️ **Procesos Software:** Flujo de integración continua automatizado mediante **Azure DevOps Pipelines** (`azure-pipelines.yml`) y empaquetado para despliegue en la nube con **Docker**.

### Dinámica de Sprints y Ecosistema de Repositorios

* **Sprints 1 y 2 (Desarrollo inicial en equipo):**
  * 🖥️ **Frontend:** [dpm124/esibuy-frontend](https://github.com/dpm124/esibuy-frontend) (Angular + Firebase Hosting + SonarQube).
  * ⚙️ **Backend:** [dpm124/esibuy-backend](https://github.com/dpm124/esibuy-backend) *(este repositorio)*.
* **Sprint 3 (Mantenimiento de Software Heredado):**
  * 🔄 **Mantenimiento y Auditoría:** [dpm124/esibuy-legacy-maintenance](https://github.com/dpm124/esibuy-legacy-maintenance) (Traspaso de base de código entre equipos de desarrollo para simular un escenario corporativo de mantenimiento preventivo, correctivo y evolutivo).

---

## 👥 Equipo de Desarrollo (Sprints 1 y 2)

* Diego Palomino Moreno ([@dpm124](https://github.com/dpm124))
* Alberto Rosa Ramírez ([@Berto845](https://github.com/Berto845))
* Vanesa García López ([@vanesaagl04](https://github.com/vanesaagl04))
* Inés de la Granja ([@iinees8](https://github.com/iinees8))
* Jorge Rodríguez Turrillo ([@jorgeRT00](https://github.com/jorgeRT00))
* Gonzalo López ([@ByGurixD095](https://github.com/ByGurixD095))

---

## 🚀 Funcionalidades Principales

* **Autenticación y Seguridad de Cuentas:** Registro, inicio de sesión seguro, recuperación de credenciales por email y soporte para doble factor de autenticación (2FA).
* **Catálogo de Productos y Categorías:** Publicación de artículos, gestión de inventario, subida segura de imágenes vinculada a Cloudinary y filtrado avanzado.
* **Carrito y Flujo de Compras:** Gestión persistente de cestas, cálculo de totales, formalización de pedidos y gestión de métodos de pago.
* **Interacciones Sociales:** Valoraciones y reseñas de productos y listas de deseos (*wishlists*) personalizadas.
* **Panel de Administración:** Control y auditoría de usuarios y moderación de catálogo.

---

## 🛠️ Tecnologías Empleadas

* **Lenguaje:** Java 17+
* **Framework:** Spring Boot (Spring Web, Spring Security, Spring Data MongoDB)
* **Base de Datos:** MongoDB
* **DevOps / CI:** Azure DevOps Pipelines (`azure-pipelines.yml`), Dockerfile
* **Calidad de Código:** SonarQube Scanner (`sonar-project.properties`)
* **Servicios de Terceros:** Cloudinary (almacenamiento de imágenes) y proveedor SMTP para correos

---

## ⚙️ Configuración y Ejecución en Local

### Variables de Entorno

Crear un archivo `.env` o definir las siguientes variables:

```properties
MONGODB_URI=mongodb://localhost:27017/esibuy
PORT=8080
CORS_ALLOWED_ORIGINS=http://localhost:4200
```

### Ejecutar con Maven Wrapper

```bash
# Compilar y validar tests
./mvnw clean test

# Iniciar el servidor
./mvnw spring-boot:run
```
