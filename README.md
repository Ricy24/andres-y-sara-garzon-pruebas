# Andres y Sara Garzon - Pruebas Unitarias

Ejercicios resueltos en Python con sus pruebas unitarias usando **pytest**.

## Contenido

| # | Ejercicio | Funcion |
|---|-----------|---------|
| 01 | Suma con validacion de tipos | `sumar` |
| 02 | Numero par | `es_par` |
| 03 | Celsius a Fahrenheit | `celsius_a_fahrenheit` |
| 04 | Descuento de precio | `aplicar_descuento` |
| 05 | Mayor de edad | `es_mayor_de_edad` |
| 06 | Longitud de password | `validar_longitud_password` |
| 07 | Factorial | `factorial` |
| 08 | Mayor de una lista | `obtener_mayor` |
| 09 | Palindromo | `es_palindromo` |
| 10 | Clasificar nota | `clasificar_nota` |
| 11 | Division segura | `division_segura` |
| 12 | Procesar usuario | `procesar_usuario` |

## Estructura

```
src/
  ejercicio_01.py ... ejercicio_12.py
  tests/
    test_ejercicio_01.py ... test_ejercicio_12.py
requirements.txt
```

## Instalacion

```bash
pip install -r requirements.txt
```

## Ejecutar las pruebas

```bash
python -m pytest -v
```

Resultado esperado: **67 pruebas aprobadas**.
