# Modelos en Spring Boot: JPA, propiedades y relaciones

En esta sección vamos a aprender a representar la información de una
aplicación mediante clases Java. Utilizaremos **JPA** para mapear esas
clases con tablas de una base de datos relacional y **Hibernate** como
implementación habitual de JPA en Spring Boot.

## 1. ¿Qué es un modelo?

Un modelo es una clase Java que representa una entidad de nuestra
aplicación y que normalmente se corresponde con una tabla de la base de
datos.

Por ejemplo, en una aplicación de movilidad podemos tener:

-   `Usuario`: almacena los datos de los usuarios.
-   `Registro`: almacena las entradas y salidas.
-   `Vehiculo`: almacena los vehículos disponibles.

La idea general es:

``` mermaid
flowchart TB
    A["Clase Java: Usuario<br/>Usuario.java"] <-->|"JPA / Hibernate"| B[("Tabla: usuarios<br/>id · nombre · email · password")]
```

Cuando guardamos un objeto mediante JPA, Hibernate genera las
operaciones SQL necesarias. De esta forma trabajamos principalmente con
objetos Java y no tenemos que escribir manualmente todas las consultas
SQL.

## 2. Crear nuestro primer modelo

Los modelos suelen organizarse en un paquete llamado `model`.

``` text
src/
└── main/
    └── java/
        └── vdg/marcha/puertollano/
            ├── controller/
            ├── service/
            ├── repository/
            ├── model/
            │   └── Usuario.java
            └── PuertollanoApplication.java
```

Ejemplo de `Usuario.java`:

``` java
package vdg.marcha.puertollano.model;

import jakarta.persistence.*;
import lombok.Data;

@Entity
@Table(name = "usuarios")
@Data
public class Usuario {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;
    private String email;
    private String password;
}
```

### 2.1. `@Entity`

Indica que la clase es una entidad que JPA debe gestionar. Normalmente
se corresponde con una tabla de la base de datos.

``` java
@Entity
public class Usuario {
}
```

### 2.2. `@Table`

Permite personalizar el nombre de la tabla y otras características.

``` java
@Entity
@Table(name = "usuarios")
public class Usuario {
}
```

Si no indicamos `@Table`, JPA utiliza por defecto el nombre de la
entidad para determinar el nombre de la tabla.

También podemos indicar el esquema o restricciones:

``` java
@Table(
    name = "usuarios",
    schema = "public",
    uniqueConstraints = {
        @UniqueConstraint(columnNames = "email")
    }
)
```

### 2.3. `@Id`

Identifica el atributo que será la clave primaria (*Primary Key*).

``` java
@Id
private Long id;
```

Toda entidad JPA debe tener una clave primaria.

### 2.4. `@GeneratedValue`

Indica cómo se genera el identificador.

``` java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

  -----------------------------------------------------------------------
  Estrategia                          Funcionamiento
  ----------------------------------- -----------------------------------
  `IDENTITY`                          La base de datos genera el
                                      identificador, normalmente mediante
                                      una columna autoincremental.

  `SEQUENCE`                          Utiliza una secuencia de la base de
                                      datos.

  `TABLE`                             Utiliza una tabla auxiliar para
                                      generar identificadores.

  `AUTO`                              El proveedor JPA selecciona la
                                      estrategia.
  -----------------------------------------------------------------------

Con PostgreSQL podemos utilizar `IDENTITY` para que la base de datos
genere el identificador al insertar un registro.

## 3. Propiedades de las columnas: `@Column`

Cada atributo de una entidad suele representar una columna de la tabla.
Podemos personalizarla mediante `@Column`.

``` java
@Column(
    name = "nombre_completo",
    nullable = false,
    length = 100
)
private String nombre;
```

Propiedades habituales:

  Propiedad      Descripción
  -------------- ---------------------------------------------------
  `name`         Nombre de la columna en la base de datos.
  `nullable`     Indica si admite valores `NULL`.
  `unique`       Indica si los valores deben ser únicos.
  `length`       Longitud máxima para columnas de texto.
  `precision`    Número total de dígitos de un número decimal.
  `scale`        Número de posiciones decimales.
  `insertable`   Indica si se incluye en las operaciones `INSERT`.
  `updatable`    Indica si se incluye en las operaciones `UPDATE`.

Ejemplo:

``` java
@Column(name = "dni", nullable = false, unique = true, length = 9)
private String dni;

