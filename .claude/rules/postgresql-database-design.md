# Buenas prácticas de diseño y seguridad — PostgreSQL

Aplica estas reglas al diseñar, revisar o modificar esquemas de base de datos PostgreSQL
(incluyendo esquemas gestionados con Prisma, TypeORM, Sequelize o SQL directo).

---

## 1. Integridad de los datos

- **Clave primaria en toda tabla.** Usa `BIGINT`/`SERIAL`/`IDENTITY` para IDs internos, o
  `UUID` (`gen_random_uuid()`) cuando el ID se exponga en APIs/URLs o el sistema sea distribuido.
- **Claves foráneas explícitas** en toda relación, siempre con política referencial declarada:
  - `ON DELETE CASCADE` para entidades hijas dependientes (no tienen sentido sin el padre).
  - `ON DELETE RESTRICT`/`NO ACTION` cuando el borrado del padre no debe permitirse.
  - `ON DELETE SET NULL` solo si la FK es opcional y la relación puede quedar huérfana.
- **`NOT NULL` por defecto.** Una columna solo es nullable si la ausencia de valor tiene un
  significado de negocio real. Evita nullables "por si acaso".
- **Restricciones `CHECK`** para invariantes de negocio: rangos de fechas
  (`CHECK (end_date IS NULL OR end_date >= start_date)`), importes no negativos
  (`CHECK (amount >= 0)`), formatos de email/teléfono, etc.
- **`UNIQUE`** en columnas o combinaciones de columnas que deban ser únicas (email, slug,
  `(tenant_id, code)`…). No delegues la unicidad solo a la aplicación.
- **`ENUM` o tablas de catálogo** para conjuntos cerrados de valores (estados, tipos), en
  lugar de texto libre. Prefiere tabla de catálogo si los valores cambian con frecuencia.
- **Tipos correctos y precisos:** `TIMESTAMPTZ` (no `TIMESTAMP`) para instantes,
  `NUMERIC(p,s)` (nunca `FLOAT`) para dinero, `TEXT`/`VARCHAR(n)` con longitud acorde al dato,
  `BOOLEAN` para flags, `JSONB` (no `JSON`) para datos semiestructurados.
- **Transacciones** para toda operación que modifique varias tablas de forma atómica.

## 2. Reducción de redundancia (normalización)

Cumple **1FN, 2FN, 3FN y FNBC** en el modelo transaccional:

- **1FN — Atomicidad:** cada columna contiene un único valor atómico; sin grupos repetidos ni
  listas embebidas en una celda. Los valores multivaluados van en tablas hijas 1:N.
- **2FN — Dependencia funcional completa:** con la 1FN cumplida, todo atributo no clave depende
  de la **clave completa**, no de una parte de una clave compuesta. Extrae a otra tabla los
  atributos que dependan solo de parte de la clave.
- **3FN — Sin dependencias transitivas:** ningún atributo no clave depende de otro atributo no
  clave. Si `A → B → C`, separa `B`/`C` en su propia tabla y referénciala por FK.
- **FNBC (Boyce-Codd):** todo determinante es una clave candidata. Si un atributo no clave
  determina parte de una clave candidata, descompón la tabla. FNBC es una 3FN más estricta que
  elimina anomalías que la 3FN aún permite con claves candidatas solapadas.
- **No almacenes datos derivados** (edad, totales, contadores) salvo desnormalización
  consciente por rendimiento; en ese caso mantenlos con triggers o en la capa de aplicación y
  documenta la decisión.
- **Desnormalización deliberada:** permitida solo como optimización medida (no por comodidad),
  siempre documentada y con mecanismo de consistencia definido.

## 3. Operaciones CRUD

- **Relaciones inversas** modeladas para permitir lecturas anidadas eficientes.
- **Auditoría temporal** en toda tabla: `created_at TIMESTAMPTZ DEFAULT now()` y
  `updated_at TIMESTAMPTZ` (actualizado por ORM o trigger).
