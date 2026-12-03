# Medicit: agenda médica para consultorios

![Pantalla de inicio de sesión de Medicit](https://raw.githubusercontent.com/ItzelOrtix/Portfolio/main/Medicit.jpeg)

Sistema web para gestionar citas médicas en consultorios y clínicas con varios médicos. Los pacientes agendan en línea según la disponibilidad real de cada médico, los médicos administran su horario y sus pacientes, y el administrador gestiona médicos, especialidades y citas.

> Proyecto en equipo (Medikitos) desarrollado en el Instituto Tecnológico de Oaxaca.

## Qué hace

**Paciente**
- Se registra e inicia sesión.
- Busca médicos por especialidad y agenda una cita en un horario disponible.
- Consulta sus citas, las cancela y edita su perfil.

**Médico**
- Panel con su agenda del día y sus pacientes.
- Define su horario de atención, que determina los espacios disponibles para agendar.

**Administrador**
- Dashboard general.
- Gestión de médicos, pacientes, especialidades, horarios y citas.

**Además**
- Notificaciones relacionadas con las citas.
- Autenticación con JWT y permisos por rol (paciente, médico y administrador).
- Documentación de la API con Swagger (springdoc-openapi).

## Stack

- **Backend:** Java 21, Spring Boot (Web, Data JPA, Security, Validation), JWT (jjwt)
- **Base de datos:** PostgreSQL
- **Frontend:** React 19, Vite, Tailwind CSS 4, React Router, Axios
- **Infraestructura:** Docker y Docker Compose, con perfiles `dev` y `prod`

## Arquitectura

API REST organizada en capas: `controller` → `service` → `repository`, con DTOs, mappers y validadores separados. Recursos principales: `/api/auth`, `/api/pacientes`, `/api/medicos`, `/api/cita`, `/api/horarios`, `/api/estado-cita`, `/api/notificacion` y `/api/administrador`.

## Mis aportaciones

- Conexión del frontend de administrador y de médico con la API (login, médicos, horarios y pacientes).
- Módulo de especialidades en el panel de administrador.
- Lógica y validaciones de médicos, pacientes, horarios y citas en el backend.
- Ajustes de autenticación y seguridad (JWT y configuración de Spring Security).
- Configuración de Docker y Docker Compose para levantar todo el sistema.

## Cómo correrlo

Con Docker:

```bash
git clone https://github.com/ItzelOrtix/Medicit.git
cd Medicit
docker compose up --build
```

Esto levanta PostgreSQL, la API y el frontend. La aplicación queda en `http://localhost:8106`.

Frontend en modo desarrollo:

```bash
cd frontend
npm install
npm run dev
```

En producción, la base de datos y el secreto de JWT se configuran con las variables `DB_PASSWORD` y `JWT_SECRET`.

## Equipo

Itzel Ortiz ([@ItzelOrtix](https://github.com/ItzelOrtix)), Gabriela Martínez ([@Gaby0-0](https://github.com/Gaby0-0)), Nierika Giner, Angel Zárate y [@miky1258](https://github.com/miky1258).
