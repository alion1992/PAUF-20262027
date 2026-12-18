# Consultas nativas SELECT con Spring Data JPA

## 1. ¿Qué es una consulta nativa?

Spring Data JPA permite ejecutar consultas SQL directamente contra la base de datos mediante `@Query`.

Por defecto, `@Query` utiliza JPQL, que trabaja con entidades y sus atributos. Para ejecutar SQL nativo debemos indicar `nativeQuery = true`.

```java
@Query(value = "SELECT * FROM clientes", nativeQuery = true)
List<Cliente> obtenerTodos();
```

En una consulta nativa:
- Se utilizan los nombres reales de las tablas y columnas.
- Se escribe SQL propio del gestor de bases de datos.
- El resultado puede mapearse a una entidad o a una proyección compatible.

> Los ejemplos utilizan PostgreSQL y las tablas `clientes` y `direcciones`. Adapta los nombres de tablas, columnas y claves foráneas a tu proyecto.

## 2. Consulta SELECT básica

Obtener todos los clientes:

```java
@Query(value = "SELECT * FROM clientes", nativeQuery = true)
List<Cliente> obtenerTodos();
```

Obtener solo algunas columnas:

```sql
SELECT nombre, apellidos
FROM clientes;
```

Si queremos devolver una entidad `Cliente`, normalmente debemos seleccionar las columnas necesarias para que JPA pueda construirla correctamente. Para seleccionar solo algunas columnas es preferible utilizar una proyección o DTO.

## 3. Consultas con parámetros

Podemos incluir parámetros utilizando `:nombreParametro` y asociarlos con `@Param`.

```java
@Query(value = """
        SELECT *
        FROM clientes
        WHERE nombre = :nombre
        """, nativeQuery = true)
List<Cliente> buscarPorNombre(@Param("nombre") String nombre);
```

Llamada desde el servicio:

```java
List<Cliente> clientes = clienteRepository.buscarPorNombre("Ana");
```

También podemos combinar varios parámetros:

```java
@Query(value = """
        SELECT *
        FROM clientes
        WHERE nombre = :nombre
          AND apellidos = :apellidos
        """, nativeQuery = true)
List<Cliente> buscarPorNombreYApellidos(
        @Param("nombre") String nombre,
        @Param("apellidos") String apellidos
);
```

## 4. Consultas con LIKE

`LIKE` permite buscar coincidencias parciales.

```java
@Query(value = """
        SELECT *
        FROM clientes
        WHERE nombre LIKE CONCAT('%', :nombre, '%')
        """, nativeQuery = true)
List<Cliente> buscarPorNombreConteniendo(@Param("nombre") String nombre);
```

En PostgreSQL también podemos utilizar `ILIKE` para no distinguir entre mayúsculas y minúsculas:

```java
@Query(value = """
        SELECT *
        FROM clientes
        WHERE nombre ILIKE CONCAT('%', :nombre, '%')
        """, nativeQuery = true)
List<Cliente> buscarPorNombreIgnorandoMayusculas(
        @Param("nombre") String nombre
);
```

## 5. Consultas con operadores

Operadores habituales de SQL:

- `=`: igual.
- `<>`: distinto.
- `>` y `<`: mayor y menor que.
- `>=` y `<=`: mayor o igual y menor o igual.
- `BETWEEN`: dentro de un intervalo.
- `IN`: pertenece a una lista.
- `IS NULL`: valor nulo.
- `IS NOT NULL`: valor no nulo.

Ejemplo: buscar clientes cuyo identificador sea mayor que un valor:

```java
@Query(value = """
        SELECT *
        FROM clientes
        WHERE id > :id
        """, nativeQuery = true)
List<Cliente> buscarConIdMayorQue(@Param("id") Long id);
```

Buscar clientes cuyo teléfono no sea nulo:

```java
@Query(value = """
        SELECT *
        FROM clientes
        WHERE num_telefono IS NOT NULL
        """, nativeQuery = true)
List<Cliente> buscarConTelefono();
```

## 6. Consultas con ORDER BY

Podemos ordenar los resultados mediante `ORDER BY`.

```java
@Query(value = """
        SELECT *
        FROM clientes
        ORDER BY nombre ASC
        """, nativeQuery = true)
List<Cliente> obtenerOrdenadosPorNombre();
```

Orden descendente:

```sql
SELECT *
FROM clientes
ORDER BY apellidos DESC;
```

- `ASC`: orden ascendente.
- `DESC`: orden descendente.

## 7. Consultas con JOIN

Las consultas nativas permiten relacionar tablas utilizando las cláusulas `JOIN` de SQL.

Imaginemos que `clientes` contiene una clave foránea `direccion_id` que apunta a `direcciones.id`.

Obtener clientes junto con los datos de su dirección:

```sql
SELECT c.nombre,
       c.apellidos,
       d.ciudad,
       d.calle,
       d.pais
FROM clientes c
INNER JOIN direcciones d
        ON c.direccion_id = d.id;
```

Buscar clientes de una ciudad concreta y devolver entidades `Cliente`:

```java
@Query(value = """
        SELECT c.*
        FROM clientes c
        INNER JOIN direcciones d
                ON c.direccion_id = d.id
        WHERE d.ciudad = :ciudad
        """, nativeQuery = true)
List<Cliente> buscarClientesPorCiudad(
        @Param("ciudad") String ciudad
);
```

