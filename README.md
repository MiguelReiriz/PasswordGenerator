# PasswordGenerator

Generador de contraseñas con interfaz gráfica (Tkinter) escrito en **Python** como proyecto de aprendizaje.

## Funcionalidades

- Eliges la longitud de la contraseña.
- Puedes combinar letras, dígitos y signos de puntuación mediante casillas.
- Si no marcas ninguna casilla, genera una contraseña con todos los caracteres disponibles.
- Valida que la longitud sea un número y muestra la contraseña generada en la ventana.

## Requisitos

- Python 3
- Tkinter (incluido en Python en Windows y macOS; en Linux instala `python3-tk`)

## Cómo ejecutarlo

```bash
python PasswordGenerator.py
```

## Nota

Es un proyecto educativo de 2024: usa el módulo `random` de la biblioteca estándar, que no está pensado para criptografía. Para generar contraseñas reales conviene usar `secrets`.
