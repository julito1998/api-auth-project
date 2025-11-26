# API Auth Project — Node.js + JWT + Roles + Tests + CI/CD + Docker

API REST profesional con autenticación JWT, roles dinámicos, estructura modular, tests unitarios e integración, y CI/CD automático con GitHub Actions.  
Incluye Docker para levantar el entorno completo con un solo comando.

# Features

# Autenticación
- Login con JWT
- Access Token + Refresh Token
- Hashing con bcrypt
- Rotación segura de refresh tokens (opcional)
- Protección de rutas con middlewares

# Gestión de Usuarios
- CRUD de usuarios completo
- Roles dinámicos: `admin` y `user`
- Restricción por permisos:
  - Admin → acceso completo
  - User → acceso a su propio perfil

# Testing
- **Jest + Supertest**
- Unit tests para services
- Integration tests para endpoints protegidos
- Tests corriendo automáticamente en cada push via GitHub Actions

# Docker
- Levanta API + Base de datos PostgreSQL con:
  ```bash
  docker-compose up --build
