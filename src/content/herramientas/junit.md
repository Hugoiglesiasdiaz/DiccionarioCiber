---
titulo: JUnit 5
descripcion: "Framework de pruebas unitarias para Java: anotaciones, aserciones, preparación común, tests parametrizados y dinámicos, timeouts, asunciones, suites y ejecución con Maven."
tipo: herramienta
asignaturas: [produccion]
extras: [comandos]
etiquetas: [JUnit, JUnit 5, Jupiter, Java, pruebas unitarias, Maven, surefire, assertThrows, ParameterizedTest, mvn test]
actualizado: 2026-11-30
---

## Qué es

**JUnit** es la biblioteca estándar para escribir y ejecutar pruebas unitarias en Java.
La versión 5 (paquete `org.junit.jupiter`) se basa en anotaciones: cada método marcado
con `@Test` es un test, y las comprobaciones se hacen con la clase `Assertions`. La teoría
de los tests está en [Pruebas unitarias](../../conceptos/pruebas-unitarias/).

## Para qué sirve

- Automatizar las pruebas unitarias de clases y métodos Java.
- Repetir todas las pruebas tras cada cambio (regresión), también en Maven, Gradle o CI.
- Probar muchos valores con un solo test (parametrizados) y comprobar excepciones y
  tiempos.

## Instalación con Maven

Los tests van en `src/test/java` (y sus ficheros en `src/test/resources`). En el `pom.xml`:

```xml
<dependencies>
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>   <!-- api + engine + params -->
    <version>5.11.4</version>
    <scope>test</scope>
  </dependency>
</dependencies>

<build>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-surefire-plugin</artifactId>
      <version>3.5.2</version>
    </plugin>
  </plugins>
</build>
```

Las suites necesitan además `junit-platform-suite`.

## Comandos habituales

```bash
mvn test                                   # compilar y lanzar todos los tests
mvn test -Dtest=CalculadoraTest            # solo una clase
mvn test -Dtest=CalculadoraTest#dividir*   # solo algunos métodos
mvn test -Dtest='*Integracion*'            # por patrón
mvn package -DskipTests                    # empaquetar sin ejecutar tests

# Sin Maven, con el lanzador de consola (junit-platform-console-standalone.jar)
java -jar junit-platform-console-standalone.jar execute -cp target/classes:target/test-classes --scan-classpath
```

Los informes de Maven quedan en `target/surefire-reports/`. En IntelliJ, Eclipse,
NetBeans o VS Code se lanzan con el botón ▶ junto a la clase o el método.

## Anotaciones

| Anotación | Para qué |
| --- | --- |
| `@Test` | Marca un método de test |
| `@DisplayName("…")` | Nombre legible en el informe |
| `@BeforeEach` / `@AfterEach` | Se ejecuta antes / después de **cada** test (antes se llamaban `setUp` y `tearDown`) |
| `@BeforeAll` / `@AfterAll` | Una vez antes / después de todos. Deben ser `static` |
| `@Disabled("motivo")` | No ejecutar el test, indicando por qué |
| `@RepeatedTest(4)` | Repetir el test 4 veces |
| `@ParameterizedTest` | Test con parámetros, más una fuente de datos |
| `@TestFactory` | Genera tests dinámicos |
| `@Nested` | Clase interna (no estática) para agrupar tests |
| `@TestMethodOrder` + `@Order(n)` | Fijar el orden de ejecución |
| `@TempDir` | Inyecta una carpeta temporal (`Path`) que se borra al terminar |
| `@Timeout(2)` | Falla si el test tarda más de 2 segundos |

## Aserciones

```java
import static org.junit.jupiter.api.Assertions.*;

assertEquals(150, cuenta.getSaldo());
assertEquals(0.3, 0.1 + 0.2, 1e-9);              // decimales con margen
assertTrue(calc.esPar(4));
assertFalse(calc.esPar(3));
assertNull(buscar("no-existe"));
assertNotNull(cuenta);
assertSame(a, b);                                // misma referencia

// Excepciones: devuelve la excepción para mirar el mensaje
ArithmeticException e = assertThrows(ArithmeticException.class, () -> calc.dividir(1, 0));
assertDoesNotThrow(() -> calc.dividir(1, 1));

// Todas se evalúan y se informa de todas las que fallen
assertAll("saldo",
    () -> assertFalse(cuenta.getSaldo() < 0),
    () -> assertEquals(100, cuenta.getSaldo()));

fail("No debería llegar aquí");
```

Si una aserción falla, el resto del método ya no se ejecuta; `assertAll` evita eso.

## Timeouts

```java
Cuenta c = assertTimeout(Duration.ofSeconds(3), () -> conexion.getCuenta(1));
assertTimeoutPreemptively(Duration.ofSeconds(3), () -> operacionLenta());
```

| | `assertTimeout` | `assertTimeoutPreemptively` |
| --- | --- | --- |
| Hilo | El mismo del test | Uno distinto |
| Si se pasa de tiempo | Espera a que termine y luego falla | **Aborta** el código y falla |

## Preparación común

