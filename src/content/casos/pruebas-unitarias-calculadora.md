---
titulo: Pruebas unitarias de una calculadora
descripcion: "Diseñar y automatizar las pruebas de una clase Calculadora en Java (JUnit 5) y en Python (pytest y unittest): particiones, valores límite, excepciones, fallos encontrados y su corrección."
tipo: caso
asignaturas: [produccion]
extras: [comandos]
etiquetas: [JUnit, pytest, unittest, pruebas unitarias, valores límite, desbordamiento, Integer.MIN_VALUE, Java, Python, parametrizados]
actualizado: 2026-11-30
---

> [!NOTE] Código propio
> El código y los resultados son de este ejemplo. Los tests Java se ejecutaron con JUnit
> 5.14 y JDK 22 (compilando para Java 11); los de Python, con Python 3.13.

## Contexto

Tenemos una clase `Calculadora` de enteros con siete operaciones: sumar, restar,
multiplicar, dividir, valor absoluto, potencia y si un número es par. Hay que comprobar
que funciona **con una batería de tests automática**: sin pedir números por teclado y
probando los casos que el programador no tuvo en cuenta.

```java
public class Calculadora {
    public int sumar(int a, int b)       { return a + b; }
    public int restar(int a, int b)      { return a - b; }
    public int multiplicar(int a, int b) { return a * b; }
    public int dividir(int a, int b)     { return a / b; }
    public int valorAbsoluto(int a)      { return Math.abs(a); }
    public int potencia(int base, int exponente) { return (int) Math.pow(base, exponente); }
    public boolean esPar(int a)          { return a % 2 == 0; }
}
```

## Entorno

- Java 11 o superior con [JUnit 5](../../herramientas/junit/) (Maven: `mvn test`).
- Python 3 con [pytest](../../herramientas/pytest/) o `unittest`.
- Teoría: [Técnicas de caja negra](../../conceptos/tecnicas-de-caja-negra/) y
  [Pruebas unitarias](../../conceptos/pruebas-unitarias/).

## Desarrollo

### 1. Diseñar los casos

Un `int` de Java va de `-2 147 483 648` (`Integer.MIN_VALUE`) a `2 147 483 647`
(`Integer.MAX_VALUE`). Particiones: positivos, negativos y cero. Límites: los extremos
del tipo y el cero. Conjetura de errores: dividir entre cero, exponente negativo,
resultados que no caben.

| Operación | Casos normales | Límites y errores | Esperado |
| --- | --- | --- | --- |
| `sumar` | `2+3`, `-2+-3`, `-2+3`, `0+0` | `MAX_VALUE + 1` | Error, no un negativo |
| `dividir` | `10/2`, `7/2`, `-7/2`, `0/5` | `10/0` · `MIN_VALUE / -1` | Excepción · error |
| `valorAbsoluto` | `5`, `-5`, `0`, `±MAX_VALUE` | `MIN_VALUE` | Nunca negativo |
| `potencia` | `2^10`, `5^0`, `(-2)^3`, `0^0` | `2^31` · `2^-1` | Error · excepción |
| `esPar` | `0`, `2`, `-4`, `1`, `-3` | `MIN_VALUE`, `MAX_VALUE` | Par · impar |

### 2. Escribir los tests en Java

`src/test/java/CalculadoraTest.java`. Se agrupan por operación con `@Nested` y los datos
van en `@CsvSource` y `@ValueSource`:

