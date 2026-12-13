# Test with Actions

Repositorio de práctica del curso **Test with Actions** de GitHub Skills, generado desde la plantilla `skills/test-with-actions`. Su objetivo es practicar la automatización de pruebas con GitHub Actions sobre un módulo pequeño de Python.

## Contenido

- `src/calculations.py` — funciones de ejemplo: `area_of_circle(radius)`, `get_nth_fibonacci(n)` y `divide_by_zero()` (esta última sirve para comprobar cómo se comporta una prueba que falla).
- `tests/calculations_test.py` — pruebas unitarias con `unittest` para el módulo anterior.
- `.github/workflows/python-package.yml` — flujo **Python package**: en cada pull request hacia `main` prueba con Python 3.10, 3.11 y 3.12, instala las dependencias, verifica la sintaxis con `flake8` y ejecuta `pytest`.
- `.github/workflows/python-coverage.yml` — flujo **Python coverage**: en cada pull request hacia `main` ejecuta las pruebas con cobertura y publica el resumen en el propio pull request.
- `.github/workflows/0-welcome.yml` a `4-final-step.yml` — flujos de avance del curso de GitHub Skills.
- `requirements.txt` — dependencias de desarrollo y prueba (`pytest`, `flake8`, `coverage`, entre otras).
- `.devcontainer/` — configuración del entorno de desarrollo en contenedor.

## Ejecutar las pruebas localmente

```bash
pip install -r requirements.txt
pytest
```

## Seguridad

Este repositorio no contiene claves, tokens ni credenciales. No se deben añadir secretos al código: si un flujo los necesitara, deben configurarse como secretos de GitHub Actions.

## Licencia

MIT. Consulta el archivo [`LICENSE`](LICENSE). El material del curso pertenece a GitHub Skills.