Un `LEFT JOIN` conserva todas las filas de la tabla de la izquierda, aunque no exista una dirección relacionada:

```sql
SELECT c.*
FROM clientes c
LEFT JOIN direcciones d
       ON c.direccion_id = d.id;
```

- `INNER JOIN`: devuelve las filas que tienen coincidencia en ambas tablas.
- `LEFT JOIN`: devuelve todas las filas de la tabla izquierda y, si existe, la información relacionada de la derecha.

## 8. Funciones de agrupación

Funciones habituales:
- `COUNT()`: cuenta registros.
- `SUM()`: suma valores.
- `AVG()`: calcula la media.
- `MAX()`: obtiene el valor máximo.
- `MIN()`: obtiene el valor mínimo.

Contar todos los clientes:

```java
@Query(value = "SELECT COUNT(*) FROM clientes", nativeQuery = true)
long contarClientes();
```

Contar clientes que tienen teléfono:

```java
@Query(value = """
        SELECT COUNT(*)
        FROM clientes
        WHERE num_telefono IS NOT NULL
        """, nativeQuery = true)
long contarClientesConTelefono();
```

Obtener el número de clientes por ciudad:

```sql
SELECT d.ciudad,
       COUNT(c.id) AS total_clientes
FROM clientes c
INNER JOIN direcciones d
        ON c.direccion_id = d.id
GROUP BY d.ciudad;
```

Filtrar grupos con `HAVING`:

```sql
SELECT d.ciudad,
       COUNT(c.id) AS total_clientes
FROM clientes c
INNER JOIN direcciones d
        ON c.direccion_id = d.id
GROUP BY d.ciudad
HAVING COUNT(c.id) > 2;
```

> Las consultas que devuelven columnas agregadas o combinaciones de columnas no deben mapearse directamente a `Cliente`. Para estos resultados utiliza una proyección o un DTO.

## 9. Consultas con LIMIT y OFFSET

En PostgreSQL podemos limitar el número de resultados y saltar registros.

Obtener los cinco primeros clientes:

```sql
SELECT *
FROM clientes
ORDER BY id
LIMIT 5;
```

Saltar los cinco primeros y obtener los cinco siguientes:

```sql
SELECT *
FROM clientes
ORDER BY id
LIMIT 5 OFFSET 5;
```

También podemos utilizar paginación con Spring Data JPA mediante `Pageable`:

```java
@Query(
    value = "SELECT * FROM clientes ORDER BY id",
    countQuery = "SELECT COUNT(*) FROM clientes",
    nativeQuery = true
)
Page<Cliente> obtenerClientesPaginados(Pageable pageable);
```

El método recibe un objeto `Pageable` y devuelve una página de resultados. `countQuery` permite calcular el total de registros.

## 10. Devolver resultados parciales: proyecciones

Cuando una consulta selecciona solo algunas columnas, no siempre interesa recuperar una entidad completa. Podemos utilizar una proyección basada en una interfaz.

Crear `ClienteResumen.java`:

```java
public interface ClienteResumen {
    String getNombre();
    String getApellidos();
}
```

En el repositorio:

```java
@Query(value = """
        SELECT nombre AS nombre,
               apellidos AS apellidos
        FROM clientes
        """, nativeQuery = true)
List<ClienteResumen> obtenerResumenClientes();
```

Los alias de las columnas deben coincidir con las propiedades que Spring Data necesita asociar a los métodos de la proyección.

## 11. JPQL frente a SQL nativo

| Característica | JPQL | SQL nativo |
|---|---|---|
| Trabaja con | Entidades | Tablas |
| Utiliza | Atributos Java | Columnas SQL |
| Nombre de tabla | Nombre de entidad | Nombre real de tabla |
| Relaciones | Propiedades de entidades | Claves y JOIN SQL |
| Dependencia del gestor | Menor | Puede ser mayor |
| Anotación | `@Query` | `@Query(nativeQuery = true)` |

Ejemplo JPQL:

```java
@Query("SELECT c FROM Cliente c WHERE c.nombre = :nombre")
List<Cliente> buscar(@Param("nombre") String nombre);
```

El mismo ejemplo con SQL nativo:

```java
@Query(value = """
        SELECT *
        FROM clientes
        WHERE nombre = :nombre
        """, nativeQuery = true)
List<Cliente> buscar(@Param("nombre") String nombre);
```

## 12. Buenas prácticas

1. Utiliza parámetros (`:parametro`) en lugar de concatenar valores directamente en el SQL.
2. Selecciona únicamente las columnas que necesitas cuando trabajes con proyecciones.
3. No intentes mapear resultados agregados a una entidad si no tienen su estructura.
4. Utiliza alias claros cuando devuelvas proyecciones.
5. Comprueba los nombres reales de las tablas, columnas y claves foráneas.
6. Recuerda que las consultas nativas pueden depender de características específicas de PostgreSQL u otro gestor.
7. Utiliza JPQL cuando sea suficiente y reserva SQL nativo para los casos en los que necesites SQL directamente.

---

**Idea clave:** con `@Query(nativeQuery = true)` podemos aprovechar SQL desde los repositorios de Spring Data JPA, manteniendo la integración con el resto de la aplicación Spring Boot.
