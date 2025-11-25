# Prompts iniciales – Ejercicio LTI (AI4Devs-db)
Fecha: 2025-11-25  
Alumno: DLCA  

Este documento contiene los prompts y asistencia utilizados para completar la actualización del modelo de datos LTI en el proyecto **AI4Devs-db**, siguiendo las instrucciones de la academia LIDR.

---

## 1. Contexto del ejercicio

El objetivo fue convertir un **ERD en formato mermaid** del módulo LTI a:

- Un **schema.prisma** actualizado.
- Una **migración SQL** generada con Prisma.
- Un repositorio con una rama `db-iniciales` para entregar los cambios requeridos.

Durante el proceso se cubrieron:

- Normalización de tablas.
- Relaciones entre entidades.
- Configuración de Prisma (v5.x).
- Conexión con la base de datos PostgreSQL.
- Manejo de Docker para levantar un contenedor PostgreSQL.

---

## 2. Prompts y soporte utilizados

### Prompt inicial del alumno
> “Buenos días, solo toma el rol de senior DBA, tester, tech lead y full stack. Solo te daré contexto e iremos avanzando poco a poco.”

### ERD facilitado
El alumno compartió el ERD en mermaid con modelos como:  
`COMPANY`, `EMPLOYEE`, `POSITION`, `INTERVIEW_FLOW`, `INTERVIEW_STEP`, `INTERVIEW`, `APPLICATION`, `CANDIDATE`, etc.

### Petición clave del alumno
> “Ayúdame con esto: la entrega del ejercicio pide subir los modelos, migración .sql y prompts-iniciales.md. ¿Qué debo hacer?”

---

## 3. Asistencia técnica solicitada

Durante el proceso se apoyó al alumno con:

- Generación completa del **schema.prisma** ampliado con todas las entidades del ERD.
- Creación de enums sugeridos para normalización opcional.
- Buenas prácticas de índices y relaciones explícitas.
- Generación de la migración mediante:
  ```bash
  npx prisma migrate dev --name lti-modelo-inicial
