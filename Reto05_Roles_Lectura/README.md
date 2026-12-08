# Reto 5 · Roles y privilegios mínimos en MySQL

0377 · ASGBD · 2.º ASIR

## Metadatos del operador

| Campo | Valor |
|-------|-------|
| Alumno/a | Manuel Blesa Estepa |
| Usuario de GitHub | @Manuel78945 |
| Equipo del Proyecto Integrado | 6 |
| IP de la VM (servidor de laboratorio) | 192.168.198.141 |
| IP del PC físico (cliente) | 192.168.198.1 (DESKTOP-RALBMFC) |
| Versión de MySQL | 8.4.13 |
| Cliente | DBeaver 26.3.0 |
| Cuenta administrativa usada | admin_udit |
| Fecha | 08/12/2026 |

## Scripts

- [`sql/01_biblioteca_lab.sql`](sql/01_biblioteca_lab.sql): base y tabla de laboratorio.
- [`sql/02_rol_usuario.sql`](sql/02_rol_usuario.sql): rol de lectura y cuenta de servicio.
- [`sql/03_pruebas.sql`](sql/03_pruebas.sql): verificación y pruebas de permisos.

Los scripts se ejecutan en ese orden. El 01 y el 02 con la cuenta administrativa y el 03 con la conexión de `biblioteca_app`.

---

## 1. Finalidad de la base y la tabla

`biblioteca_lab` es una base de laboratorio independiente de `proyecto_udit`, que no se ha modificado.
Simula el catálogo de materiales de una biblioteca de aula que consulta una aplicación de ejemplo.

La tabla `materiales` tiene tres columnas: `id` (clave primaria autoincremental), `nombre` y `categoria`.
Contiene 4 registros de prueba:

| id | nombre | categoria |
|----|--------|-----------|
| 1 | Portátil de aula | Informática |
| 2 | Cable HDMI | Accesorios |
| 3 | Proyector | Audiovisual |
| 4 | Ratón inalámbrico | Informática |

Comprobación con `admin_udit`: `SHOW DATABASES LIKE 'biblioteca_lab'` y `SELECT * FROM biblioteca_lab.materiales` devuelven las 4 filas.

![Tabla y datos](images/01_tabla_datos.jpg)

## 2. Rol y privilegio concedido

```sql
CREATE ROLE IF NOT EXISTS 'rol_biblioteca_lectura';
GRANT SELECT ON biblioteca_lab.materiales TO 'rol_biblioteca_lectura';
SHOW GRANTS FOR 'rol_biblioteca_lectura';
```

El rol `rol_biblioteca_lectura` tiene un único privilegio: `SELECT` sobre `biblioteca_lab.materiales`.
Se concede sobre la tabla concreta y no sobre toda la base (`biblioteca_lab.*`), aplicando el principio
de **mínimo privilegio**: la aplicación solo necesita leer el catálogo.

Resultado de `SHOW GRANTS FOR 'rol_biblioteca_lectura'`:

```
GRANT USAGE ON *.* TO `rol_biblioteca_lectura`@`%`
GRANT SELECT ON `biblioteca_lab`.`materiales` TO `rol_biblioteca_lectura`@`%`
```

`USAGE` significa que no tiene ningún privilegio global, solo el `SELECT` sobre la tabla.

![Grants del rol](images/02_rol_grants.jpg)

## 3. Usuario, host y asignación del rol

```sql
CREATE USER 'biblioteca_app'@'192.168.198.1' IDENTIFIED BY '********';
GRANT 'rol_biblioteca_lectura' TO 'biblioteca_app'@'192.168.198.1';
SET DEFAULT ROLE 'rol_biblioteca_lectura' TO 'biblioteca_app'@'192.168.198.1';
```

- **Usuario:** `biblioteca_app` (cuenta de servicio independiente).
- **Host:** `192.168.198.1`, la IP del PC físico desde el que conecta DBeaver. Se restringe al cliente,
  siguiendo el mismo criterio que en el Reto 4, para que la cuenta no pueda usarse desde otros equipos. No se usa `%`.
- **Rol:** se le asigna `rol_biblioteca_lectura` y se marca como rol por defecto con `SET DEFAULT ROLE`,
  para que se active automáticamente al iniciar sesión.
- La cuenta **no tiene privilegios directos**: todo lo que puede hacer lo obtiene del rol.
- La contraseña no se incluye en el repositorio.

Resultado de `SHOW GRANTS FOR 'biblioteca_app'@'192.168.198.1' USING 'rol_biblioteca_lectura'`:

```
GRANT USAGE ON *.* TO `biblioteca_app`@`192.168.198.1`
GRANT SELECT ON `biblioteca_lab`.`materiales` TO `biblioteca_app`@`192.168.198.1`
GRANT `rol_biblioteca_lectura`@`%` TO `biblioteca_app`@`192.168.198.1`
```

Con `USING` se ve el privilegio que la cuenta hereda del rol. Sin `USING` solo aparecerían el `USAGE` y la asignación del rol.

![Usuario y asignación del rol](images/03_usuario_rol.jpg)

