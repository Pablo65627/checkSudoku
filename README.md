Sudoku ✅

Proyecto desarrollado en Python para comprobar la validez de un tablero de Sudoku mediante diferentes funciones de verificación.

📋 Descripción

Este proyecto permite validar un tablero de Sudoku de 9x9 comprobando que cumple las reglas fundamentales del juego:

Los números deben pertenecer al rango permitido (del 1 al 9).
No puede haber números repetidos en una misma fila.
No puede haber números repetidos en una misma columna.
Las subcuadrículas de 3x3 no pueden contener números repetidos.
La validación completa se realiza combinando todas las comprobaciones anteriores.

Cada comprobación está implementada en un módulo independiente para facilitar el mantenimiento, la reutilización del código y la realización de pruebas unitarias.

📂 Estructura del proyecto
text
checksudoku/
│
├── src/
│   ├── checkSudoku.py
│   ├── checkColumna.py
│   ├── checkCuadratica.py
│   ├── checkFila.py
│   ├── checkNum.py
│   └── checkNumerosRango.py
│
├── casosTest/
│   └── casosTestSudoku.py
│
├── README.md
└── .gitignore

🛠️ Módulos
Archivo	Funcionalidad
checkSudoku.py	Realiza la validación completa del tablero.
checkColumna.py	Comprueba que las columnas no tengan números repetidos.
checkCuadratica.py	Verifica que las subcuadrículas de 3x3 sean válidas.
checkFila.py	Comprueba que las filas no tengan números repetidos.
checkNum.py	Comprueba que los valores introducidos sean números enteros.
checkNumerosRango.py	Comprueba que los números estén dentro del rango del 1 al 9.
🧪 Casos de prueba

Los casos de prueba se encuentran en la carpeta casosTest, en el archivo:

text
casosTest/casosTestSudoku.py


Se utiliza el módulo unittest de Python para comprobar el funcionamiento de las diferentes validaciones.

Para ejecutar las pruebas, utiliza:

bash
python3 -m unittest discover -s casosTest -v

🚀 Instalación
1. Clonar el repositorio
bash
git clone https://github.com/T0T11/checksudoku.git

2. Acceder a la carpeta del proyecto
bash
cd checksudoku

3. Crear un entorno virtual

En Linux/macOS:

bash
python3 -m venv venv

4. Activar el entorno virtual

En Linux/macOS:

bash
source venv/bin/activate


En Windows:

bash
venv\Scripts\activate

5. Ejecutar las pruebas
bash
python3 -m unittest discover -s casosTest -v

🌿 Organización de ramas

El proyecto utiliza Git para gestionar el desarrollo mediante diferentes ramas.

main: contiene el proyecto completo con todos los módulos de validación.
develop: contiene el módulo principal checkSudoku.py.
checkColumna.py: desarrollo de la comprobación de columnas.
checkCuadratica.py: desarrollo de la comprobación de subcuadrículas.
checkFila.py: desarrollo de la comprobación de filas.
checkNum.py: desarrollo de la comprobación del tipo de datos.
checkNumerosRango.py: desarrollo de la comprobación del rango numérico.

Las ramas de funcionalidades se fusionan con develop y posteriormente se integran en main.

💻 Tecnologías utilizadas
Python 3.
Git.
GitHub.
Visual Studio Code.
Unittest para las pruebas unitarias.

Proyecto Sudoku desarrollado como práctica de programación en Python y gestión de versiones con Git y GitHub.