```java
import org.junit.jupiter.api.*;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import org.junit.jupiter.params.provider.ValueSource;
import static org.junit.jupiter.api.Assertions.*;

class CalculadoraTest {

    Calculadora calc;

    @BeforeEach
    void setUp() { calc = new Calculadora(); }

    @Nested @DisplayName("Sumar")
    class Sumar {
        @ParameterizedTest(name = "{0} + {1} = {2}")
        @CsvSource({ "2, 3, 5", "-2, -3, -5", "-2, 3, 1", "0, 0, 0" })
        void casosNormales(int a, int b, int esperado) {
            assertEquals(esperado, calc.sumar(a, b));
        }

        @Test @DisplayName("MAX_VALUE + 1 no debe dar un negativo")
        void desbordamiento() {
            assertThrows(ArithmeticException.class, () -> calc.sumar(Integer.MAX_VALUE, 1));
        }
    }

    @Nested @DisplayName("Dividir")
    class Dividir {
        @ParameterizedTest(name = "{0} / {1} = {2}")
        @CsvSource({ "10, 2, 5", "7, 2, 3", "-7, 2, -3", "0, 5, 0" })
        void casosNormales(int a, int b, int esperado) {
            assertEquals(esperado, calc.dividir(a, b));
        }

        @Test
        void entreCeroLanzaExcepcion() {
            assertThrows(ArithmeticException.class, () -> calc.dividir(10, 0));
        }

        @Test @DisplayName("MIN_VALUE / -1 no cabe en un int")
        void desbordamiento() {
            assertThrows(ArithmeticException.class, () -> calc.dividir(Integer.MIN_VALUE, -1));
        }
    }

    @Nested @DisplayName("Valor absoluto")
    class ValorAbsoluto {
        @ParameterizedTest
        @ValueSource(ints = { 5, -5, 0, Integer.MAX_VALUE, -Integer.MAX_VALUE })
        void nuncaNegativo(int a) {
            assertTrue(calc.valorAbsoluto(a) >= 0);
        }

        @Test @DisplayName("abs(MIN_VALUE) no puede ser negativo")
        void minValue() {
            assertTrue(calc.valorAbsoluto(Integer.MIN_VALUE) >= 0);
        }
    }

    @Nested @DisplayName("Potencia")
    class Potencia {
        @ParameterizedTest(name = "{0}^{1} = {2}")
        @CsvSource({ "2, 10, 1024", "5, 0, 1", "-2, 3, -8", "0, 0, 1" })
        void casosNormales(int base, int exp, int esperado) {
            assertEquals(esperado, calc.potencia(base, exp));
        }

        @Test @DisplayName("2^31 no cabe en un int")
        void desbordamiento() {
            assertThrows(ArithmeticException.class, () -> calc.potencia(2, 31));
        }

        @Test @DisplayName("Exponente negativo")
        void exponenteNegativo() {
            assertThrows(IllegalArgumentException.class, () -> calc.potencia(2, -1));
        }
    }

    @ParameterizedTest(name = "esPar({0})")
    @ValueSource(ints = { 0, 2, -4, Integer.MIN_VALUE })
    void pares(int n) { assertTrue(calc.esPar(n)); }

    @ParameterizedTest(name = "esImpar({0})")
    @ValueSource(ints = { 1, -3, Integer.MAX_VALUE })
    void impares(int n) { assertFalse(calc.esPar(n)); }
}
```

### 3. Ejecutar y leer los fallos

```bash
mvn test
```

```text
FAILED  MAX_VALUE + 1 no debe dar un negativo   Expected ArithmeticException, but nothing was thrown
FAILED  MIN_VALUE / -1 no cabe en un int        Expected ArithmeticException, but nothing was thrown
FAILED  abs(MIN_VALUE) no puede ser negativo    expected: <true> but was: <false>
FAILED  2^31 no cabe en un int                  Expected ArithmeticException, but nothing was thrown
FAILED  Exponente negativo                      Expected IllegalArgumentException, but nothing was thrown
[ 30 tests found ]  [ 25 tests successful ]  [ 5 tests failed ]
```

Los casos normales pasan todos. Los cinco fallos están **en los límites**, que es donde
la tabla del paso 1 decía que había que mirar:

| Fallo | Qué pasa realmente |
| --- | --- |
| `MAX_VALUE + 1` | Da `-2147483648`: el `int` **desborda** y da la vuelta en silencio |
| `MIN_VALUE / -1` | Da `MIN_VALUE` otra vez: el resultado real (`2^31`) no cabe |
| `abs(MIN_VALUE)` | Devuelve `MIN_VALUE`, **negativo**: no existe su positivo en un `int` |
| `2^31` | `(int) Math.pow` recorta a `2147483647` sin avisar: resultado falso |
| `2^-1` | `(int) 0.5` da `0`: un resultado inventado en vez de un error |