## 4. Conexión desde DBeaver y verificación

Se creó una conexión nueva en DBeaver (`MySQL@192.168.198.141`) con el usuario `biblioteca_app` contra
`192.168.198.141:3306`, con `biblioteca_lab` como base por defecto. La prueba de conexión da
**Conectado** contra MySQL 8.4.13. No se usó la conexión administrativa para las pruebas.

![Conexión DBeaver](images/04_conexion_dbeaver.jpg)

```sql
SELECT CURRENT_USER();
SELECT CURRENT_ROLE();
SHOW GRANTS;
```

| Comprobación | Resultado |
|--------------|-----------|
| `SELECT CURRENT_USER();` | `biblioteca_app@192.168.198.1` |
| `SELECT CURRENT_ROLE();` | `` `rol_biblioteca_lectura`@`%` `` |
| `SHOW GRANTS;` | `USAGE`, `SELECT` sobre `biblioteca_lab.materiales` y el rol asignado |

La cuenta y el rol activo son los esperados. El `@%` del rol es normal: los roles se crean con host `%` por defecto.
Como el rol ya está activo en la sesión, `SHOW GRANTS` muestra directamente el `SELECT` que aporta.

![CURRENT_USER](images/05_current_user.jpg)

![CURRENT_ROLE](images/06_current_role.jpg)

![SHOW GRANTS](images/07_show_grants.jpg)

## 5. Pruebas de permisos

Todas las pruebas se ejecutaron con la conexión de `biblioteca_app`, una a una.

| Operación | Esperado | Obtenido |
|-----------|----------|----------|
| `SELECT * FROM biblioteca_lab.materiales;` | Permitido | ✅ Devuelve las 4 filas |
| `INSERT ... VALUES ('Tablet', 'Informática');` | Denegado | ✅ `Error 1142: INSERT command denied` |
| `UPDATE ... SET categoria='Prueba' WHERE id=1;` | Denegado | ✅ `Error 1142: UPDATE command denied` |
| `DELETE ... WHERE id=1;` | Denegado | ✅ `Error 1142: DELETE command denied` |

La cuenta puede leer el catálogo, pero no puede insertar, modificar ni borrar datos.

![SELECT permitido](images/08_select_ok.jpg)

![INSERT denegado](images/09_insert_denegado.jpg)

![UPDATE denegado](images/10_update_denegado.jpg)

![DELETE denegado](images/11_delete_denegado.jpg)

## 6. Incidencias y soluciones

| Incidencia | Causa | Solución |
|------------|-------|----------|
| `Error 1146: Table 'biblioteca_lab.materiales' doesn't exist` al ejecutar el script del rol | Se ejecutó el script 02 antes de crear la base y la tabla. MySQL no permite conceder privilegios sobre una tabla inexistente. | Ejecutar los scripts en orden: primero `01_biblioteca_lab.sql` y después `02_rol_usuario.sql`. |
| `Error 1396: Operation CREATE USER failed for 'biblioteca_app'@'192.168.198.1'` | El usuario ya existía de un intento anterior. | Se redefinió la contraseña con `ALTER USER` (no incluida en el repositorio). Para que el script sea repetible, se puede añadir `DROP USER IF EXISTS` antes del `CREATE USER`. |
| `Access denied for user 'biblioteca_app'@'192.168.198.1' to database 'proyecto_udit'` al crear la conexión | DBeaver tenía `proyecto_udit` como base por defecto en la conexión nueva. | Se cambió la base por defecto a `biblioteca_lab`. No se concedieron privilegios adicionales. El error confirma que la cuenta no tiene acceso fuera de su ámbito. |
| En los errores 1142 el host aparece como `DESKTOP-RALBMFC` en vez de `192.168.198.1` | MySQL muestra en el mensaje el nombre del PC cliente, resuelto a partir de su IP. | No es un error. La cuenta autenticada es `biblioteca_app@192.168.198.1`, como confirman `CURRENT_USER()` y `SHOW GRANTS`. |

## Checklist

- [x] `biblioteca_lab` creada y tabla/datos preparados.
- [x] Rol creado y con únicamente `SELECT` sobre la tabla.
- [x] Usuario independiente creado con host restringido.
- [x] Rol asignado y predeterminado.
- [x] Conexión independiente verificada.
- [x] `CURRENT_ROLE()` y `SHOW GRANTS` comprobados.
- [x] `SELECT` funciona.
- [x] `INSERT`, `UPDATE` y `DELETE` denegados.
- [x] Documentación y capturas propias añadidas.

## Conclusión

Se ha podido separar la cuenta de servicio de los privilegios que necesita y ahora no tiene
permisos propios sino que los consigue del rol `rol_biblioteca_lectura`, que solo le permite hacer `SELECT` sobre una tabla.
Las ventajas de esto son:

- Si hay que cambiar permisos, basta con modificar el rol y afecta a todas las cuentas que lo tengan.
- Aunque la cuenta se viera comprometida, no podría alterar ni borrar datos.
- La cuenta solo puede conectarse desde el equipo cliente autorizado.