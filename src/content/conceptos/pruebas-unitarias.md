---
titulo: Pruebas unitarias
descripcion: "Qué es un test unitario, cómo se estructura (preparar, actuar, comprobar), aserciones, preparación común y tests parametrizados, con el mismo ejemplo en Java y en Python."
tipo: concepto
asignaturas: [produccion]
etiquetas: [pruebas unitarias, unit test, aserciones, AAA, fixtures, parametrizados, JUnit, TestNG, pytest, unittest, Java, Python, TDD]
tema: produccion/pruebas
orden: 6
actualizado: 2026-11-30
---

## Concepto

Un **test unitario** es un método que ejecuta una pieza pequeña del programa (un método,
una clase) con unos datos concretos y **comprueba** que el resultado es el esperado. Si
todas sus comprobaciones se cumplen, el test **pasa**. Si alguna falla o salta una
excepción no prevista, **falla**.

Se escriben con un *framework* que los descubre, los ejecuta y da un informe:

| Lenguaje | Framework | Nota |
| --- | --- | --- |
| Java | [JUnit 5](../../herramientas/junit/) | El estándar |
| Java | TestNG | Más orientado a integración, paralelismo y dependencias entre tests. JUnit 5 ya cubre casi todo |
| Python | `unittest` | Incluido en Python, estilo JUnit con clases |
| Python | [pytest](../../herramientas/pytest/) | El más usado: funciones y `assert` normales |

## Estructura: preparar, actuar, comprobar

Todo test sigue el patrón **AAA** (*Arrange, Act, Assert*):

1. **Preparar** los objetos y datos.
2. **Actuar**: llamar al método que se prueba.
3. **Comprobar** el resultado con una **aserción**.

El mismo test en los tres frameworks, para una clase `Cuenta` con `ingresar()`:

```java
// Java · JUnit 5
@Test
void ingresarSumaAlSaldo() {
    Cuenta cuenta = new Cuenta(100);          // preparar
    cuenta.ingresar(50);                      // actuar
    assertEquals(150, cuenta.getSaldo());     // comprobar
}
```

```python
# Python · unittest
class CuentaTest(unittest.TestCase):
    def test_ingresar_suma_al_saldo(self):
        cuenta = Cuenta(100)
        cuenta.ingresar(50)
        self.assertEqual(150, cuenta.saldo)
```

```python
# Python · pytest
def test_ingresar_suma_al_saldo():
    cuenta = Cuenta(100)
    cuenta.ingresar(50)
    assert cuenta.saldo == 150
```

## Aserciones más usadas

| Comprueba | JUnit 5 | unittest | pytest |
| --- | --- | --- | --- |
| Igualdad | `assertEquals(esperado, real)` | `assertEqual(a, b)` | `assert a == b` |
| Verdadero / falso | `assertTrue(c)` · `assertFalse(c)` | `assertTrue(c)` · `assertFalse(c)` | `assert c` · `assert not c` |
| Nulo | `assertNull(x)` · `assertNotNull(x)` | `assertIsNone(x)` · `assertIsNotNone(x)` | `assert x is None` |
| Mismo objeto | `assertSame(a, b)` | `assertIs(a, b)` | `assert a is b` |
| Decimales | `assertEquals(0.3, x, 1e-9)` | `assertAlmostEqual(0.3, x)` | `assert x == pytest.approx(0.3)` |
| Lanza excepción | `assertThrows(Ex.class, () -> …)` | `with self.assertRaises(Ex):` | `with pytest.raises(Ex):` |
| Forzar fallo | `fail("motivo")` | `self.fail("motivo")` | `pytest.fail("motivo")` |

> [!WARNING] Decimales
> `0.1 + 0.2` no es exactamente `0.3` en coma flotante. Compara siempre con un margen
> (delta, `assertAlmostEqual`, `pytest.approx`).

## Probar que algo falla bien

Un buen conjunto de tests comprueba también los **casos de error**: que una entrada
inválida se rechaza con la excepción y el mensaje correctos.

```java
@Test
void ingresoNegativoLanzaExcepcion() {
    Cuenta cuenta = new Cuenta(100);
    IllegalArgumentException e = assertThrows(IllegalArgumentException.class,
            () -> cuenta.ingresar(-50));
    assertEquals("La cantidad debe ser positiva", e.getMessage());
}
```

```python
def test_ingreso_negativo_lanza_excepcion():
    cuenta = Cuenta(100)
    with pytest.raises(ValueError, match="positiva"):
        cuenta.ingresar(-50)
```

## Preparación común (*fixtures*)

Cuando varios tests necesitan lo mismo (crear un objeto, abrir un fichero o una conexión),
se pone en métodos que el framework llama solo:

| Momento | JUnit 5 | unittest | pytest |
| --- | --- | --- | --- |
| Antes de **cada** test | `@BeforeEach` | `setUp()` | `@pytest.fixture` |
| Después de cada test | `@AfterEach` | `tearDown()` | `yield` en la *fixture* |
| Una vez, antes de **todos** | `@BeforeAll` (estático) | `setUpClass()` | `@pytest.fixture(scope="module")` |
| Una vez, al final | `@AfterAll` | `tearDownClass()` | `yield` en esa *fixture* |

Lo caro y compartido (conexión a una base de datos) va en "una vez". Lo que el test
modifica (el objeto `Cuenta`) se crea **antes de cada** test, para que un test no
dependa de lo que hizo otro.

## Tests parametrizados

Un solo test que se ejecuta con varios juegos de datos. Ideal para las
[particiones y valores límite](../tecnicas-de-caja-negra/):

```java
@ParameterizedTest
@CsvSource({ "100, 50, 150", "0, 1, 1", "100, 0, 100" })
void ingresar(int inicial, int cantidad, int esperado) {
    Cuenta cuenta = new Cuenta(inicial);
    cuenta.ingresar(cantidad);
    assertEquals(esperado, cuenta.getSaldo());
}
```

```python
@pytest.mark.parametrize("inicial, cantidad, esperado", [
    (100, 50, 150), (0, 1, 1), (100, 0, 100),
])
def test_ingresar(inicial, cantidad, esperado):
    cuenta = Cuenta(inicial)
    cuenta.ingresar(cantidad)
    assert cuenta.saldo == esperado
```

## Buenas prácticas

- **Independientes**: cada test prepara sus datos. No deben depender del orden.
- **Automáticos**: sin pedir datos por teclado ni mirar la consola. El resultado es
  pasa o falla.
- **Un comportamiento por test**, con un nombre que lo describa
  (`ingresoNegativoLanzaExcepcion`).
- **Rápidos**: lo lento (red, base de datos) se simula con dobles (*mocks*) o va en
  pruebas de integración.
- Las clases de test se nombran como la clase probada más `Test` (`CuentaTest`) y en
  Python los ficheros empiezan por `test_`.

## Resumen

Preparar, actuar, comprobar. Aserciones para el caso bueno y para los errores,
*fixtures* para lo común y parametrizados para muchos datos. JUnit en Java, pytest o
unittest en Python. Ejemplo completo: [Pruebas unitarias de una
calculadora](../../casos/pruebas-unitarias-calculadora/).
