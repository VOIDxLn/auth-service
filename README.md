# 🔐 Auth Service - Microservicio de Autenticación y Autorización

Microservicio encargado de la autenticación y autorización de usuarios. Implementa seguridad basada en JWT, control de acceso por roles (RBAC), documentación con Swagger y manejo global de errores.

---

## 🚀 Tecnologías utilizadas

* Java 17
* Spring Boot
* Spring Security
* JWT (JSON Web Tokens)
* Spring Data JPA
* PostgreSQL
* Docker & Docker Compose
* Swagger / OpenAPI

---

## 📦 Estructura del proyecto

```id="x2k9fa"
auth-service/
│── src/
│   ├── controller/
│   ├── service/
│   ├── security/
│   ├── config/
│   ├── exception/
│   ├── model/
│   ├── repository/
```

---

## ⚙️ Cómo ejecutar el proyecto

### 🔧 1. Construir el proyecto

```bash id="9z8k2f"
mvn clean package -DskipTests
```

---

### 🐳 2. Levantar los contenedores

```bash id="c7l4qp"
docker compose up --build
```

---

### 🌐 3. Acceso al servicio

```id="w2m8pd"
http://localhost:8080
```

---

## 📚 Documentación API (Swagger)

```id="a4n9v1"
http://localhost:8080/swagger-ui/index.html
```

---

## 🔐 Autenticación con JWT

### 🔑 Flujo

1. Registro o login
2. Generación de JWT
3. Envío del token en cada request

---

### 📌 Login

```http id="m8j2fd"
POST http://localhost:8080/api/auth/login
```

```json id="z7q3lo"
{
  "username": "admin",
  "password": "1234"
}
```

---

### 📌 Respuesta

```json id="h3p9ds"
{
  "token": "JWT_TOKEN"
}
```

---

### 📌 Uso del token

```text id="n5k8ra"
Authorization: Bearer JWT_TOKEN
```

---

## 🛡️ Autorización: Roles y Permisos (RBAC)

El sistema implementa control de acceso basado en roles (**Role-Based Access Control**).

### 🎭 Roles típicos

* `ROLE_ADMIN`
* `ROLE_USER`

---

### 🔐 Protección de endpoints

Ejemplo:

```java id="b9d2ks"
@PreAuthorize("hasRole('ADMIN')")
```

o

```java id="f6m1qp"
@PreAuthorize("hasAnyRole('ADMIN','USER')")
```

---

### 📌 Ejemplo de acceso

| Endpoint          | Rol requerido |
| ----------------- | ------------- |
| /api/auth/profile | USER, ADMIN   |
| /api/auth/admin   | ADMIN         |

---

## 📌 Endpoints principales

| Método | Endpoint           | Descripción           |
| ------ | ------------------ | --------------------- |
| POST   | /api/auth/register | Registrar usuario     |
| POST   | /api/auth/login    | Iniciar sesión        |
| GET    | /api/auth/profile  | Perfil (requiere JWT) |

---

## 🧪 Pruebas del microservicio

---

### ✅ 1. Registro

```http id="r1k9qp"
POST http://localhost:8080/api/auth/register
```

```json id="o8w2dn"
{
  "username": "juan",
  "password": "1234"
}
```

---

### ✅ 2. Login

```http id="d4v7ls"
POST http://localhost:8080/api/auth/login
```

---

### ✅ 3. Acceso protegido

```http id="g5y2xt"
GET http://localhost:8080/api/auth/profile
```

Headers:

```text id="l8m4we"
Authorization: Bearer TU_TOKEN
```

---

### ❌ 4. Acceso sin permisos

```http id="k3s9av"
GET http://localhost:8080/api/auth/admin
```

📌 Resultado esperado:

```json id="p7f2nb"
{
  "status": 403,
  "error": "Forbidden",
  "message": "Access Denied"
}
```

---

## ⚠️ Manejo global de errores

Centralizado con `@ControllerAdvice`.

```json id="y6t3dr"
{
  "timestamp": "2026-05-04T12:00:00",
  "status": 401,
  "error": "Unauthorized",
  "message": "Credenciales inválidas",
  "path": "/api/auth/login"
}
```

---

## 🔒 Seguridad

* Autenticación con JWT
* Autorización por roles
* Contraseñas encriptadas (BCrypt)
* Filtros de seguridad personalizados

---

## 🗄️ Base de datos

* PostgreSQL con Docker
* Hibernate genera las tablas automáticamente

---

## 🔄 Reinicio del entorno

```bash id="z1x8mp"
docker compose down -v
```

---

## 📈 Mejoras futuras

* Refresh Tokens
* Permisos más granulares (RBAC avanzado)
* OAuth2 (Google, GitHub)
* Auditoría de accesos
* Rate limiting

---

## 👨‍💻 Autor

Microservicio de autenticación diseñado como parte de una arquitectura de microservicios moderna.
