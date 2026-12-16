# El archivo pom.xml en Spring Boot

## 1. ¿Qué es Maven?

**Maven** es una herramienta de gestión y automatización de proyectos Java. Nos permite gestionar las dependencias, compilar el código, ejecutar pruebas y generar el archivo final de nuestra aplicación.

En lugar de descargar manualmente las bibliotecas que necesitamos, Maven se encarga de buscarlas y descargarlas automáticamente desde repositorios, como Maven Central.

Por ejemplo, si queremos trabajar con Spring Boot, PostgreSQL o Spring Security, únicamente tenemos que declarar las dependencias necesarias en nuestro proyecto.

Maven se encarga del resto.

### ¿Qué es el archivo pom.xml?

El archivo `pom.xml` (*Project Object Model*) es el archivo principal de configuración de un proyecto Maven.

En él definimos:

- Los datos identificativos del proyecto.
- La versión de Java que utilizaremos.
- Las dependencias o bibliotecas externas.
- Los complementos (*plugins*) que utilizaremos.
- La configuración necesaria para compilar y empaquetar la aplicación.

Es decir, el `pom.xml` es el archivo que le indica a Maven cómo debe gestionar nuestro proyecto.

---

## 2. Estructura general del pom.xml

Vamos a analizar el archivo `pom.xml` de nuestro proyecto final, explicando cada uno de sus apartados.

### 2.1. Declaración XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
```

Indica que estamos trabajando con un documento XML y que su codificación de caracteres es UTF-8.

XML es un lenguaje de marcado que permite estructurar información mediante etiquetas.

### 2.2. Elemento project

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
```

Es el elemento raíz del archivo. Todos los elementos de configuración de Maven deben estar dentro de él.

Los atributos indican el espacio de nombres XML y el esquema que define la estructura válida del documento.

### 2.3. Versión del modelo

```xml
<modelVersion>4.0.0</modelVersion>
```

Indica la versión del modelo POM que utiliza Maven.

**Importante:** No es la versión de Maven que tenemos instalada ni la versión de Spring Boot.

Es la versión del formato de configuración del archivo.

---

## 3. Herencia: Spring Boot Parent

Uno de los elementos más importantes de nuestro proyecto es el apartado `parent`.

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.14</version>
    <relativePath/>
</parent>
```

Spring Boot proporciona un POM padre que incorpora una configuración predeterminada para nuestros proyectos.

Gracias a él, no necesitamos configurar manualmente multitud de aspectos de Maven.

Este POM padre proporciona, entre otras cosas:

- Versiones compatibles de muchas dependencias.
- Configuración predeterminada de compilación.
- Configuración de plugins habituales.
- Gestión centralizada de versiones.

Vamos a identificar sus elementos:

| Elemento | Significado |
|---|---|
| `groupId` | Organización o grupo al que pertenece el artefacto. |
| `artifactId` | Nombre del artefacto que utilizamos. |
| `version` | Versión de Spring Boot. |
| `relativePath` | Indica dónde buscar el POM padre localmente. |

En nuestro caso, utilizamos Spring Boot **3.5.14**.

La etiqueta `<relativePath/>` vacía indica que Maven debe buscar el POM padre en el repositorio y no en una ruta relativa del proyecto.

**¿Por qué es importante?**

Porque podemos declarar dependencias de Spring Boot sin indicar sus versiones individualmente. El POM padre gestiona las versiones compatibles.

---

## 4. Identificación del proyecto

```xml
<groupId>vdg.marcha</groupId>
<artifactId>puertollano</artifactId>
<version>0.0.1-SNAPSHOT</version>
```

Estos tres elementos identifican nuestro proyecto Maven.

| Elemento | Valor | Significado |
|---|---|---|
| `groupId` | `vdg.marcha` | Identifica el grupo u organización. |
| `artifactId` | `puertollano` | Nombre del proyecto. |
| `version` | `0.0.1-SNAPSHOT` | Versión actual del proyecto. |

### ¿Qué significa SNAPSHOT?

La palabra `SNAPSHOT` indica que estamos trabajando con una versión de desarrollo del proyecto.

Por ejemplo:

- `0.0.1-SNAPSHOT`: versión en desarrollo.
- `1.0.0`: primera versión estable.
- `1.1.0`: nueva versión con funcionalidades añadidas.

Maven utiliza esta distinción para diferenciar versiones de desarrollo de versiones definitivas.

---

## 5. Propiedades del proyecto

```xml
<properties>
    <java.version>17</java.version>
</properties>
```

El apartado `properties` permite definir propiedades que podemos reutilizar en diferentes partes del archivo.

En nuestro caso, indicamos que el proyecto utiliza Java 17.

Spring Boot utilizará esta configuración para gestionar la compilación del proyecto.

**Importante:** La versión de Java debe ser compatible con la versión de Spring Boot utilizada.

Spring Boot 3.5.x requiere Java 17 como mínimo, por lo que podemos utilizar Java 17, 21 o versiones posteriores compatibles.

---

## 6. Dependencias (dependencies)

Este es uno de los apartados más importantes del archivo `pom.xml`.

Las dependencias son bibliotecas externas que incorporamos a nuestro proyecto para utilizar funcionalidades que ya están implementadas.

Por ejemplo, si queremos crear una API REST, conectarnos a PostgreSQL o implementar autenticación, necesitamos incorporar las dependencias correspondientes.

Todas las dependencias se incluyen dentro de:

```xml
<dependencies>
    <!-- Dependencias del proyecto -->
