# Backup y Restore de Chinook con PostgreSQL y Docker Compose

## Arquitectura usada

Se utiliza un contenedor de PostgreSQL levantado con Docker Compose. La informacion de la base de datos se persiste en un volumen llamado `postgres18-cluster-data`. El archivo `backups/Chinook_PostgreSql.sql` se copia al contenedor y luego se restaura con `psql`.

## Archivos del proyecto

- `docker-compose.yml`: define el contenedor de PostgreSQL.
- `backups/Chinook_PostgreSql.sql`: script SQL de backup/restore de Chinook.

## Que es backup y que es restore

- `Backup`: copia de seguridad de una base de datos para poder recuperarla si ocurre una perdida, error o incidente.
- `Restore`: proceso de restaurar una base de datos a partir de un archivo de respaldo.

## Pasos de ejecucion

1. Levantar el contenedor:

```powershell
docker compose up -d
```

2. Verificar que el contenedor este activo:

```powershell
docker ps
```

3. Copiar el archivo SQL al contenedor:

```powershell
docker cp .\backups\Chinook_PostgreSql.sql backup-restore-db:/tmp/Chinook_PostgreSql.sql
```

4. Ingresar al contenedor:

```powershell
docker exec -it backup-restore-db sh
```

5. Ejecutar el restore:

```sh
psql -U postgres -f /tmp/Chinook_PostgreSql.sql
```

6. Validar que la base fue restaurada:

```sh
psql -U postgres -d chinook -c "\dt"
psql -U postgres -d chinook -c "SELECT COUNT(*) AS total_artists FROM artist;"
psql -U postgres -d chinook -c "SELECT COUNT(*) AS total_tracks FROM track;"
```

## Resultado esperado

El script crea la base de datos `chinook`, crea sus tablas y carga datos. Como validacion, deben mostrarse tablas como `artist`, `album`, `track`, `customer`, `invoice` y resultados con conteos mayores a cero.

## Recomendacion para repetir la prueba limpia

Si necesitas grabar desde cero y el volumen ya tiene datos anteriores, puedes detener y borrar contenedores y volumenes antes de volver a levantar todo:

```powershell
docker compose down -v
docker compose up -d
```

## Evidencia sugerida para el repositorio

- Captura de `docker ps`
- Captura del restore ejecutado con `psql`
- Captura de `\dt` o de una consulta `SELECT`

## Enlace del video

Agregar aqui el enlace publico de Google Drive antes de entregar.
