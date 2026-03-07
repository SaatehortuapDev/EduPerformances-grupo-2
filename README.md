# EduPerformance

- Optimizar la gestión académica por medio de una plataforma moderna, tanto para el estudiante como para el docente.

## Introducción / Contexto

- Los estudiantes y profesores carecen de herramientas integradas que les permitan gestionar eficazmente el tiempo, las tareas y los proyectos académicos.
- Una plataforma académica moderna mejora la productividad, fomenta la organización y contribuye al éxito académico, con impacto positivo tanto en la comunidad estudiantil como en la gestión docente.
- Gestión académica universitaria enfocada en la administración de cursos, tareas, proyectos y comunicación entre estudiantes y docentes.

## Objetivos

**Objetivo General**

- Desarrollar un proyecto fullstack (backend, frontend y bases de datos) robusto que soporte la gestión académica universitaria de manera eficiente y escalable.

**Objetivos Específicos**

- Diseñar la arquitectura backend utilizando Spring Boot y JPA.
- Implementar servicios REST para la gestión de estudiantes, docentes y cursos.
- Garantizar seguridad y escalabilidad en el acceso y almacenamiento de datos.
- Documentar el proyecto siguiendo estándares profesionales y académicos.

---

## Alcance del Proyecto (Scope)

**Qué se va a desarrollar:**
- Módulo de gestión de estudiantes (registro, actualización, consulta).
- Módulo de gestión de docentes y asignaturas.
- Módulo de administración de cursos y proyectos académicos.
- API REST para comunicación con frontend.
- Documentación técnica y diagrama de clases del dominio.

**Qué NO se va a desarrollar en esta versión (fuera de alcance):**

- Integración con sistemas externos de matrícula o pagos.
- Funcionalidades avanzadas de analítica académica.

---

## Tecnologías y Herramientas (Tech Stack)

- **Backend**: Spring initializr, Spring web, Spring boot Devtools, Java 21, Spring Data JPA, Lombok.
- **Frontend**: React + Vite + Tailwind.
- **Base de datos**: PostgreSQL en producción, H2 en desarrollo inicial.
- **Otras herramientas**: Git, GitHub, Postman.

---

## Integrantes del Equipo

| Nombre            | Rol principal                  | Usuario GitHub                    |
|-------------------|--------------------------------|-----------------------------------|
| Sergio Atehortua  | Líder / Backend                | @SaatehortuapDev                  |
| Alison Díaz       | Frontend Lead                  | @alrago24                         |
| Jeison ossa       | Backend / Base de datos        | @ASLAN-git10                      |

---

## Diagrama de Clases del Dominio (v1)

![Diagrama de Dominion v1](docs/diagrama-dominio-v1.png)

El sistema de gestión académica está compuesto por las siguientes tablas y relaciones:
Tablas principales

usuario — Tabla central del sistema. Almacena datos personales como nombre, apellido, email, edad y referencia a un perfil (perfil_id).
perfiles — Complementa al usuario con información adicional como dirección y teléfono.
estudiantes — Representa a los usuarios con rol de estudiante, vinculados mediante usuario_id.
profesores — Representa a los usuarios con rol de profesor, vinculados mediante usuario_id.
cursos — Contiene los cursos disponibles (nombre, descripción) y está asociado a un usuario creador/responsable.

# Tablas de relación y seguimiento

estudiante_curso — Tabla pivote que relaciona estudiantes con los cursos en los que están inscritos.
profesor_curso — Tabla pivote que relaciona profesores con los cursos que imparten.
calificaciones — Registra la nota obtenida por cada estudiante en cada curso.
asistencias — Registra la asistencia de cada estudiante por curso, incluyendo fecha y estado de presencia.

# Relaciones clave

Un usuario puede ser estudiante o profesor, y tiene un perfil asociado.
Un estudiante puede inscribirse en múltiples cursos a través de estudiante_curso.
Un profesor puede impartir múltiples cursos a través de profesor_curso.
Cada curso puede tener múltiples registros de calificaciones y asistencias por estudiante.

## ⚙️ Instrucciones de Instalación y Ejecución (para desarrolladores)

### Prerrequisitos

Asegúrate de tener instalado lo siguiente antes de ejecutar el proyecto:

- [Java JDK 17+](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html) (o la versión compatible con el proyecto)
- [Maven 3.8+](https://maven.apache.org/download.cgi) o usar el wrapper incluido (`./mvnw`)
- [Git](https://git-scm.com/)

Puedes verificar las versiones con:

```bash
java -version
mvn -version
```

---

### 1. Clonar el repositorio

```bash
git clone https://github.com/SaatehortuapDev/EduPerformances-grupo-2.git
cd tu-repositorio
```

---

### 2. Configurar variables de entorno (si aplica)

Copia el archivo de ejemplo y ajusta los valores según tu entorno local:

```bash
cp .env.example .env
```

> Edita el archivo `.env` con tus credenciales de base de datos u otras variables necesarias.

---

### 3. Compilar el proyecto

```bash
./mvnw clean install
```

O si tienes Maven instalado globalmente:

```bash
mvn clean install
```

---

### 4. Ejecutar la aplicación

```bash
./mvnw spring-boot:run
```

O alternativamente, ejecuta el `.jar` generado:

```bash
java -jar target/nombre-del-proyecto-0.0.1-SNAPSHOT.jar
```

---

### 5. Verificar que la aplicación está corriendo

Abre tu navegador o usa `curl` para verificar:

```
http://localhost:8080
```

> El puerto por defecto es `8080`. Si lo cambiaste en `application.properties`, ajusta la URL.

---

### 6. Ejecutar las pruebas

# Configuración de Base de Datos

Configura la base de datos en src/main/resources/application-dev.properties.
H2 (en memoria — para desarrollo/pruebas)
propertiesspring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.h2.console.enabled=true

# PostgreSQL (para producción)

propertiesspring.datasource.url=jdbc:postgresql://localhost:5432/nombre_base_datos
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=update

Reemplaza nombre_base_datos, tu_usuario y tu_contraseña con tus credenciales reales. No subas este archivo al repositorio si contiene datos sensibles.

---

### Notas adicionales

- La configuración principal se encuentra en `src/main/resources/application.properties` (o `application.yml`).
- Si usas una base de datos, asegúrate de que esté corriendo antes de iniciar la aplicación.
- Para perfiles específicos (dev, prod), usa: `./mvnw spring-boot:run -Dspring-boot.run.profiles=dev`