@Column(name = "nombre", nullable = false, length = 50)
private String nombre;

@Column(name = "salario", precision = 10, scale = 2)
private BigDecimal salario;
```

En este ejemplo, el DNI es obligatorio y único, el nombre es obligatorio
y admite hasta 50 caracteres, y el salario admite hasta 10 dígitos, con
2 decimales.

> `nullable = false` define una restricción de columna en la base de
> datos. Para validar los datos que recibimos desde el cliente también
> utilizaremos anotaciones como `@NotNull` o `@NotBlank` de Bean
> Validation.

## 4. Tipos de datos habituales

  ---------------------------------------------------------------------------------------
  Tipo Java               Utilización             Ejemplo
  ----------------------- ----------------------- ---------------------------------------
  `Long`                  Identificadores y       `private Long id;`
                          enteros grandes         

  `Integer`               Números enteros         `private Integer edad;`

  `String`                Cadenas de texto        `private String nombre;`

  `Boolean`               Verdadero/falso         `private Boolean activo;`

  `Double`                Números decimales       `private Double distancia;`

  `BigDecimal`            Decimales con precisión `private BigDecimal precio;`

  `LocalDate`             Fecha sin hora          `private LocalDate nacimiento;`

  `LocalDateTime`         Fecha y hora            `private LocalDateTime fechaEntrada;`

  `LocalTime`             Hora                    `private LocalTime hora;`
  ---------------------------------------------------------------------------------------

Para fechas y horas es recomendable utilizar las clases del paquete
`java.time`.

``` java
private LocalDate fechaNacimiento;
private LocalDateTime fechaRegistro;
```

No necesitamos utilizar `@Temporal` con `LocalDate` ni con
`LocalDateTime`.

## 5. Otras anotaciones de JPA

### `@Transient`

Indica que un atributo no debe almacenarse en la base de datos. Existe
en Java, pero no se crea una columna para él.

``` java
@Transient
private Integer edadCalculada;
```

### `@Enumerated`

Permite almacenar un valor de tipo `enum`.

``` java
public enum Estado {
    ACTIVO,
    INACTIVO,
    PENDIENTE
}
```

En la entidad:

``` java
@Enumerated(EnumType.STRING)
private Estado estado;
```

Hay dos opciones:

-   `EnumType.STRING`: almacena el nombre del valor, por ejemplo
    `ACTIVO`.
-   `EnumType.ORDINAL`: almacena su posición numérica, por ejemplo `0`.

Es recomendable utilizar `STRING`, porque cambiar el orden de los
valores del enum no altera el significado de los datos almacenados.

### `@Lob`

Permite almacenar datos de gran tamaño, como textos extensos o contenido
binario.

``` java
@Lob
private String descripcion;
```

### `@Version`

Permite implementar control de concurrencia optimista. JPA utiliza el
valor de versión para detectar si otro proceso ha modificado la entidad.

``` java
@Version
private Long version;
```

## 6. Relaciones entre modelos

En una base de datos real las tablas están relacionadas. Por ejemplo:

-   Un usuario puede tener muchos registros de actividad.
-   Cada registro pertenece a un único usuario.

Las relaciones se representan mediante claves primarias (*Primary Keys*)
y claves ajenas (*Foreign Keys*).

JPA proporciona cuatro anotaciones principales:

  Anotación       Relación          Ejemplo
  --------------- ----------------- -----------------------
  `@OneToOne`     Uno a uno         Usuario - Perfil
  `@OneToMany`    Uno a muchos      Usuario - Registros
  `@ManyToOne`    Muchos a uno      Registros - Usuario
  `@ManyToMany`   Muchos a muchos   Alumnos - Asignaturas

### 6.1. Relación OneToOne (uno a uno)

Un registro de una tabla está relacionado con un único registro de otra
tabla.

Ejemplo: un usuario tiene un perfil y cada perfil pertenece a un único
usuario.

``` mermaid
erDiagram
    USUARIOS ||--|| PERFILES : tiene
    USUARIOS {
        bigint id PK
        varchar nombre
        bigint perfil_id FK
    }
    PERFILES {
        bigint id PK
        varchar telefono
        varchar direccion
    }
