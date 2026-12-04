# Sudoku ✅

Proyecto desarrollado en Python para comprobar la validez de un tablero de Sudoku mediante diferentes funciones de verificación.

## 📋 Descripción

El proyecto permite validar un tablero de Sudoku comprobando:

* Que los números estén dentro del rango permitido (1-9).
* Que no existan números repetidos en una misma fila.
* Que no existan números repetidos en una misma columna.
* Que las subcuadrículas de 3x3 sean válidas.
* Que el tablero completo cumpla todas las reglas del Sudoku.

## 📂 Estructura del proyecto

```text
checksudoku/
├── src/
│   ├── checkSudoku.py
│   ├── checkColumna.py
│   ├── checkCuadratica.py
│   ├── checkFila.py
│   ├── checkNum.py
│   └── checkNumerosRango.py
├── casosTest/
│   └── casosTestSudoku.py
├── README.md
└── .gitignore
```

## 🛠️ Módulos

| Archivo | Funcionalidad |
| :--- | :--- |
| `checkSudoku.py` | Comprueba la validez completa del Sudoku. |
| `checkColumna.py` | Comprueba las columnas. |
| `checkCuadratica.py` | Comprueba las subcuadrículas 3x3. |
| `checkFila.py` | Comprueba las filas. |
| `checkNum.py` | Comprueba que no haya números repetidos. |
| `checkNumerosRango.py` | Comprueba que los números estén entre 1 y 9. |

## 🚀 Instalación

Clonar el repositorio:

```bash
git clone URL_DEL_REPOSITORIO
cd checksudoku
```

Crear un entorno virtual:

Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

Ejecutar las pruebas:

```bash
python3 -m unittest discover -s casosTest -v
```