> [!WARNING] Por qué importa en seguridad
> Los desbordamientos de enteros son una debilidad catalogada
> ([CWE-190](../../conceptos/cwe/), *Integer Overflow*). Un tamaño, un precio o un índice
> que "da la vuelta" puede saltarse una comprobación o reservar menos memoria de la
> necesaria.

### 4. Corregir la clase

Los métodos `Math.*Exact` lanzan `ArithmeticException` si el resultado no cabe:

```java
public class Calculadora {

    public int sumar(int a, int b)       { return Math.addExact(a, b); }
    public int restar(int a, int b)      { return Math.subtractExact(a, b); }
    public int multiplicar(int a, int b) { return Math.multiplyExact(a, b); }

    public int dividir(int a, int b) {
        if (a == Integer.MIN_VALUE && b == -1) {
            throw new ArithmeticException("Desbordamiento: el resultado no cabe en un int");
        }
        return a / b;                       // b == 0 ya lanza ArithmeticException
    }

    public int valorAbsoluto(int a) {
        if (a == Integer.MIN_VALUE) {
            throw new ArithmeticException("Desbordamiento: |MIN_VALUE| no cabe en un int");
        }
        return Math.abs(a);
    }

    public int potencia(int base, int exponente) {
        if (exponente < 0) {
            throw new IllegalArgumentException("El exponente no puede ser negativo");
        }
        int resultado = 1;
        for (int i = 0; i < exponente; i++) {
            resultado = Math.multiplyExact(resultado, base);
        }
        return resultado;
    }

    public boolean esPar(int a) { return a % 2 == 0; }
}
```

El test de `abs(MIN_VALUE)` cambia a lo que ahora se espera:

```java
assertThrows(ArithmeticException.class, () -> calc.valorAbsoluto(Integer.MIN_VALUE));
```

```text
[ 30 tests found ]  [ 30 tests successful ]  [ 0 tests failed ]
```

Estos 30 tests quedan como **pruebas de regresión**: si alguien vuelve a escribir
`return a + b;`, el test del desbordamiento lo detecta.

### 5. Lo mismo en Python

Los enteros de Python **no desbordan** (`2**31 - 1 + 1` da `2147483648`), así que los
límites interesantes son otros: la división entera `//` redondea hacia abajo
(`-7 // 2 == -4`, en Java `-3`), `2 ** -1` devuelve el decimal `0.5`, y una calculadora
"de enteros" acepta `4.0` o `True` sin quejarse (`True + 1 == 2`).

Versión corregida, `calculadora.py`:

```python
class Calculadora:
    """Calculadora de enteros con el mismo comportamiento que la versión Java."""

    @staticmethod
    def _entero(*valores):
        for v in valores:
            # bool es subclase de int en Python: True + 1 == 2
            if not isinstance(v, int) or isinstance(v, bool):
                raise TypeError(f"Se esperaba un entero, no {type(v).__name__}")

    def sumar(self, a, b):
        self._entero(a, b)
        return a + b

    def dividir(self, a, b):
        self._entero(a, b)
        if b == 0:
            raise ZeroDivisionError("No se puede dividir entre cero")
        cociente = abs(a) // abs(b)              # truncar hacia cero, como Java
        return cociente if (a >= 0) == (b > 0) else -cociente

    def potencia(self, base, exponente):
        self._entero(base, exponente)
        if exponente < 0:
            raise ValueError("El exponente no puede ser negativo")
        return base ** exponente

    def es_par(self, a):
        self._entero(a)
        return a % 2 == 0

    # restar, multiplicar y valor_absoluto: igual que sumar
```

Tests con pytest, `tests/test_calculadora.py`:

```python
import pytest
from calculadora import Calculadora


@pytest.fixture
def calc():
    return Calculadora()


@pytest.mark.parametrize("a, b, esperado", [
    (2, 3, 5), (-2, -3, -5), (-2, 3, 1), (0, 0, 0),
    (2**31 - 1, 1, 2**31),          # en Python no hay desbordamiento
])
def test_sumar(calc, a, b, esperado):
    assert calc.sumar(a, b) == esperado


@pytest.mark.parametrize("a, b, esperado", [
    (10, 2, 5), (7, 2, 3), (-7, 2, -3), (7, -2, -3), (0, 5, 0),
])
def test_dividir_trunca_hacia_cero(calc, a, b, esperado):
    assert calc.dividir(a, b) == esperado


def test_dividir_entre_cero(calc):
    with pytest.raises(ZeroDivisionError, match="cero"):
        calc.dividir(10, 0)


@pytest.mark.parametrize("base, exp, esperado", [
    (2, 10, 1024), (5, 0, 1), (-2, 3, -8), (0, 0, 1),
])
def test_potencia(calc, base, exp, esperado):
    assert calc.potencia(base, exp) == esperado


def test_potencia_exponente_negativo(calc):
    with pytest.raises(ValueError):
        calc.potencia(2, -1)


@pytest.mark.parametrize("n", [0, 2, -4, -(2**31)])
def test_pares(calc, n):
    assert calc.es_par(n)


@pytest.mark.parametrize("n", [1, -3, 2**31 - 1])
def test_impares(calc, n):
    assert not calc.es_par(n)


@pytest.mark.parametrize("valor", ["4", 4.0, None, True])
def test_rechaza_lo_que_no_es_entero(calc, valor):
    with pytest.raises(TypeError):
        calc.sumar(valor, 1)
```

```bash
pytest -v
```

Contra la versión ingenua (`a // b`, `base ** exponente`, sin validar tipos) fallan 6 de
27: las dos divisiones con negativos, el mensaje de dividir entre cero, el exponente
negativo, `4.0` y `True`. `"4"` y `None` ya lanzaban `TypeError` por sí solos. Con la
versión corregida pasan los 27.

La misma idea con `unittest`, sin instalar nada:

```python
import unittest
from calculadora import Calculadora


class CalculadoraTest(unittest.TestCase):

    def setUp(self):
        self.calc = Calculadora()

    def test_sumar(self):
        for a, b, esperado in [(2, 3, 5), (-2, 3, 1), (0, 0, 0)]:
            with self.subTest(a=a, b=b):
                self.assertEqual(esperado, self.calc.sumar(a, b))

    def test_dividir_trunca_hacia_cero(self):
        self.assertEqual(-3, self.calc.dividir(-7, 2))

    def test_dividir_entre_cero(self):
        with self.assertRaises(ZeroDivisionError):
            self.calc.dividir(10, 0)

    def test_potencia_exponente_negativo(self):
        with self.assertRaises(ValueError):
            self.calc.potencia(2, -1)

    def test_es_par(self):
        self.assertTrue(self.calc.es_par(-4))
        self.assertFalse(self.calc.es_par(-3))


if __name__ == "__main__":
    unittest.main()
```

```bash
python -m unittest -v
```

## Errores típicos

> [!ERROR] Lanzar los tests desde un `main` con `Scanner` o `input()`
> Si los datos los teclea una persona, la prueba no es automática ni repetible, y nunca
> se prueban los límites salvo que alguien los escriba. Los datos van en el propio test
> (`@CsvSource`, `parametrize`) y el framework decide si pasa o falla.

> [!ERROR] Calcular el valor esperado con la misma operación
> `assertEquals(a + b, calc.sumar(a, b))` pasa aunque haya desbordamiento, porque el test
> desborda igual. El esperado se escribe a mano o se calcula de otra forma.

> [!ERROR] Un `if` dentro del test que se salta el caso difícil
> `if (b != 0) assertEquals(...)` deja la división entre cero sin probar. Cada caso,
> también el de error, va en su propio test con `assertThrows`.

## Conclusiones

- Los casos normales casi nunca fallan: los errores están en los **límites** del tipo y
  en las entradas que nadie esperaba.
- Un test que espera una excepción es tan importante como uno que espera un número.
- Java y Python fallan en sitios distintos: desbordamientos en Java; redondeo de `//`,
  decimales y tipos en Python. Hay que conocer el lenguaje para elegir los límites.
- Una vez corregido, cada test se queda como prueba de regresión.