```

Modelo `Usuario`:

``` java
@Entity
@Table(name = "usuarios")
public class Usuario {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;

    @OneToOne
    @JoinColumn(name = "perfil_id")
    private Perfil perfil;
}
```

Modelo `Perfil`:

``` java
@Entity
@Table(name = "perfiles")
public class Perfil {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String telefono;
    private String direccion;
}
```

`@JoinColumn` indica la columna que almacena la clave ajena. En este
ejemplo, `usuarios` tendrá una columna `perfil_id` que apunta a
`perfiles`.

Para que la relación sea bidireccional, podemos añadir en `Perfil`:

``` java
@OneToOne(mappedBy = "perfil")
private Usuario usuario;
```

`mappedBy` indica que la relación ya está gestionada por el atributo
`perfil` de `Usuario`. No se crea otra clave ajena.

### 6.2. Relación OneToMany (uno a muchos)

Un registro de una entidad puede estar relacionado con varios registros
de otra entidad.

Ejemplo:

-   Un usuario puede tener muchos registros.
-   Cada registro pertenece a un usuario.

``` mermaid
erDiagram
    USUARIOS ||--o{ REGISTROS : tiene
    USUARIOS {
        bigint id PK
        varchar nombre
    }
    REGISTROS {
        bigint id PK
        timestamp fecha_entrada
        double kilometros
        bigint usuario_id FK
    }
```

Modelo `Usuario`:

``` java
@Entity
@Table(name = "usuarios")
public class Usuario {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;

    @OneToMany(mappedBy = "usuario")
    private List<Registro> registros;
}
```

Modelo `Registro`:

``` java
@Entity
@Table(name = "registros")
public class Registro {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private LocalDateTime fechaEntrada;
    private Double kilometros;

    @ManyToOne
    @JoinColumn(name = "usuario_id")
    private Usuario usuario;
}
```

En `Usuario`, `@OneToMany` indica que un usuario puede tener una
colección de registros.

En `Registro`, `@ManyToOne` indica que muchos registros pueden
pertenecer al mismo usuario.

**¿Dónde está la clave ajena?** En la tabla `registros`, mediante la
columna `usuario_id`.

`@OneToMany` y `@ManyToOne` representan los dos lados de una misma
relación bidireccional.

### 6.3. Relación ManyToOne (muchos a uno)

Es el lado muchos de una relación uno a muchos. Muchos registros
pertenecen a un mismo usuario.

``` java
@ManyToOne
@JoinColumn(name = "usuario_id")
private Usuario usuario;
```

En una relación bidireccional como la anterior:

-   `@ManyToOne` es el lado propietario de la relación.
-   `@OneToMany(mappedBy = "usuario")` es el lado inverso.

El lado propietario controla la clave ajena. Por eso, al crear o
modificar la relación, debemos establecer el usuario en el objeto
`Registro`.

### 6.4. Relación ManyToMany (muchos a muchos)

Varios registros de una entidad pueden estar relacionados con varios
registros de otra.

Ejemplo:

-   Un alumno puede estar matriculado en varias asignaturas.
-   Una asignatura puede tener muchos alumnos.

``` mermaid
erDiagram
    ALUMNOS ||--o{ ALUMNOS_ASIGNATURAS : tiene
    ASIGNATURAS ||--o{ ALUMNOS_ASIGNATURAS : incluye
    ALUMNOS {
        bigint id PK
        varchar nombre
    }
    ASIGNATURAS {
        bigint id PK
        varchar nombre
    }
    ALUMNOS_ASIGNATURAS {
        bigint alumno_id PK, FK
        bigint asignatura_id PK, FK
    }
```

Para implementar esta relación necesitamos una tabla intermedia.

Modelo `Alumno`:

``` java
@Entity
@Table(name = "alumnos")
public class Alumno {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;

    @ManyToMany
    @JoinTable(
        name = "alumnos_asignaturas",
        joinColumns = @JoinColumn(name = "alumno_id"),
        inverseJoinColumns = @JoinColumn(name = "asignatura_id")
    )
    private List<Asignatura> asignaturas;
}
```

Modelo `Asignatura`:

``` java
@Entity
@Table(name = "asignaturas")
public class Asignatura {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nombre;

    @ManyToMany(mappedBy = "asignaturas")
    private List<Alumno> alumnos;
}
```

La anotación `@JoinTable` permite definir la tabla intermedia:

  Propiedad              Significado
  ---------------------- -------------------------------------------
  `name`                 Nombre de la tabla intermedia.
  `joinColumns`          Clave ajena hacia la entidad propietaria.
  `inverseJoinColumns`   Clave ajena hacia la otra entidad.

En este caso, la tabla `alumnos_asignaturas` tendrá las columnas
`alumno_id` y `asignatura_id`.

> Si la relación muchos a muchos necesita guardar información adicional
> (fecha de matrícula, nota, convocatoria...), es mejor crear una
> entidad intermedia propia en lugar de utilizar directamente
> `@ManyToMany`.

## 7. Propiedades importantes de las relaciones

### 7.1. `mappedBy`

Indica qué atributo de la otra entidad es el propietario de la relación.

``` java
@OneToMany(mappedBy = "usuario")
private List<Registro> registros;
```

`usuario` hace referencia al atributo de la clase `Registro`:

``` java
@ManyToOne
@JoinColumn(name = "usuario_id")
private Usuario usuario;
```

**Importante:** `mappedBy` no indica el nombre de la columna de la base
de datos, sino el nombre del atributo Java que gestiona la relación.

### 7.2. `cascade`

Permite propagar determinadas operaciones de una entidad a las entidades
relacionadas.

``` java
@OneToMany(
    mappedBy = "usuario",
    cascade = CascadeType.ALL
)
private List<Registro> registros;
```

Tipos principales:

  Tipo        Funcionamiento
  ----------- ------------------------------------------------------------
  `PERSIST`   Propaga las operaciones de inserción.
  `MERGE`     Propaga las operaciones de actualización mediante `merge`.
  `REMOVE`    Propaga los borrados.
  `REFRESH`   Propaga la actualización desde la base de datos.
  `DETACH`    Propaga la desvinculación de las entidades.
  `ALL`       Incluye todas las operaciones anteriores.

**Cuidado con `REMOVE`:** si configuramos `CascadeType.ALL` y eliminamos
un usuario, también podemos eliminar sus registros relacionados.

No debemos utilizarlo sin entender sus consecuencias.

### 7.3. `fetch`

Indica cuándo se recuperan los datos de las entidades relacionadas.

**FetchType.LAZY**

Los datos relacionados se recuperan cuando se necesitan.

``` java
@OneToMany(
    mappedBy = "usuario",
    fetch = FetchType.LAZY
)
private List<Registro> registros;
```

Es la estrategia predeterminada de `@OneToMany` y `@ManyToMany`.

**FetchType.EAGER**

Los datos relacionados se recuperan de forma inmediata al cargar la
entidad.

``` java
@ManyToOne(fetch = FetchType.EAGER)
private Usuario usuario;
```

  Estrategia   Funcionamiento
  ------------ ------------------------------------------------------
  `LAZY`       Recupera los datos relacionados cuando se necesitan.
  `EAGER`      Recupera los datos relacionados inmediatamente.

En general, es recomendable controlar qué relaciones necesitamos
recuperar para evitar consultas innecesarias y problemas de rendimiento.

### 7.4. `orphanRemoval`

Permite eliminar automáticamente una entidad hija cuando se elimina de
la relación con su entidad propietaria.

``` java
@OneToMany(
    mappedBy = "usuario",
    orphanRemoval = true
)
private List<Registro> registros;
```

Por ejemplo, si eliminamos un registro de la colección de registros del
usuario, JPA puede eliminarlo también de la base de datos.

No debe confundirse con `CascadeType.REMOVE`: tienen comportamientos
diferentes.

## 8. Ejemplo completo: modelos de nuestra aplicación

Vamos a reunir lo aprendido utilizando dos entidades de nuestra
aplicación de movilidad.

### `Usuario.java`

``` java
@Entity
@Table(name = "usuarios")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
public class Usuario {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String nombre;

    @Column(nullable = false, unique = true, length = 9)
    private String dni;

    @Column(nullable = false)
    private String password;

    @OneToMany(mappedBy = "usuario")
    @ToString.Exclude
    @EqualsAndHashCode.Exclude
    private List<Registro> registros;
}
```

### `Registro.java`

``` java
@Entity
@Table(name = "registros")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
public class Registro {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private LocalDateTime fechaEntrada;
    private LocalDateTime fechaSalida;
    private Double kilometros;

    @ManyToOne
    @JoinColumn(name = "usuario_id", nullable = false)
    @ToString.Exclude
    @EqualsAndHashCode.Exclude
    private Usuario usuario;
}
```

En este ejemplo:

-   Un usuario puede tener muchos registros.
-   Cada registro pertenece a un único usuario.
-   La tabla `registros` contiene la clave ajena `usuario_id`.
-   JPA se encarga de gestionar la relación entre las entidades.

**Precaución con Lombok:** en entidades con relaciones bidireccionales
no es recomendable utilizar `@Data` sin excluir las relaciones de
`toString()`, `equals()` y `hashCode()`. Podríamos provocar llamadas
recursivas entre `Usuario` y `Registro`.

Por eso, en este ejemplo utilizamos `@Getter`, `@Setter`,
`@NoArgsConstructor` y `@AllArgsConstructor`, excluyendo las relaciones
de `toString()` y `equals()`.

En aplicaciones reales también suele ser conveniente utilizar DTO para
enviar los datos al frontend, en lugar de devolver directamente las
entidades JPA.

## 9. Errores habituales al trabajar con modelos

  -----------------------------------------------------------------------
  Error                               Explicación
  ----------------------------------- -----------------------------------
  Olvidar `@Entity`                   JPA no reconoce la clase como
                                      entidad.

  Olvidar `@Id`                       Toda entidad necesita una clave
                                      primaria.

  Utilizar mal `mappedBy`             Debe coincidir con el nombre del
                                      atributo Java de la otra entidad.

  No establecer el lado propietario   La clave ajena puede no
                                      actualizarse como esperamos.

  Utilizar `CascadeType.ALL` sin      Podemos borrar información
  control                             relacionada accidentalmente.

  Utilizar relaciones EAGER           Podemos recuperar muchos datos
  indiscriminadamente                 innecesarios.

  Utilizar `@Data` en relaciones      Puede provocar recursividad y
  bidireccionales                     problemas de rendimiento.
  -----------------------------------------------------------------------

## 10. Resumen de anotaciones

  Anotación           Función
  ------------------- --------------------------------------------
  `@Entity`           Define una entidad JPA.
  `@Table`            Configura la tabla.
  `@Id`               Define la clave primaria.
  `@GeneratedValue`   Configura la generación del identificador.
  `@Column`           Configura una columna.
  `@Transient`        Excluye un atributo de la persistencia.
  `@Enumerated`       Configura cómo se almacena un enum.
  `@OneToOne`         Relación uno a uno.
  `@OneToMany`        Relación uno a muchos.
  `@ManyToOne`        Relación muchos a uno.
  `@ManyToMany`       Relación muchos a muchos.
  `@JoinColumn`       Define la columna de unión o clave ajena.
  `@JoinTable`        Define una tabla intermedia.
  `@Version`          Control de concurrencia optimista.