```java
class CuentaTest {
    static Conexion conexion;
    Cuenta cuenta;

    @BeforeAll static void abrir()  { conexion = BD.crearConexion(); }   // caro: una vez
    @BeforeEach void setUp()        { cuenta = new Cuenta(100); }        // limpio en cada test
    @AfterAll  static void cerrar() { conexion.cerrar(); }

    @Test void saldoInicial() { assertEquals(100, cuenta.getSaldo()); }
}
```

## Tests parametrizados

Necesitan `junit-jupiter-params` (incluido en `junit-jupiter`).

| Fuente | Ejemplo |
| --- | --- |
| `@ValueSource` | `@ValueSource(ints = {1, 2, 3})` · `strings = {"a", "b"}` |
| `@CsvSource` | `@CsvSource({"2, 3, 5", "-1, 1, 0"})` |
| `@CsvFileSource` | `@CsvFileSource(resources = "/datos.csv", numLinesToSkip = 1)` |
| `@EnumSource` | `@EnumSource(Mes.class)` · `names = {"ENERO"}` |
| `@MethodSource` | `@MethodSource("datos")` → un método `static` que devuelve un `Stream` |
| `@NullSource` / `@EmptySource` | Añade `null` o vacío a los casos |
| `@ArgumentsSource` | Una clase propia que implementa `ArgumentsProvider` |

```java
@ParameterizedTest(name = "{0} + {1} = {2}")
@CsvSource({ "2, 3, 5", "-1, 1, 0", "0, 0, 0" })
void sumar(int a, int b, int esperado) {
    assertEquals(esperado, calc.sumar(a, b));
}

@ParameterizedTest
@MethodSource("divisiones")
void dividir(int a, int b, int esperado) {
    assertEquals(esperado, calc.dividir(a, b));
}
static Stream<Arguments> divisiones() {
    return Stream.of(Arguments.of(10, 2, 5), Arguments.of(-9, 3, -3), Arguments.of(7, 2, 3));
}
```

JUnit convierte los textos al tipo del parámetro. Para conversiones propias se usa
`@ConvertWith(MiConversor.class)`.

## Asunciones

Saltan el test (no lo dan por fallido) si no se cumple una condición del entorno:

```java
@Test
void soloEnLinux() {
    assumeTrue(System.getProperty("os.name").contains("Linux"));
    // … solo se ejecuta en Linux; en otro sistema aparece como "abortado"
}
```

## Tests dinámicos

Se generan en tiempo de ejecución. Ojo: `@BeforeEach` no se ejecuta entre ellos, así que
el estado se arrastra de uno a otro.

```java
@TestFactory
Stream<DynamicTest> pares() {
    return IntStream.of(0, 2, -4, 100)
        .mapToObj(n -> dynamicTest("esPar(" + n + ")", () -> assertTrue(calc.esPar(n))));
}
```

## Agrupar, ordenar y suites

```java
@TestMethodOrder(MethodOrderer.OrderAnnotation.class)   // también DisplayName / MethodName
class FlujoTest {
    @Test @Order(1) void crear()  { … }
    @Test @Order(2) void borrar() { … }

    @Nested class ConSaldoNegativo {                    // grupo con su propio @BeforeEach
        @BeforeEach void setUp() { … }
        @Test void noPermiteRetirar() { … }
    }
}

@Suite                                                  // JUnit 5
@SelectClasses({ CalculadoraTest.class, CuentaTest.class })
class TodasLasPruebas {}
```

En JUnit 4 la suite era `@RunWith(Suite.class)` + `@Suite.SuiteClasses({…})`, y se
lanzaba desde código con `JUnitCore.runClasses(...)`. Las **extensiones** añaden
funciones (por ejemplo, Mockito) con `@ExtendWith`.

## Errores típicos

> [!ERROR] `No tests found` o los tests no se ejecutan
> Mezclar `org.junit.Test` (JUnit 4) con `org.junit.jupiter.api.Test` (JUnit 5), o un
> plugin surefire antiguo. Usa siempre los `import` de `org.junit.jupiter`.

> [!ERROR] `@BeforeAll` falla con *must be static*
> Debe ser `static`, salvo que la clase lleve
> `@TestInstance(TestInstance.Lifecycle.PER_CLASS)`.

> [!ERROR] Comparar `double` sin margen
> `assertEquals(0.3, 0.1 + 0.2)` falla. Usa el tercer parámetro (delta).

> [!ERROR] Tests que dependen de otros
> Si un test modifica un atributo y otro lo lee, el resultado depende del orden. Crea el
> estado en `@BeforeEach`.

## Ejemplo práctico

Batería completa sobre una clase `Calculadora`, con límites y excepciones: [Pruebas
unitarias de una calculadora](../../casos/pruebas-unitarias-calculadora/).

## Advertencias

- Que todos los tests pasen no significa que el código no tenga fallos: solo que no los
  tiene en los casos probados. Incluye valores límite y entradas no válidas.
- No calcules el resultado esperado con la misma operación que pruebas: el test pasaría
  aunque la operación estuviera mal.
- Los tests no deben depender del orden ni de datos que deje otro test.
