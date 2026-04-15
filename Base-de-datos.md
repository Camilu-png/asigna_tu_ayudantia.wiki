# Modelo Entidad Relación (ER)

## Descripción General

El sistema **Asigna Tu Ayudantía** utiliza un modelo de datos unificado que reemplaza las entidades separadas de `Student` y `Assistant` por una única tabla `User` con rol diferenciado. Este diseño permite que un mismo usuario pueda ser estudiante en algunos cursos y ayudante en otros.

---

## Diagrama de Relaciones (Mermaid)

```mermaid
erDiagram
    USERS ||--o{ USER_COURSES : "enrolled_as"
    USERS ||--o{ USER_SCHEDULES : "has"
    USERS ||--o{ ASSISTANT_HELP_BLOCKS : "helps"
    
    COURSES ||--o{ SCHEDULE_BLOCKS : "scheduled"
    COURSES ||--o{ USER_COURSES : "students"
    COURSES ||--o{ ASSISTANT_HELP_BLOCKS : "help"
    
    SCHEDULE_BLOCKS ||--o{ USER_SCHEDULES : "assigned"
    SCHEDULE_BLOCKS ||--o{ ASSISTANT_HELP_BLOCKS : "available"

    USERS {
        int id PK
        string name
        string email UK
        string password
    }

    COURSES {
        int id PK
        string name
        string code UK
        string professor
        int credits
    }

    SCHEDULE_BLOCKS {
        int id PK
        string day
        string start_time
        string end_time
        int course_id FK "Nullable"
    }

    USER_COURSES {
        int id PK
        int user_id FK
        int course_id FK
        string role "STUDENT|ASSISTANT"
        string color "Nullable"
    }

    USER_SCHEDULES {
        int id PK
        int user_id FK
        int schedule_block_id FK
        string color "Nullable"
    }

    ASSISTANT_HELP_BLOCKS {
        int id PK
        int assistant_id FK
        int schedule_block_id FK
        int course_id FK
        string color "Nullable"
    }
```

---

## Entidades

### 1. User
**Descripción**: Usuario unificado del sistema (estudiante o ayudante)

| Atributo | Tipo | Restricciones |
|----------|------|---------------|
| id | INTEGER | PK, autoincrement |
| name | VARCHAR(255) | NOT NULL |
| email | VARCHAR(255) | NOT NULL, UNIQUE |
| password | VARCHAR(255) | NOT NULL (hash) |

**Notas**:
- Los IDs de estudiantes mantienen su numeración original (1, 2, ...)
- Los IDs de ayudantes tienen un offset de 100 para evitar colisiones (102, 103, ...)

---

### 2. Course
**Descripción**: Asignatura o curso del plan de estudios

| Atributo | Tipo | Restricciones |
|----------|------|---------------|
| id | INTEGER | PK, autoincrement |
| name | VARCHAR(255) | NOT NULL |
| code | VARCHAR(50) | NOT NULL, UNIQUE |
| professor | VARCHAR(255) | NOT NULL |
| credits | INTEGER | NOT NULL |

---

### 3. ScheduleBlock
**Descripción**: Bloque de horario en un día específico

| Atributo | Tipo | Restricciones |
|----------|------|---------------|
| id | INTEGER | PK, autoincrement |
| day | VARCHAR(20) | NOT NULL |
| start_time | VARCHAR(10) | NOT NULL |
| end_time | VARCHAR(10) | NOT NULL |
| course_id | INTEGER | FK → courses.id, NULLABLE |

**Notas**:
- Un curso puede tener múltiples bloques de horario
- El campo `course_id` es nullable para permitir bloques genéricos

---

### 4. UserCourse
**Descripción**: Relación entre usuario y curso con rol específico

