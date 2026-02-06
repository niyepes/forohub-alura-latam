# Desafío ForoHub API AluraLatam

API REST desarrollada con Spring Boot para la gestión de tópicos de un foro, incluyendo usuarios, cursos y respuestas.

## Tecnologías

- **Java 17**
- **Spring Boot 3** (Web, Data JPA, Security, Validation)
- **PostgreSQL**
- **Flyway Migration** (Opcional, recomendado)
- **Lombok**
- **Auth0 JWT**
- **SpringDoc (Swagger)**

## Configuración y Ejecución

1. Clonar el repositorio.
2. Configurar las variables de entorno o el archivo `application.properties` con tus credenciales de base de datos:
   ```properties
   spring.datasource.url=jdbc:postgres://localhost:5432/forohub_db
   spring.datasource.username=root
   spring.datasource.password=tu_password
   api.security.token.secret=tu_secret

4. Ejecutar el script de SQL

5. Levantar el proyecto

   ```
   ./mvnw spring-boot:run
