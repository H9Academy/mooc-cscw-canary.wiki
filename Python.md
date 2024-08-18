# Tutorial de Python para Métodos Numéricos y Jupyter Notebooks

## Introducción a Python

Python es un lenguaje de programación de alto nivel, interpretado y de propósito general, ampliamente utilizado en la ciencia de datos, análisis numérico y aprendizaje automático. Su sintaxis sencilla y su rica colección de bibliotecas lo convierten en una excelente opción para implementar métodos numéricos.

## Instalación de Python

Para comenzar a trabajar con Python, asegúrate de tenerlo instalado en tu sistema. Puedes instalar Python mediante el gestor de paquetes de tu sistema o utilizando Anaconda, que incluye Python y muchas bibliotecas útiles.

### Instalación en Mac o Linux

- **Usando Homebrew (Mac)**:

```bash
brew install python

```

- **Usando apt (Ubuntu/Linux)**:

```bash
sudo apt update
sudo apt install python3 python3-pip

```

### Instalación de Anaconda

1. Descarga el instalador de Anaconda desde [anaconda.com](https://www.anaconda.com/products/individual).
2. Sigue las instrucciones de instalación para tu sistema operativo.
3. Una vez instalado, puedes abrir Anaconda Navigator o usar la terminal.

### Instalación de Jupyter Notebooks

Si has instalado Anaconda, Jupyter Notebook ya está incluido. Si no, puedes instalarlo usando pip:

```bash
pip install notebook

```

Para iniciar Jupyter Notebook, ejecuta el siguiente comando en la terminal:

```bash
jupyter notebook

```

Esto abrirá una nueva ventana en tu navegador donde podrás crear y gestionar tus cuadernos.

## Librerías Útiles para Métodos Numéricos

A continuación, se presentan algunas de las bibliotecas más importantes que puedes utilizar en Python para realizar métodos numéricos:

### NumPy

NumPy es la biblioteca fundamental para la computación científica en Python. Proporciona soporte para arreglos multidimensionales y funciones matemáticas de alto rendimiento.

**Instalación**:

```bash
pip install numpy

```

**Ejemplo de uso**:

```python
import numpy as np

# Crear un arreglo
a = np.array([1, 2, 3, 4, 5])

# Calcular la media
mean_a = np.mean(a)
print("Media:", mean_a)

# Crear una matriz de 2x2
matrix = np.array([[1, 2], [3, 4]])

# Calcular la inversa de la matriz
inverse_matrix = np.linalg.inv(matrix)
print("Inversa de la matriz:\n", inverse_matrix)

```
### SciPy

SciPy es una biblioteca que se basa en NumPy y proporciona funciones adicionales para optimización, integración, interpolación, álgebra lineal y más.

**Instalación**:

```bash
pip install scipy

```

**Ejemplo de uso**:

```python
from scipy import integrate

# Definir una función
def f(x):
    return x**2

# Integrar la función de 0 a 1
result, error = integrate.quad(f, 0, 1)
print("Integral de x^2 de 0 a 1:", result)

```

### Matplotlib

Matplotlib es una biblioteca de visualización que permite crear gráficos estáticos, animados e interactivos en Python.

**Instalación**:

```bash
pip install matplotlib

```

**Ejemplo de uso**:

```python
import matplotlib.pyplot as plt

# Datos
x = np.linspace(0, 10, 100)
y = np.sin(x)

# Crear un gráfico
plt.plot(x, y)
plt.title("Gráfico de la función seno")
plt.xlabel("x")
plt.ylabel("sin(x)")
plt.grid()
plt.show()

```

### Pandas

Pandas es una biblioteca que proporciona estructuras de datos y herramientas de análisis de datos. Es especialmente útil para trabajar con datos tabulares.

**Instalación**:

```bash
pip install pandas

```

**Ejemplo de uso**:

```python
import pandas as pd

# Crear un DataFrame
data = {
    'A': [1, 2, 3],
    'B': [4, 5, 6]
}
df = pd.DataFrame(data)

# Calcular la suma de cada columna
suma = df.sum()
print("Suma de cada columna:\n", suma)

```

### Ejemplo Completo de Jupyter Notebook

Ahora que tienes las bibliotecas instaladas, puedes crear un nuevo cuaderno de Jupyter y ejecutar el siguiente código para realizar un análisis numérico simple:

```python
# Importar bibliotecas
import numpy as np
import matplotlib.pyplot as plt
from scipy import integrate

# Definir una función
def f(x):
    return np.sin(x)

# Calcular la integral de la función de 0 a π
result, error = integrate.quad(f, 0, np.pi)
print("Integral de sin(x) de 0 a π:", result)

# Crear un gráfico
x = np.linspace(0, 2 * np.pi, 100)
y = f(x)

plt.plot(x, y)
plt.title("Gráfico de la función seno")
plt.xlabel("x")
plt.ylabel("sin(x)")
plt.grid()
plt.show()

```

## Conclusión

Python, junto con bibliotecas como NumPy, SciPy, Matplotlib y Pandas, proporciona un entorno poderoso para realizar métodos numéricos y análisis de datos. Jupyter Notebooks permite documentar y compartir tu trabajo de manera interactiva, lo que lo convierte en una herramienta ideal para aprender y aplicar conceptos numéricos. Con este tutorial, estás listo para comenzar a explorar el mundo de los métodos numéricos utilizando Python. ¡Feliz codificación!