- **Soft delete** (`deleted_at TIMESTAMPTZ NULL`) cuando el negocio requiera recuperación,
  histórico o cumplimiento (p. ej. RGPD). Filtra sistemáticamente por `deleted_at IS NULL`.
- **Idempotencia** en operaciones de escritura expuestas (usa `UPSERT`/`ON CONFLICT`).
- **Paginación por keyset** (`WHERE id > :cursor ORDER BY id LIMIT n`) en lugar de `OFFSET`
  grande para listados extensos.

## 4. Rendimiento en consultas

- **Índice en TODA clave foránea.** PostgreSQL **no** los crea automáticamente; sin ellos, los
  JOIN y los borrados en cascada hacen *Seq Scan*.
- **Índices según patrones de acceso reales** (columnas usadas en `WHERE`, `JOIN`, `ORDER BY`).
- **Índices compuestos** respetando el orden de selectividad; sirven también para prefijos de
  columnas de izquierda a derecha.
- **Índices parciales** (`WHERE deleted_at IS NULL`, `WHERE active`) para subconjuntos frecuentes.
- **GIN** para `JSONB`, arrays y búsqueda de texto completo (`tsvector`).
- **No sobre-indexar:** cada índice penaliza escrituras y ocupa espacio. Indexa lo que se consulta.
- **Verifica con `EXPLAIN (ANALYZE, BUFFERS)`** antes de dar por buena una consulta crítica.
- **Evita N+1**: usa JOIN o carga por lotes en lugar de una query por fila.
- **`VACUUM`/`ANALYZE`** (autovacuum bien configurado) para mantener estadísticas y salud del índice.

## 5. Diseño mantenible

- **Nomenclatura consistente:** `snake_case` para tablas y columnas, tablas en **plural**
  (`candidates`, `work_experiences`), FK como `<entidad>_id`. Al usar Prisma, mapea con
  `@map`/`@@map`.
- **Migraciones versionadas** en control de versiones, inmutables una vez aplicadas; los cambios
  van en migraciones nuevas, nunca editando las ya desplegadas.
- **Migraciones reversibles y de despliegue seguro** (evita bloqueos largos: crea índices con
  `CREATE INDEX CONCURRENTLY`, añade columnas nullable/con default en pasos).
- **Comentarios** en tablas/columnas no triviales (`COMMENT ON ...`).
- **`schema` lógicos** para organizar dominios en bases grandes.
- **Una única fuente de verdad** del esquema (el schema del ORM o los ficheros de migración),
  nunca cambios manuales en producción fuera de migración.

## 6. Seguridad

- **Principio de mínimo privilegio:** la app se conecta con un rol sin permisos de superusuario
  ni DDL; concede solo `SELECT/INSERT/UPDATE/DELETE` sobre lo necesario. Roles separados para
  migraciones (DDL) y para runtime.
- **Nunca credenciales en el código.** Usa variables de entorno/secret manager; el
  `DATABASE_URL` va en `.env` fuera del control de versiones (`.gitignore`).
- **Prevención de inyección SQL:** consultas parametrizadas / prepared statements siempre; el ORM
  no debe recibir SQL construido por concatenación de entrada del usuario.
- **Cifrado en tránsito** (`sslmode=require` o superior) y en reposo cuando el proveedor lo permita.
- **Datos sensibles:** hashea contraseñas (bcrypt/argon2, nunca en claro), considera cifrado a
  nivel de columna (`pgcrypto`) para PII, y minimiza los datos personales almacenados (RGPD).
- **Row-Level Security (RLS)** para aislamiento multi-tenant o control de acceso por fila.
- **Auditoría y backups:** registra accesos/cambios sensibles y verifica copias de seguridad
  restaurables periódicamente.
- **Límites de recursos:** `statement_timeout`, límites de conexión y pool para mitigar abuso/DoS.

---

**Regla de oro:** normaliza hasta FNBC por defecto; desnormaliza solo con una medición que lo
justifique y documentando la decisión.
