# Auditoría y eliminación lógica en base de datos

## Alcance

Convención obligatoria para toda tabla que cada proyecto derivado agregue a `database.sql`, a sus migraciones y a sus mapeos EF Core. El template no crea tablas; esta spec define cómo deben construirse.

## Columnas de auditoría

Toda tabla incluye por defecto estas columnas, con nombres en inglés y `snake_case`:

| Columna | Tipo PostgreSQL | Nulo | Uso |
| --- | --- | --- | --- |
| `created_by` | Tipo del identificador de usuario del proyecto | No | Usuario que creó el registro. |
| `created_at` | `timestamptz` | No, `DEFAULT now()` | Fecha y hora de creación. |
| `updated_by` | Tipo del identificador de usuario del proyecto | Sí | Último usuario que actualizó el registro. |
| `updated_at` | `timestamptz` | Sí | Fecha y hora de la última actualización. |
| `deleted_by` | Tipo del identificador de usuario del proyecto | Sí | Usuario que eliminó lógicamente el registro. |
| `deleted_at` | `timestamptz` | Sí | Fecha y hora de la eliminación lógica. |
| `status` | `boolean` | No, `DEFAULT true` | `true` = activo; `false` = inactivo (eliminado lógicamente). |

- Las columnas `*_by` usan el mismo tipo en todas las tablas del proyecto, definido según su mecanismo de identidad.
- Las vistas SQL pueden omitir estas columnas cuando no las necesiten; las tablas no.

## Eliminación lógica

- Nunca eliminar físicamente: prohibido `DELETE`, `TRUNCATE`, `ON DELETE CASCADE` y, en EF Core, `Remove`, `RemoveRange` o `ExecuteDelete`.
- Eliminar significa actualizar el registro con `status = false`, `deleted_by` y `deleted_at`.
- Crear registra `created_by` y `created_at`; cada actualización registra `updated_by` y `updated_at`.
- Las consultas de negocio devuelven solo registros con `status = true`, salvo que una spec del módulo indique lo contrario.
- Las restricciones de unicidad que deban ignorar registros inactivos se definen como índices únicos parciales (`WHERE status`).

## Aceptación

1. Cada tabla de `database.sql` contiene las siete columnas con los nombres, tipos y nulabilidad indicados.
2. Los mapeos EF Core de cada entidad incluyen las columnas de auditoría.
3. Una eliminación desde la API deja el registro en la base con `status = false`, `deleted_by` y `deleted_at` asignados.
4. Ningún código, script SQL ni restricción realiza eliminación física.
5. Un registro inactivo no aparece en consultas de negocio predeterminadas.