</dependencies>
```

Cada biblioteca se declara mediante una etiqueta `dependency`.

### 6.1. ¿Cómo se declara una dependencia?

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

Los elementos principales son:

- `groupId`: organización que proporciona la biblioteca.
- `artifactId`: nombre de la biblioteca.
- `version`: versión concreta, cuando necesitamos especificarla.
- `scope`: ámbito en el que se utilizará la dependencia.
- `optional`: indica si la dependencia debe considerarse opcional para los proyectos que dependan del nuestro.

Si utilizamos el POM padre de Spring Boot, muchas dependencias ya tienen su versión gestionada y no necesitamos escribirla.

### 6.2. Dependencias de nuestro proyecto final

Vamos a estudiar las dependencias que hemos utilizado en nuestra aplicación.

#### Spring Boot Starter Web

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

Permite desarrollar aplicaciones web y API REST.

Incorpora las herramientas necesarias para trabajar con:

- Controladores REST.
- Peticiones HTTP.
- Respuestas JSON.
- Servidor web embebido Tomcat.

Por ejemplo, nos permite crear controladores con `@RestController` y definir rutas mediante `@GetMapping`, `@PostMapping` o `@PutMapping`.

#### Spring Boot Starter Test

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

Proporciona las herramientas necesarias para realizar pruebas automatizadas.

Incluye bibliotecas como JUnit y Mockito.

El ámbito `test` indica que esta dependencia solamente se necesita para compilar y ejecutar las pruebas, no para ejecutar la aplicación en producción.

#### Lombok

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>
```

Lombok permite reducir código repetitivo en nuestras clases Java.

Por ejemplo, mediante anotaciones podemos generar automáticamente:

- Getters y setters.
- Constructores.
- Métodos `toString()`.
- Métodos `equals()` y `hashCode()`.

Algunas anotaciones habituales son:

```java
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Data
```

La propiedad `optional` indica que esta dependencia no se transmite automáticamente como dependencia obligatoria a otros proyectos que utilicen nuestro artefacto.

#### Spring Boot Starter Validation

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

Permite validar los datos que recibimos desde el cliente.

Por ejemplo, podemos comprobar que un campo es obligatorio, que un correo electrónico tiene un formato correcto o que un número se encuentra dentro de un rango.

Ejemplo:

```java
public class UsuarioDTO {

    @NotBlank
    private String nombre;

    @Email
    private String email;

    @Min(18)
    private int edad;
}
```

Posteriormente, podemos utilizar `@Valid` en nuestros controladores para ejecutar las validaciones.

#### Spring Boot DevTools

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

Proporciona herramientas para facilitar el desarrollo.

Una de sus funcionalidades más conocidas es la posibilidad de reiniciar automáticamente la aplicación cuando detecta cambios en el código compilado.

El ámbito `runtime` indica que se necesita durante la ejecución, pero no para compilar el código fuente.

Está pensado principalmente para el entorno de desarrollo.

#### Spring Boot Starter Data JPA

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

Permite trabajar con bases de datos relacionales utilizando JPA.

JPA es una especificación de Java que permite mapear objetos Java con tablas de una base de datos.

Spring Data JPA facilita las operaciones habituales mediante repositorios.

Por ejemplo:

```java
public interface UsuarioRepository
        extends JpaRepository<Usuario, Long> {

}
```

Sin necesidad de implementar manualmente las operaciones CRUD básicas, podemos utilizar métodos como:

```java
findAll();
findById(id);
save(usuario);
deleteById(id);
```

#### PostgreSQL

```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

Incorpora el controlador JDBC necesario para conectar nuestra aplicación Java con una base de datos PostgreSQL.

JPA nos permite trabajar con objetos, pero necesitamos un driver para comunicarnos con el sistema gestor de bases de datos.

El ámbito `runtime` indica que el controlador se necesita cuando ejecutamos la aplicación.

#### Spring Security Crypto

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-crypto</artifactId>
</dependency>
```

Proporciona funcionalidades criptográficas de Spring Security.

En nuestro proyecto lo utilizamos, por ejemplo, para trabajar con contraseñas mediante `BCryptPasswordEncoder`.

```java
BCryptPasswordEncoder encoder =
        new BCryptPasswordEncoder();

String passwordEncriptada =
        encoder.encode("123456");
```

#### JJWT (JSON Web Token)

Para trabajar con autenticación mediante JWT hemos incorporado tres dependencias.

**JJWT API**

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.5</version>
</dependency>
```

Contiene la API que utilizamos desde nuestro código Java para crear y validar tokens JWT.

**JJWT Impl**

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.5</version>
    <scope>runtime</scope>
</dependency>
```

Contiene la implementación interna de las operaciones JWT.

**JJWT Jackson**

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.5</version>
    <scope>runtime</scope>
