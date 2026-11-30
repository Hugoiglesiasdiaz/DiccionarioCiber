---
titulo: pytest
descripcion: "Framework de pruebas para Python: tests con assert, excepciones, fixtures, parametrización, marcas para saltar tests y opciones de la línea de comandos."
tipo: herramienta
asignaturas: [produccion]
extras: [comandos]
etiquetas: [pytest, Python, pruebas unitarias, assert, fixtures, parametrize, raises, approx, cobertura, unittest]
actualizado: 2026-11-30
---

## Qué es

**pytest** es el framework de pruebas más usado en Python. Los tests son **funciones**
cuyo nombre empieza por `test_`, y se comprueba con el `assert` normal de Python: si
falla, pytest muestra los valores que se comparaban. También ejecuta los tests escritos
con `unittest`. La teoría está en [Pruebas unitarias](../../conceptos/pruebas-unitarias/).

## Para qué sirve

- Automatizar las pruebas unitarias de funciones y clases Python.
- Repetir todas las pruebas tras cada cambio (regresión), en local o en CI.
- Reutilizar la preparación con *fixtures*, probar muchos valores con `parametrize` y
  medir la cobertura con `pytest-cov`.

## Instalación

```bash
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install pytest pytest-cov
```

Estructura habitual:

```text
proyecto/
├── calculadora.py
└── tests/
    └── test_calculadora.py
```

pytest encuentra solo los ficheros `test_*.py` (o `*_test.py`), las funciones `test_*` y
las clases `Test*`.

## Comandos habituales

```bash
pytest                                  # todos los tests
pytest -v                               # detallado: un test por línea
pytest -q                               # resumido
pytest tests/test_calculadora.py        # un fichero
pytest tests/test_calculadora.py::test_dividir   # un test
pytest -k "dividir and not cero"        # por nombre
pytest -x                               # parar en el primer fallo
pytest --lf                             # solo los que fallaron la última vez
pytest -s                               # mostrar los print
pytest -m lento                         # solo los marcados con @pytest.mark.lento
pytest --cov=calculadora --cov-report=term-missing   # cobertura (pytest-cov)
```

## Comprobaciones

```python
import pytest
from calculadora import Calculadora

def test_sumar():
    assert Calculadora().sumar(2, 3) == 5

def test_es_par():
    calc = Calculadora()
    assert calc.es_par(4)
    assert not calc.es_par(3)

def test_decimales():
    assert 0.1 + 0.2 == pytest.approx(0.3)

def test_dividir_entre_cero():
    with pytest.raises(ZeroDivisionError):
        Calculadora().dividir(10, 0)

def test_mensaje_de_error():
    with pytest.raises(ValueError, match="positiva"):     # match es una regex
        Cuenta(100).ingresar(-50)
```

## Fixtures

Una *fixture* prepara lo que necesitan los tests. Se pide poniendo su nombre como
parámetro. Lo que va después del `yield` se ejecuta al terminar (limpieza).

```python
@pytest.fixture
def calc():
    return Calculadora()              # nueva en cada test

@pytest.fixture(scope="module")
def conexion():
    con = abrir_conexion()            # una vez para todo el fichero
    yield con
    con.close()

def test_restar(calc):
    assert calc.restar(5, 3) == 2
```

Las *fixtures* compartidas entre ficheros van en `tests/conftest.py`. Algunas vienen
incluidas: `tmp_path` (carpeta temporal), `capsys` (capturar la salida),
`monkeypatch` (cambiar variables de entorno o funciones).

## Parametrizar

```python
@pytest.mark.parametrize("a, b, esperado", [
    (2, 3, 5),
    (-1, 1, 0),
    (0, 0, 0),
], ids=["positivos", "opuestos", "ceros"])
def test_sumar(calc, a, b, esperado):
    assert calc.sumar(a, b) == esperado
```

## Marcas

| Marca | Para qué |
| --- | --- |
| `@pytest.mark.skip(reason="…")` | No ejecutarlo |
| `@pytest.mark.skipif(sys.platform == "win32", reason="…")` | Saltarlo según el entorno |
| `@pytest.mark.xfail` | Se espera que falle (fallo conocido) |
| `@pytest.mark.parametrize(...)` | Varios juegos de datos |
| `@pytest.mark.lento` | Marca propia para filtrar con `-m` (registrarla en `pytest.ini`) |

## La alternativa incluida: unittest

Sin instalar nada, Python trae `unittest`, con clases al estilo JUnit:

```python
import unittest
from calculadora import Calculadora

class CalculadoraTest(unittest.TestCase):
    def setUp(self):
        self.calc = Calculadora()

    def test_sumar(self):
        self.assertEqual(5, self.calc.sumar(2, 3))

    def test_dividir_entre_cero(self):
        with self.assertRaises(ZeroDivisionError):
            self.calc.dividir(10, 0)

if __name__ == "__main__":
    unittest.main()
```

```bash
python -m unittest -v                 # descubre test*.py
pytest                                # también los ejecuta
```

## Errores típicos

> [!ERROR] `collected 0 items`
> El fichero o la función no empiezan por `test_`, o pytest se lanza desde otra carpeta.

> [!ERROR] `ModuleNotFoundError` al importar el código
> pytest no encuentra el módulo. Lánzalo desde la raíz del proyecto con
> `python -m pytest` o añade `pythonpath = .` en `pytest.ini`.

> [!ERROR] Comparar decimales con `==`
> `0.1 + 0.2 == 0.3` es `False`. Usa `pytest.approx`.

## Ejemplo práctico

La misma batería que en Java, en Python: [Pruebas unitarias de una
calculadora](../../casos/pruebas-unitarias-calculadora/).

## Advertencias

- Que todos los tests pasen no significa que el código no tenga fallos: solo que no los
  tiene en los casos probados. Incluye valores límite y entradas no válidas.
- Python no comprueba tipos: si la función solo debe aceptar enteros, pruébalo con `4.0`
  o `True`, que de otro modo pasan sin error.
- Una cobertura del 100 % indica que se ejecutó cada línea, no que se comprobara bien.
