================== PROMPT 1 CON CLAUDE =============================================
Eres un experto en diseño de base de datos PostgreSQL y seguridad.
Analiza el esquema creado con Prisma /var/projects/master_lidr_ia/sesion_8_bbdd/backend/prisma/schema.prisma
y dime si cumple las buenas prácticas y estándares de base de datos PostgreSQL para:
- Maximizar la integridad de los datos
- Reducir la redundancia de datos
- Facilitar las operaciones CRUD de datos.
- Maximizar el rendimiento en las consultas
- Diseño facilmente mantenible
No modifiques nada, solo informa

================== PROMPT 2 CON CLAUDE =============================================
crea una nueva migración de prisma en /var/projects/master_lidr_ia/sesion_8_bbdd/backend/prisma/ para aplicar los cambios criticos y recomendados

================== PROMPT 4 CON CLAUDE =============================================
Crea una nueva rule en /var/projects/master_lidr_ia/sesion_8_bbdd/.claude/rules con las buenas prácticas de diseño y seguridad de una base de datos PostgreSQL para:
- Maximizar la integridad de los datos
- Reducir la redundancia de datos
- Facilitar las operaciones CRUD de datos.
- Maximizar el rendimiento en las consultas
- Diseño facilmente mantenible
- Cumplir todas las formas normales 1FN, 2FN, 3FN y FNBC.

================== PROMPT 3 CON CLAUDE =============================================
En el fichero ERD /var/projects/master_lidr_ia/sesion_8_bbdd/docs/ERD.md tengo un esquema de base de datos en formato Mermaid.
Analiza el esquema ERD y compara con el esquema de prisma /var/projects/master_lidr_ia/sesion_8_bbdd/backend/prisma/schema.prisma para detectar las diferencias y los conflictos que puede haber entre ellos.
No crees ningun fichero, SOLO analiza y dime que migraciones habría que crear para actualizar el modelo de base de datos actual de Prisma con el esquema ERD de Mermaid.

================== PROMPT 4 CON CLAUDE =============================================
Las tres relaciones son  N:1 y conserva Education, WorkExperience, Resume. Crea la migración y actualiza el schema de Prisma.
