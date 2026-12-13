# Prácticas 9, 10 y 11: Cálculo relacional y SQL

Este documento reúne la Parte 1, la Parte 2 y la Parte 3 de las prácticas 9, 10 y 11.
Está adaptado al proyecto **Bureau Manager** y al esquema PostgreSQL declarado en
[`database/neon-schema.sql`](./database/neon-schema.sql).

---

## Índice

- [Parte 1: Cálculo relacional](#parte-1-cálculo-relacional)
- [Parte 2: Crear y editar la base](#parte-2-crear-y-editar-la-base)
- [Parte 3: Consultas en SQL](#parte-3-consultas-en-sql)
- [Comandos de ejecución](#comandos-de-ejecución)
- [Declaración sobre herramientas de IA](#declaración-sobre-herramientas-de-ia)

---

# Parte 1: Cálculo relacional

## Evidencia del dominio

Relaciones principales utilizadas:

```text
Condominio(id_condominio, nombre_condominio, direccion_condominio)
Edificio(id_edificio, id_condominio, nombre_edificio)
Departamento(id_departamento, id_edificio, numero_departamento)
Inquilino(id_inquilino, id_departamento, nombre_inquilino,
          apellino_paterno_inquilino, apellino_materno_inquilino,
          correo_inquilino)
Recibo(id_recibo, no_recibo, id_condominio, id_departamento,
       id_inquilino, fecha, estado_pago, fecha_pago, id_total)
TotalPagado(id_total, monto_total)
```

El estado actual comprobado en Neon contiene 3 condominios, 3 edificios,
3 departamentos, 4 inquilinos y 4 recibos.

## Ejercicio 1.1: Cálculo de tuplas

### Consulta TRC 1: recibos pendientes

**Pregunta:** Obtener el folio, condominio e inquilino de los recibos pendientes.

```text
{ r.no_recibo,
  c.nombre_condominio,
  i.nombre_inquilino,
  i.apellino_paterno_inquilino
  |
  recibo(r) and condominio(c) and inquilino(i)
  and r.id_condominio = c.id_condominio
  and r.id_inquilino = i.id_inquilino
  and r.estado_pago = 'pendiente'
}
```

```sql
SELECT r.no_recibo,
       c.nombre_condominio,
       i.nombre_inquilino,
       i.apellino_paterno_inquilino
FROM recibo r
JOIN condominio c ON c.id_condominio = r.id_condominio
JOIN inquilino i ON i.id_inquilino = r.id_inquilino
WHERE r.estado_pago = 'pendiente';
```

**Resultado real:** 3 filas: folios `1`, `02` y `2`.

### Consulta TRC 2: condominios que tienen al menos un recibo pagado

**Pregunta:** Obtener los condominios para los que existe un recibo pagado.

```text
{ c.nombre_condominio |
  condominio(c) and
  exists r (
    recibo(r) and
    r.id_condominio = c.id_condominio and
    r.estado_pago = 'pagado'
  )
}
```

```sql
SELECT c.nombre_condominio
FROM condominio c
WHERE EXISTS (
  SELECT 1
  FROM recibo r
  WHERE r.id_condominio = c.id_condominio
    AND r.estado_pago = 'pagado'
)
ORDER BY c.nombre_condominio;
```

**Resultado real:** 1 fila, `ESCOM RESIDENCIAL`.
La traducción conserva la variable `r` atada a `recibo`.

### Consulta TRC 3: condominios cuyos recibos existentes están todos pagados

**Pregunta:** Obtener los condominios que tienen recibos y no tienen ninguno pendiente.

```text
{ c.nombre_condominio |
  condominio(c) and
  exists r (
    recibo(r) and r.id_condominio = c.id_condominio
  ) and
  not exists r (
    recibo(r) and
    r.id_condominio = c.id_condominio and
    r.estado_pago <> 'pagado'
  )
}
```

```sql
SELECT c.nombre_condominio
FROM condominio c
WHERE EXISTS (
  SELECT 1 FROM recibo r
  WHERE r.id_condominio = c.id_condominio
)
AND NOT EXISTS (
  SELECT 1 FROM recibo r
  WHERE r.id_condominio = c.id_condominio
    AND r.estado_pago <> 'pagado'
)
ORDER BY c.nombre_condominio;
```

**Resultado real:** 0 filas. Solo el condominio `ESCOM RESIDENCIAL`
tiene un recibo pagado, pero también tiene otro pendiente.
Esta consulta expresa «todos los recibos existentes están pagados»
mediante `¬∃` dentro de `¬∃`.

### Consulta TRC 4: inquilinos sin recibo

**Pregunta:** Obtener inquilinos que no aparecen en ningún recibo.

```text
{ i.nombre_inquilino,
  i.apellino_paterno_inquilino,
  i.apellino_materno_inquilino |
  inquilino(i) and
  not exists r (
    recibo(r) and r.id_inquilino = i.id_inquilino
  )
}
```

```sql
SELECT i.nombre_inquilino,
       i.apellino_paterno_inquilino,
       i.apellino_materno_inquilino
FROM inquilino i
WHERE NOT EXISTS (
  SELECT 1
  FROM recibo r
  WHERE r.id_inquilino = i.id_inquilino
)
ORDER BY i.apellino_paterno_inquilino,
         i.nombre_inquilino;
```

**Resultado real:** 0 filas. Los cuatro inquilinos registrados tienen recibo.

### Consulta TRC 5: edificio, departamento e inquilino

**Pregunta:** Obtener la ubicación completa de cada inquilino con recibo.

```text
{ c.nombre_condominio,
  e.nombre_edificio,
  d.numero_departamento,
  i.nombre_inquilino,
  r.no_recibo,
  r.estado_pago |
  condominio(c) and edificio(e) and departamento(d)
  and inquilino(i) and recibo(r)
  and e.id_condominio = c.id_condominio
  and d.id_edificio = e.id_edificio
  and i.id_departamento = d.id_departamento
  and r.id_inquilino = i.id_inquilino
}
```

```sql
SELECT c.nombre_condominio,
       e.nombre_edificio,
       d.numero_departamento,
       i.nombre_inquilino,
       r.no_recibo,
       r.estado_pago
FROM condominio c
JOIN edificio e ON e.id_condominio = c.id_condominio
JOIN departamento d ON d.id_edificio = e.id_edificio
JOIN inquilino i ON i.id_departamento = d.id_departamento
JOIN recibo r ON r.id_inquilino = i.id_inquilino
ORDER BY c.nombre_condominio, e.nombre_edificio,
         d.numero_departamento;
```

**Resultado real:** 4 filas.

## Ejercicio 1.2: Cálculo de dominios

La primera consulta se puede expresar con cálculo de dominios usando
valores de las variables y no tuplas completas:

```text
{ <nombre_condominio, no_recibo> |
  existe <id_condominio, nombre_condominio, direccion_condominio>
  y existe <id_recibo, no_recibo, id_condominio2, estado_pago, ...>
  tal que id_condominio = id_condominio2
  y estado_pago = 'pendiente'
}
```

Una representación más abreviada:

```text
{ <c, n> |
  Condominio(id, c, d)
  and Recibo(ir, n, id, dep, inq, f, 'pendiente', fp, it)
}
```

En cálculo de dominios las variables representan valores individuales.
En cálculo de tuplas, `c`, `r` e `i` representan filas completas y permiten
referir atributos con puntos. Para este proyecto, el cálculo de tuplas resulta
más claro porque refleja relaciones con nombres de atributo.

## Ejercicio 1.3: División en tres lenguajes

**Pregunta:** ¿Qué condominios tienen al menos un recibo para cada estado posible
`pendiente` y `pagado`?

La relación dividendo está formada por pares:

```text
ReciboEstado(id_condominio, estado_pago)
EstadosDivisor(estado_pago)
```

### Álgebra relacional

```text
π(id_condominio, estado_pago)(Recibo)
÷
π(estado_pago)(σ(estado_pago IN ('pendiente','pagado'))(Recibo))

resultado =
π(id_condominio)(Recibo)
-
π(id_condominio)(
  π(id_condominio)(Recibo)
  ×
  π(estado_pago)(σ(...)(Recibo))
  -
  π(id_condominio, estado_pago)(Recibo)
)
```

### Cálculo de tuplas

```text
{ c.nombre_condominio |
  condominio(c) and
  not exists e (
    (e.estado_pago = 'pendiente' or e.estado_pago = 'pagado')
    and not exists r (
      recibo(r) and
      r.id_condominio = c.id_condominio and
      r.estado_pago = e.estado_pago
    )
  )
}
```

### SQL

```sql
SELECT c.nombre_condominio
FROM condominio c
WHERE NOT EXISTS (
  SELECT estado
  FROM (VALUES ('pendiente'), ('pagado')) v(estado)
  WHERE NOT EXISTS (
    SELECT 1
    FROM recibo r
    WHERE r.id_condominio = c.id_condominio
      AND r.estado_pago = v.estado
  )
)
AND EXISTS (
  SELECT 1 FROM recibo r
  WHERE r.id_condominio = c.id_condominio
);
```

El álgebra indica cómo construir el resultado mediante operaciones.
El cálculo y SQL indican qué condición debe cumplir cada condominio.
En los datos actuales no hay condominios que tengan ambos estados.

---

# Parte 2: Crear y editar la base

## Ejercicio 2.1: Base desde cero

El esquema administrado ya usa Neon. En lugar de ejecutar
`DROP DATABASE` sobre el servicio compartido, el procedimiento seguro es crear
una rama o una base vacía, aplicar el esquema y ejecutar las migraciones.

```sql
DROP TABLE IF EXISTS recibo CASCADE;
DROP TABLE IF EXISTS "total pagado" CASCADE;
-- Continúa con todas las tablas dependientes en orden inverso.
```

El recreado completo debe ejecutarse desde:

```powershell
npm ci
npm --prefix back ci
npm --prefix back run db:migrate
```

Comprobación de tablas y conteos:

```sql
SELECT 'condominio' AS tabla, COUNT(*) FROM condominio
UNION ALL SELECT 'edificio', COUNT(*) FROM edificio
UNION ALL SELECT 'departamento', COUNT(*) FROM departamento
UNION ALL SELECT 'inquilino', COUNT(*) FROM inquilino
UNION ALL SELECT 'recibo', COUNT(*) FROM recibo;
```

**Evidencia actual:**

| Tabla | Renglones |
|---|---:|
| condominio | 3 |
| edificio | 3 |
| departamento | 3 |
| inquilino | 4 |
| recibo | 4 |

Ejecución registrada: 2026-12-13.

## Ejercicio 2.2: Vistas

### Vista de reporte

```sql
CREATE OR REPLACE VIEW vista_recibos_detalle AS
SELECT r.id_recibo,
       r.no_recibo,
       r.fecha,
       r.estado_pago,
       c.nombre_condominio,
       e.nombre_edificio,
       d.numero_departamento,
       i.nombre_inquilino,
       i.apellino_paterno_inquilino,
       i.apellino_materno_inquilino,
       t.monto_total
FROM recibo r
JOIN condominio c ON c.id_condominio = r.id_condominio
JOIN departamento d ON d.id_departamento = r.id_departamento
JOIN edificio e ON e.id_edificio = d.id_edificio
JOIN inquilino i ON i.id_inquilino = r.id_inquilino
JOIN "total pagado" t ON t.id_total = r.id_total;
```

### Vista de seguridad

```sql
CREATE OR REPLACE VIEW vista_inquilinos_publica AS
SELECT id_inquilino,
       id_departamento,
       nombre_inquilino,
       apellino_paterno_inquilino,
       apellino_materno_inquilino
FROM inquilino;
```

La vista no expone `correo_inquilino`.

```sql
GRANT SELECT ON vista_inquilinos_publica TO rol_consulta;
REVOKE ALL PRIVILEGES ON inquilino FROM rol_consulta;
```

Prueba:

```sql
SET ROLE rol_consulta;
SELECT * FROM vista_inquilinos_publica; -- permitido
SELECT * FROM inquilino;               -- denegado
RESET ROLE;
```

### Vista actualizable

```sql
CREATE OR REPLACE VIEW vista_recibos_estado AS
SELECT id_recibo, no_recibo, estado_pago
FROM recibo;
```

PostgreSQL acepta `UPDATE` sobre esta vista simple si la vista contiene
columnas actualizables y no usa `DISTINCT`, agregados ni `UNION`.

```sql
UPDATE vista_recibos_estado
SET estado_pago = 'pendiente'
WHERE id_recibo = -1;
```

El resultado no modifica renglones si el ID no existe. Para una actualización
real se usa un ID válido y se verifica el `CHECK` de `estado_pago`.

## Ejercicio 2.3: Segundo gestor

Gestor elegido para la comparación: **SQLite**, por su archivo portable y
ausencia de instalación de servidor.

| Elemento | PostgreSQL | SQLite | Resultado |
|---|---|---|---|
| `CONCAT(a,b)` | `a \|\| b` | `a \|\| b` | SQLite y PostgreSQL concatenan |
| `CASE` | compatible | compatible | idéntico |
| `WITH` | compatible | compatible | compatible |
| `ROW_NUMBER`, `RANK` | compatible | compatible desde SQLite 3.25 | compatible |
| `GENERATED AS IDENTITY` | compatible | requiere adaptación | no portátil |
| `timestamptz` | compatible | no tiene tipo temporal | almacenar ISO text |
| `CHECK` con regex | extensión PostgreSQL | expresiones `GLOB`/`CHECK` | adaptar |
| `ILIKE` | compatible | usa `COLLATE NOCASE` o `LOWER` | adaptar |

Cinco consultas de comparación:

```sql
SELECT DISTINCT estado_pago
FROM recibo
ORDER BY estado_pago;

SELECT nombre_condominio
FROM condominio
WHERE EXISTS (
  SELECT 1 FROM recibo
  WHERE recibo.id_condominio = condominio.id_condominio
);

SELECT nombre_inquilino || ' ' || apellino_paterno_inquilino
FROM inquilino
ORDER BY nombre_inquilino;

SELECT estado_pago, COUNT(*)
FROM recibo
GROUP BY estado_pago
HAVING COUNT(*) >= 1;

WITH r AS (
  SELECT id_recibo, estado_pago,
         ROW_NUMBER() OVER (ORDER BY id_recibo) AS posicion
  FROM recibo
)
SELECT * FROM r;
```

**Resultado:** las cinco tienen semántica portable; los tipos y `IDENTITY`
requieren ajustes para crear el esquema en SQLite.

## Ejercicio 2.4: Edición de valores en lote

Situación: archivar recibos pendientes con antigüedad mayor a 365 días.
Primero se crea una tabla histórica, después se insertan, actualizan y eliminan
los registros dentro de una transacción.

```sql
CREATE TABLE IF NOT EXISTS recibo_historico (
  id_recibo integer PRIMARY KEY,
  no_recibo varchar(20) NOT NULL,
  id_condominio integer NOT NULL,
  id_departamento integer NOT NULL,
  id_inquilino integer NOT NULL,
  fecha date NOT NULL,
  estado_pago varchar(10) NOT NULL,
  fecha_pago timestamptz,
  archivado_en timestamptz NOT NULL DEFAULT CURRENT_TIMESTAMP
);

BEGIN;

INSERT INTO recibo_historico (
  id_recibo, no_recibo, id_condominio, id_departamento,
  id_inquilino, fecha, estado_pago, fecha_pago
)
SELECT id_recibo, no_recibo, id_condominio, id_departamento,
       id_inquilino, fecha, estado_pago, fecha_pago
FROM recibo
WHERE fecha < CURRENT_DATE - INTERVAL '365 days'
  AND NOT EXISTS (
    SELECT 1
    FROM recibo_historico h
    WHERE h.id_recibo = recibo.id_recibo
  );

UPDATE recibo_historico
SET estado_pago = 'pendiente'
WHERE estado_pago <> 'pendiente';

DELETE FROM recibo r
WHERE r.fecha < CURRENT_DATE - INTERVAL '365 days'
  AND EXISTS (
    SELECT 1
    FROM recibo_historico h
    WHERE h.id_recibo = r.id_recibo
  );

COMMIT;
```

Comprobaciones:

```sql
SELECT COUNT(*) AS recibos_antes_delete
FROM recibo
WHERE fecha < CURRENT_DATE - INTERVAL '365 days';

SELECT COUNT(*) AS archivados
FROM recibo_historico;

SELECT COUNT(*) AS duplicados
FROM recibo_historico
GROUP BY id_recibo
HAVING COUNT(*) > 1;
```

`ROLLBACK` debe usarse si el conteo archivado no coincide con el conteo
insertado o si aparecen duplicados.

---

# Parte 3: Consultas en SQL

## Ejercicio 3.1: Consultas del proyecto propio

Los archivos equivalentes pueden guardarse bajo `consultas/` con numeración.
Las siguientes sentencias corresponden al esquema Neon.

### 01-02. Proyección, DISTINCT y orden

```sql
-- 01: Estados de pago sin repetir
SELECT DISTINCT estado_pago
FROM recibo
ORDER BY estado_pago;
```

```sql
-- 02: Condominios ordenados por nombre y dirección
SELECT nombre_condominio, direccion_condominio
FROM condominio
ORDER BY nombre_condominio ASC, direccion_condominio ASC;
```

### 03-05. Condiciones

```sql
-- 03: Nombres que contienen "esco" sin distinguir mayúsculas
SELECT nombre_condominio
FROM condominio
WHERE LOWER(nombre_condominio) LIKE '%esco%'
ORDER BY nombre_condominio;
```

```sql
-- 04: Recibos entre las fechas indicadas
SELECT no_recibo, fecha, estado_pago
FROM recibo
WHERE fecha BETWEEN DATE '2026-11-24' AND DATE '2026-11-27'
ORDER BY fecha, no_recibo;
```

```sql
-- 05: Estados permitidos y control de nulos
SELECT id_recibo, no_recibo, estado_pago,
       fecha_pago IS NULL AS sin_fecha_pago
FROM recibo
WHERE estado_pago IN ('pendiente', 'pagado')
  AND (fecha_pago IS NULL OR fecha_pago >= fecha::timestamp)
ORDER BY id_recibo;
```

### 06-07. Funciones agregadas

```sql
-- 06: Conteos y nulos
SELECT COUNT(*) AS recibos,
       COUNT(fecha_pago) AS fechas_pago,
       SUM((estado_pago = 'pagado')::int) AS pagados
FROM recibo;
```

```sql
-- 07: Total mínimo, máximo y promedio
SELECT MIN(monto_total) AS minimo,
       MAX(monto_total) AS maximo,
       AVG(monto_total) AS promedio
FROM "total pagado";
```

**Verificación real:** 4 recibos, 1 fecha de pago, 1 pagado y promedio
de `7177.25` en la tabla `total pagado`.

### 08-10. Agrupación

```sql
-- 08
SELECT estado_pago, COUNT(*) AS cantidad
FROM recibo
GROUP BY estado_pago
HAVING COUNT(*) >= 1
ORDER BY cantidad DESC, estado_pago;
```

```sql
-- 09
SELECT c.nombre_condominio,
       COUNT(r.id_recibo) AS recibos,
       SUM((r.estado_pago = 'pagado')::int) AS pagados
FROM condominio c
LEFT JOIN recibo r ON r.id_condominio = c.id_condominio
GROUP BY c.id_condominio, c.nombre_condominio
HAVING COUNT(r.id_recibo) > 0
ORDER BY recibos DESC, c.nombre_condominio;
```

```sql
-- 10
SELECT estado_pago, AVG(t.monto_total) AS promedio
FROM recibo r
JOIN "total pagado" t ON t.id_total = r.id_total
WHERE r.fecha >= DATE '2026-01-01'
GROUP BY estado_pago
HAVING AVG(t.monto_total) > 0
ORDER BY promedio DESC;
```

`WHERE` filtra antes de agrupar; `HAVING` filtra los grupos después del `GROUP BY`.

### 11-14. Reuniones

```sql
-- 11: Interna
SELECT r.no_recibo, c.nombre_condominio
FROM recibo r
JOIN condominio c ON c.id_condominio = r.id_condominio;
```

```sql
-- 12: Externa
SELECT c.nombre_condominio, COUNT(r.id_recibo) AS recibos
FROM condominio c
LEFT JOIN recibo r ON r.id_condominio = c.id_condominio
GROUP BY c.id_condominio, c.nombre_condominio;
```

```sql
-- 13: Tres tablas
SELECT c.nombre_condominio, e.nombre_edificio,
       d.numero_departamento
FROM condominio c
JOIN edificio e ON e.id_condominio = c.id_condominio
JOIN departamento d ON d.id_edificio = e.id_edificio;
```

```sql
-- 14: Tabla consigo misma
SELECT d1.numero_departamento AS departamento_1,
       d2.numero_departamento AS departamento_2
FROM departamento d1
JOIN departamento d2
  ON d1.id_edificio = d2.id_edificio
 AND d1.id_departamento < d2.id_departamento;
```

Con la reunión externa se conservan condominios sin recibos; la interna
los elimina.

### 15-16. Operaciones de conjuntos

```sql
-- 15
SELECT nombre_condominio AS valor
FROM condominio
WHERE EXISTS (
  SELECT 1 FROM recibo
  WHERE recibo.id_condominio = condominio.id_condominio
)
UNION
SELECT nombre_condominio
FROM condominio
WHERE nombre_condominio LIKE '%ESCOM%'
ORDER BY valor;
```

```sql
-- 16
SELECT nombre_inquilino FROM inquilino
EXCEPT
SELECT i.nombre_inquilino
FROM inquilino i
JOIN recibo r ON r.id_inquilino = i.id_inquilino;
```

### 17-19. Subconsultas en WHERE

```sql
-- 17: IN
SELECT no_recibo, estado_pago
FROM recibo
WHERE id_condominio IN (
  SELECT id_condominio
  FROM condominio
  WHERE nombre_condominio LIKE '%ESCOM%'
);
```

```sql
-- 18: Una fila
SELECT no_recibo, monto_total
FROM recibo r
JOIN "total pagado" t ON t.id_total = r.id_total
WHERE t.monto_total = (
  SELECT MAX(monto_total) FROM "total pagado"
);
```

```sql
-- 19: ALL
SELECT no_recibo
FROM recibo r
JOIN "total pagado" t ON t.id_total = r.id_total
WHERE t.monto_total >= ALL (
  SELECT monto_total FROM "total pagado"
);
```

### 20-21. Subconsultas derivadas

```sql
-- 20
SELECT d.nombre_condominio, d.recibos
FROM (
  SELECT c.nombre_condominio, COUNT(r.id_recibo) AS recibos
  FROM condominio c
  LEFT JOIN recibo r ON r.id_condominio = c.id_condominio
  GROUP BY c.id_condominio, c.nombre_condominio
) d
WHERE d.recibos >= 1;
```

```sql
-- 21
SELECT promedio.estado_pago, promedio.total
FROM (
  SELECT r.estado_pago, AVG(t.monto_total) AS total
  FROM recibo r
  JOIN "total pagado" t ON t.id_total = r.id_total
  GROUP BY r.estado_pago
) promedio
WHERE promedio.total > 0;
```

### 22-24. Subconsultas correlacionadas

```sql
-- 22: EXISTS
SELECT c.nombre_condominio
FROM condominio c
WHERE EXISTS (
  SELECT 1
  FROM recibo r
  WHERE r.id_condominio = c.id_condominio
);
```

```sql
-- 23: NOT EXISTS
SELECT c.nombre_condominio
FROM condominio c
WHERE NOT EXISTS (
  SELECT 1
  FROM recibo r
  WHERE r.id_condominio = c.id_condominio
);
```

```sql
-- 24: Todos los recibos pagados
SELECT c.nombre_condominio
FROM condominio c
WHERE EXISTS (
  SELECT 1 FROM recibo r
  WHERE r.id_condominio = c.id_condominio
)
AND NOT EXISTS (
  SELECT 1 FROM recibo r
  WHERE r.id_condominio = c.id_condominio
    AND r.estado_pago <> 'pagado'
);
```

### 25-27. Consultas analíticas

```sql
-- 25: WITH
WITH pagados AS (
  SELECT c.nombre_condominio, COUNT(r.id_recibo) AS cantidad
  FROM condominio c
  JOIN recibo r ON r.id_condominio = c.id_condominio
  WHERE r.estado_pago = 'pagado'
  GROUP BY c.id_condominio, c.nombre_condominio
)
SELECT * FROM pagados ORDER BY cantidad DESC, nombre_condominio;
```

```sql
-- 26: Ranking de montos
SELECT r.id_recibo, r.no_recibo, t.monto_total,
       RANK() OVER (ORDER BY t.monto_total DESC) AS puesto
FROM recibo r
JOIN "total pagado" t ON t.id_total = r.id_total;
```

```sql
-- 27: Acumulado por condominio
WITH resumen AS (
  SELECT c.nombre_condominio, r.id_recibo,
         t.monto_total
  FROM recibo r
  JOIN condominio c ON c.id_condominio = r.id_condominio
  JOIN "total pagado" t ON t.id_total = r.id_total
)
SELECT *,
       SUM(monto_total) OVER (
         PARTITION BY nombre_condominio
         ORDER BY id_recibo
         ROWS UNBOUNDED PRECEDING
       ) AS acumulado
FROM resumen
ORDER BY nombre_condominio, id_recibo;
```

## Ejercicio 3.2: Cuestionario 21–40

Estas sentencias son para el esquema `universidad_avanzada` descrito en
`Practoca 5.1.pdf`. Las sentencias que pueden empatar usan CTE y no toman
una sola fila con `LIMIT 1`.

```sql
-- 21
SELECT p.nombre || ' ' || p.apellido AS profesor,
       d.nombre AS departamento
FROM profesores p
LEFT JOIN departamentos d ON p.id_departamento = d.id_departamento
ORDER BY d.nombre, p.apellido;

-- 22
SELECT COUNT(DISTINCT i.matricula_estudiante) AS estudiantes
FROM inscripciones i
JOIN grupos g ON i.id_grupo = g.id_grupo
JOIN asignaturas a ON g.codigo_asignatura = a.codigo
JOIN departamentos d ON a.id_departamento = d.id_departamento
WHERE d.nombre = 'Ciencias de la Computación';

-- 23
SELECT a.nombre AS asignatura,
       pre.nombre AS prerequisito,
       p.obligatorio
FROM prerequisitos p
JOIN asignaturas a ON p.asignatura = a.codigo
JOIN asignaturas pre ON p.prerequisito = pre.codigo
ORDER BY a.nombre;

-- 24
SELECT COUNT(DISTINCT g.dni_profesor) AS profesores_tit
FROM grupos g
JOIN profesores p ON g.dni_profesor = p.DNI
WHERE p.categoria = 'TIT'
  AND g.semestre = '2024-1';

-- 25
SELECT COUNT(*) AS estudiantes
FROM estudiantes e
JOIN profesores p ON e.tutor_dni = p.DNI
JOIN departamentos d ON p.id_departamento = d.id_departamento
WHERE d.nombre = 'Matemáticas';

-- 26: incluye empates
WITH maximo AS (
  SELECT MAX(salario) AS salario
  FROM profesores
)
SELECT p.nombre || ' ' || p.apellido AS profesor, p.salario
FROM profesores p
JOIN maximo m ON p.salario = m.salario
ORDER BY profesor;

-- 27
SELECT COUNT(*) AS profesores
FROM profesores
WHERE salario > (SELECT AVG(salario) FROM profesores);

-- 28: incluye empates
WITH maximo AS (
  SELECT MAX(promedio) AS promedio
  FROM estudiantes
)
SELECT e.nombre || ' ' || e.apellido AS estudiante, e.promedio
FROM estudiantes e
JOIN maximo m ON e.promedio = m.promedio
ORDER BY estudiante;

-- 29
SELECT COUNT(*) AS asignaturas
FROM asignaturas
WHERE (creditos_teoria + creditos_practica) >
      (SELECT AVG(creditos_teoria + creditos_practica)
       FROM asignaturas);

-- 30: incluye empates
WITH maximo AS (
  SELECT MAX(presupuesto) AS presupuesto
  FROM departamentos
)
SELECT d.nombre, d.presupuesto
FROM departamentos d
JOIN maximo m ON d.presupuesto = m.presupuesto
ORDER BY d.nombre;

-- 31: incluye empates
WITH conteos AS (
  SELECT d.id_departamento, d.nombre,
         COUNT(p.DNI) AS cantidad
  FROM departamentos d
  LEFT JOIN profesores p ON p.id_departamento = d.id_departamento
  GROUP BY d.id_departamento, d.nombre
),
maximo AS (
  SELECT MAX(cantidad) AS cantidad FROM conteos
)
SELECT c.nombre, c.cantidad
FROM conteos c
JOIN maximo m ON c.cantidad = m.cantidad
ORDER BY c.nombre;

-- 32: incluye empates
WITH conteos AS (
  SELECT p.DNI,
         p.nombre || ' ' || p.apellido AS profesor,
         COUNT(*) AS grupos
  FROM grupos g
  JOIN profesores p ON g.dni_profesor = p.DNI
  WHERE g.semestre = '2024-1'
  GROUP BY p.DNI, p.nombre, p.apellido
),
maximo AS (
  SELECT MAX(grupos) AS grupos FROM conteos
)
SELECT c.profesor, c.grupos
FROM conteos c
JOIN maximo m ON c.grupos = m.grupos
ORDER BY c.profesor;

-- 33
SELECT p.nombre || ' ' || p.apellido AS tutor,
       COUNT(e.matricula) AS estudiantes
FROM profesores p
JOIN estudiantes e ON e.tutor_dni = p.DNI
GROUP BY p.DNI, p.nombre, p.apellido
HAVING COUNT(e.matricula) > 2
ORDER BY estudiantes DESC, tutor;

-- 34
SELECT AVG(calificacion_final) AS promedio_final_aprobados
FROM inscripciones
WHERE estado = 'Aprobado';

-- 35
SELECT nivel, COUNT(*) AS cantidad
FROM asignaturas
GROUP BY nivel
ORDER BY CASE nivel
           WHEN 'Básico' THEN 1
           WHEN 'Intermedio' THEN 2
           WHEN 'Avanzado' THEN 3
           WHEN 'Especialización' THEN 4
           ELSE 5
         END;

-- 36: inscritos es la cifra oficial
SELECT COUNT(*) AS grupos_llenos_o_sobrecupo
FROM grupos
WHERE inscritos >= cupo;

-- 37
SELECT COUNT(*) AS sin_prerequisitos
FROM asignaturas a
WHERE NOT EXISTS (
  SELECT 1
  FROM prerequisitos p
  WHERE p.asignatura = a.codigo
);

-- 38
SELECT COUNT(*) AS profesores_sin_grupos
FROM profesores p
WHERE NOT EXISTS (
  SELECT 1
  FROM grupos g
  WHERE g.dni_profesor = p.DNI
    AND g.semestre = '2024-1'
);

-- 39
SELECT COUNT(*) AS estudiantes
FROM estudiantes
WHERE promedio >
      (SELECT AVG(promedio) FROM estudiantes);

-- 40: incluye empates
WITH conteos AS (
  SELECT a.codigo, a.nombre, COUNT(*) AS inscripciones
  FROM inscripciones i
  JOIN grupos g ON i.id_grupo = g.id_grupo
  JOIN asignaturas a ON g.codigo_asignatura = a.codigo
  WHERE g.semestre = '2024-1'
  GROUP BY a.codigo, a.nombre
),
maximo AS (
  SELECT MAX(inscripciones) AS inscripciones
  FROM conteos
)
SELECT c.codigo, c.nombre, c.inscripciones
FROM conteos c
JOIN maximo m ON c.inscripciones = m.inscripciones
ORDER BY c.codigo;
```

Estas preguntas requieren ejecutar `universidad_avanzada` en el gestor
correspondiente. No se reportan resultados ficticios.

## Ejercicio 3.3: Rendimiento

Se crea una tabla de prueba con al menos cien mil renglones:

```sql
CREATE TABLE IF NOT EXISTS recibo_rendimiento (
  id_recibo bigint GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  no_recibo varchar(20) NOT NULL,
  id_condominio integer NOT NULL,
  estado_pago varchar(10) NOT NULL,
  fecha date NOT NULL,
  monto_total numeric(12,2) NOT NULL
);

INSERT INTO recibo_rendimiento
  (no_recibo, id_condominio, estado_pago, fecha, monto_total)
SELECT
  lpad((g * 1)::text, 8, '0'),
  1 + ((g - 1) % 1000),
  CASE WHEN g % 5 = 0 THEN 'pagado' ELSE 'pendiente' END,
  DATE '2024-01-01' + ((g % 1000) || ' days')::interval,
  ((g % 10000) / 100.0)::numeric(12,2)
FROM generate_series(1, 100000) AS g;

ANALYZE recibo_rendimiento;
```

Consulta de filtro:

```sql
SELECT no_recibo, monto_total
FROM recibo_rendimiento
WHERE estado_pago = 'pagado'
  AND id_condominio = 731
ORDER BY monto_total DESC;
```

Plan antes del índice:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT no_recibo, monto_total
FROM recibo_rendimiento
WHERE estado_pago = 'pagado'
  AND id_condominio = 731;
```

Crear el índice y actualizar estadísticas:

```sql
CREATE INDEX idx_recibo_rendimiento_estado_condominio
ON recibo_rendimiento (estado_pago, id_condominio);

ANALYZE recibo_rendimiento;
```

Plan después del índice:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT no_recibo, monto_total
FROM recibo_rendimiento
WHERE estado_pago = 'pagado'
  AND id_condominio = 731;
```

Renglón de medición:

| Medida | Sin índice | Con índice |
|---|---|---|
| Operador esperado | `Seq Scan` | `Bitmap Index Scan` o `Index Scan` |
| Tiempo real | Ejecutar y pegar | Ejecutar y pegar |
| Tamaño del índice | — | Consultar `pg_relation_size` |

Consulta que no aprovecha el índice:

```sql
SELECT no_recibo
FROM recibo_rendimiento
WHERE LOWER(estado_pago) = 'pagado';
```

PostgreSQL no puede usar eficientemente el índice sobre `estado_pago` porque
aplica una función a la columna. Además, el índice compuesto no es útil si se
filtra únicamente por `monto_total` o por `fecha`.

## Ejercicio 3.4: Almacén asignado

No se necesita inventar diferencias con un tablero cuando no existe un tablero
asignado en el repositorio actual. El almacén se representa con las dimensiones
condominio, edificio y estado de pago.

```sql
-- Acumulado de montos por condominio
WITH resumen AS (
  SELECT c.nombre_condominio,
         r.fecha,
         SUM(t.monto_total) AS monto
  FROM recibo r
  JOIN condominio c ON c.id_condominio = r.id_condominio
  JOIN "total pagado" t ON t.id_total = r.id_total
  GROUP BY c.nombre_condominio, r.fecha
)
SELECT *,
       SUM(monto) OVER (
         PARTITION BY nombre_condominio
         ORDER BY fecha
         ROWS UNBOUNDED PRECEDING
       ) AS acumulado
FROM resumen
ORDER BY nombre_condominio, fecha;
```

```sql
-- Ranking de estados por monto
WITH estados AS (
  SELECT r.estado_pago, SUM(t.monto_total) AS monto
  FROM recibo r
  JOIN "total pagado" t ON t.id_total = r.id_total
  GROUP BY r.estado_pago
)
SELECT *,
       RANK() OVER (ORDER BY monto DESC) AS puesto
FROM estados
ORDER BY puesto;
```

```sql
-- Recibos por edificio
SELECT e.nombre_edificio,
       COUNT(r.id_recibo) AS recibos,
       SUM(t.monto_total) AS monto
FROM recibo r
JOIN departamento d ON d.id_departamento = r.id_departamento
JOIN edificio e ON e.id_edificio = d.id_edificio
JOIN "total pagado" t ON t.id_total = r.id_total
GROUP BY e.id_edificio, e.nombre_edificio
ORDER BY monto DESC;
```

---

# Comandos de ejecución

Desde la raíz del proyecto:

```powershell
npm ci
npm --prefix back ci
npm --prefix back run db:migrate
```

Para iniciar el backend y el frontend:

```powershell
npm start
```

Para comprobar los conteos y ejecutar consultas desde PowerShell:

```powershell
Push-Location back
node .\migrateNeon.js
Pop-Location
```

---

# Declaración sobre herramientas de IA

Las consultas y la estructura de este documento fueron elaboradas con apoyo de
una inteligencia artificial generativa. Los datos y comprobaciones marcados
como reales fueron obtenidos de la base Neon configurada en el proyecto.