| Atributo | Tipo | Restricciones |
|----------|------|---------------|
| id | INTEGER | PK, autoincrement |
| user_id | INTEGER | FK → users.id, NOT NULL |
| course_id | INTEGER | FK → courses.id, NOT NULL |
| role | VARCHAR(20) | NOT NULL, CHECK: 'STUDENT' o 'ASSISTANT' |
| color | VARCHAR(7) | NULLABLE |

**Constraints**:
- `uq_user_course_role`: UNIQUE(user_id, course_id, role)
- `ck_role_valid`: CHECK(role IN ('STUDENT', 'ASSISTANT'))

**Notas**:
- Un usuario puede ser estudiante en un curso y ayudante en otro (REQ 1)
- Un ayudante solo puede ejercer una ayudantía por curso (REQ 2)
- Un usuario no puede ser ambos roles en el mismo curso (REQ 3)

---

### 5. UserSchedule
**Descripción**: Horario asignado a un usuario

| Atributo | Tipo | Restricciones |
|----------|------|---------------|
| id | INTEGER | PK, autoincrement |
| user_id | INTEGER | FK → users.id, NOT NULL |
| schedule_block_id | INTEGER | FK → schedule_blocks.id, NOT NULL |
| color | VARCHAR(7) | NULLABLE |

**Constraints**:
- `uq_user_schedule`: UNIQUE(user_id, schedule_block_id)

**Notas**:
- Color es personalizable por cada usuario (REQ 4)
- Un usuario no puede tener dos bloques al mismo tiempo (validado en API)

---

### 6. AssistantHelpBlock
**Descripción**: Bloque de ayuda (atención) de un ayudante

| Atributo | Tipo | Restricciones |
|----------|------|---------------|
| id | INTEGER | PK, autoincrement |
| assistant_id | INTEGER | FK → users.id, NOT NULL |
| schedule_block_id | INTEGER | FK → schedule_blocks.id, NOT NULL |
| course_id | INTEGER | FK → courses.id, NOT NULL |
| color | VARCHAR(7) | NULLABLE |

**Constraints**:
- `uq_assistant_help_block`: UNIQUE(assistant_id, schedule_block_id)

**Notas**:
- Un ayudante no puede ejercer múltiples bloques de ayudantía (REQ 5)
- Un ayudante debe ser asistente del curso asociado (validado en API)
***


---

## Reglas de Negocio Implementadas

| Requisito | Descripción | Implementación |
|-----------|-------------|----------------|
| REQ 1 | Un ayudante puede ayudar en un curso, como ser estudiante de otro | Tabla `UserCourse` con rol diferenciado por curso |
| REQ 2 | Un ayudante solo puede ejercer una ayudantía por curso | Constraint `uq_user_course_role` + validación en API |
| REQ 3 | Un ayudante no puede ejercer una ayudantía si también es estudiante en ese curso | Validación en API antes de crear enrollment |
| REQ 4 | El color de los cursos es opcional y cada estudiante puede modificar el color de su horario | Campos `color` nullable en `UserCourse` y `UserSchedule` |
| REQ 5 | Un ayudante no puede ayudar en varios cursos al mismo tiempo | Validación en API al crear `AssistantHelpBlock` |

---

## Migración desde el modelo anterior

El modelo anterior tenía tablas separadas (`students`, `assistants`, `student_schedules`, `assistant_schedules`, `assistant_courses_new`) que han sido consolidadas en las entidades anteriores mediante una migración Alembic:

- **Estudiantes**: Mantienen sus IDs originales (1, 2, ...)
- **Ayudantes**: Ahora tienen IDs con offset 100+ (102, 103, ...)
- **Datos migrados**: Todos los horarios, enrollments y bloques de ayuda fueron transferidos a las nuevas tablas

---

## Notas Técnicas

- **ORM**: SQLAlchemy 2.0 con modelo declarativo
- **Base de datos**: PostgreSQL 17
- **Migraciones**: Alembic
- **Tipo de relaciones**: One-to-Many y Many-to-Many a través de tablas intermedias