</dependency>
```

Permite utilizar Jackson para serializar y deserializar los datos JSON que forman parte de los tokens.

Las tres dependencias trabajan conjuntamente para permitirnos generar y validar tokens JWT.

#### Spring Boot Starter Security

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Permite incorporar seguridad a nuestra aplicación.

Proporciona funcionalidades como:

- Autenticación de usuarios.
- Autorización y control de acceso.
- Protección de endpoints.
- Configuración de filtros de seguridad.
- Integración con JWT mediante nuestra propia implementación.

En nuestro proyecto lo utilizamos para controlar el acceso a los endpoints de la API.

---

## 7. ¿Qué es el scope?

Como hemos visto, algunas dependencias incluyen la etiqueta `scope`.

El scope determina en qué momento necesita Maven una dependencia.

Los ámbitos más habituales son:

| Scope | Descripción |
|---|---|
| `compile` | Disponible durante la compilación y ejecución. Es el valor predeterminado. |
| `runtime` | Necesaria durante la ejecución, pero no para compilar el código fuente. |
| `test` | Solamente se utiliza para compilar y ejecutar pruebas. |
| `provided` | Se necesita para compilar, pero se espera que el entorno de ejecución la proporcione. |

Por ejemplo:

- PostgreSQL utiliza `runtime` porque necesitamos el driver cuando ejecutamos la aplicación.
- Spring Boot Starter Test utiliza `test` porque solamente lo necesitamos para las pruebas.

---

## 8. Plugins de Maven

El último apartado importante de nuestro archivo es `build`.

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

Los plugins son herramientas que amplían las funcionalidades de Maven y permiten realizar determinadas tareas durante el ciclo de vida del proyecto.

En nuestro caso utilizamos:

**spring-boot-maven-plugin**

Es el plugin oficial de Spring Boot.

Entre otras funcionalidades, permite:

- Empaquetar nuestra aplicación.
- Generar un archivo JAR ejecutable.
- Ejecutar la aplicación mediante Maven.
- Preparar el proyecto para su despliegue.

Por ejemplo, podemos ejecutar:

```bash
mvn spring-boot:run
```

Para iniciar la aplicación directamente desde Maven.

También podemos generar el JAR ejecutable:

```bash
mvn clean package
```

Y posteriormente ejecutarlo:

```bash
java -jar target/puertollano-0.0.1-SNAPSHOT.jar
```

---

## 9. ¿Cómo trabaja Maven cuando añadimos una dependencia?

Imaginemos que queremos incorporar Spring Data JPA a nuestro proyecto.

1. Añadimos la dependencia correspondiente al archivo `pom.xml`.
2. Maven consulta los repositorios configurados para localizarla.
3. Descarga la biblioteca y las dependencias adicionales que necesita.
4. Guarda los archivos descargados en el repositorio local de Maven.
5. IntelliJ actualiza las bibliotecas disponibles en el proyecto.
6. Ya podemos importar y utilizar sus clases desde nuestro código Java.

### Repositorio local de Maven

Maven almacena las dependencias descargadas en un repositorio local del equipo.

Habitualmente se encuentra en:

**Windows:**

```text
C:\Users\usuario\.m2\repository
```

**Linux y macOS:**

```text
~/.m2/repository
```

De esta forma, si otro proyecto necesita una biblioteca que ya hemos descargado, Maven puede reutilizarla sin tener que descargarla de nuevo, siempre que tenga disponible la versión necesaria.

---

## 10. Comandos Maven más utilizados

Estos son algunos de los comandos que utilizaremos durante el desarrollo de nuestra aplicación Spring Boot.

| Comando | Funcionalidad |
|---|---|
| `mvn clean` | Elimina los archivos generados anteriormente en el directorio `target`. |
| `mvn compile` | Compila el código fuente. |
| `mvn test` | Ejecuta las pruebas automatizadas. |
| `mvn package` | Empaqueta el proyecto en un JAR o WAR. |
| `mvn clean package` | Limpia el proyecto y genera un nuevo paquete. |
| `mvn install` | Instala el artefacto generado en el repositorio local. |
| `mvn spring-boot:run` | Ejecuta la aplicación Spring Boot. |

**Nota:** En proyectos que incluyen Maven Wrapper podemos utilizar `./mvnw` en macOS/Linux o `mvnw.cmd` en Windows en lugar de depender de una instalación global de Maven.

---

## 11. Resumen

El archivo `pom.xml` es fundamental en cualquier proyecto Maven.

En nuestro proyecto Spring Boot hemos utilizado sus diferentes apartados para configurar la aplicación:

- `parent`: heredamos la configuración de Spring Boot.
- `groupId`, `artifactId` y `version`: identificamos el proyecto.
- `properties`: configuramos la versión de Java.
- `dependencies`: incorporamos las bibliotecas necesarias.
- `build`: configuramos los plugins que utilizaremos.

**Idea fundamental:** Cuando necesitamos una funcionalidad nueva en nuestro proyecto Java, normalmente buscamos la dependencia correspondiente, la incorporamos al `pom.xml` y Maven se encarga de descargarla y ponerla a nuestra disposición.