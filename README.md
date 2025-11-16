# ⭐ Algoritmo A* (A Estrella)

Implementación del algoritmo de búsqueda A* (A Estrella) en Python con visualización animada usando Matplotlib.

## 📋 Descripción

Este proyecto implementa el algoritmo de búsqueda A* para encontrar el camino óptimo desde un punto de inicio hasta un objetivo, evitando obstáculos de diferentes formas (triángulo, trapecio y hexágono) en un espacio 2D.

## ✨ Características

- ✅ Implementación completa del algoritmo A* con heurística de distancia Manhattan
- ✅ Detección de colisiones con obstáculos de diferentes formas geométricas
- ✅ Visualización animada del proceso de búsqueda
- ✅ Código completamente comentado en español
- ✅ Soporte para múltiples tipos de obstáculos (triángulo, trapecio, hexágono)

## 🔧 Tecnologías Utilizadas

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white)

---

## 📦 Requisitos

- 🐍 Python 3.x
- 📊 numpy
- 📈 matplotlib

## 🚀 Instalación

1. Clona el repositorio:
```bash
git clone https://github.com/LuisMatla/aestrella.git
cd aestrella
```

2. Instala las dependencias:
```bash
pip install numpy matplotlib
```

## 💻 Uso

Ejecuta el script:
```bash
python aestrella.py
```

El programa mostrará una animación que visualiza:
- 🟡 **Punto de inicio** (amarillo)
- 🟢 **Punto objetivo** (verde)
- 🔵 **Nodos por visitar** (azul)
- 🔴 **Nodos visitados** (rojo)
- 🟣 **Obstáculos** (triángulo rosa, trapecio naranja, hexágono marrón)

## 🔬 Algoritmo A*

El algoritmo A* combina:
- **g(n)**: Coste real desde el nodo inicial hasta el nodo n
- **h(n)**: Heurística estimada desde el nodo n hasta el objetivo (distancia Manhattan)
- **f(n) = g(n) + h(n)**: Función de evaluación total

El algoritmo garantiza encontrar el camino óptimo si la heurística es admisible (nunca sobreestima el coste real).

## 🏗️ Estructura del Código

- `Obstaculo_triangulo`: Clase para detectar colisiones con triángulos
- `Obstaculo_hexagono`: Clase para detectar colisiones con hexágonos
- `Obstaculo_trapecio`: Clase para detectar colisiones con trapecios
- `Nodo`: Clase que representa un nodo en el espacio de búsqueda
  - Cálculo de heurística
  - Generación de nodos hijos
  - Evaluación de coste total
- `a_estrella()`: Función principal que implementa el algoritmo A*

## 📊 Visualización

La animación muestra paso a paso:
- El proceso de exploración del algoritmo
- Los nodos en la cola de prioridad (por visitar)
- Los nodos ya explorados (visitados)
- La trayectoria final encontrada

## 🎯 Ejemplo

El programa incluye un ejemplo con:
- **Punto inicial**: (-19, -19)
- **Punto objetivo**: (18, 15)
- **Obstáculos**:
  - Triángulo en la esquina inferior izquierda
  - Trapecio en el centro-derecha
  - Hexágono en el centro-inferior

## 👨‍💻 Autor

**Luis Fernando Contreras Matla**

## 📚 Información Académica

Esta práctica fue desarrollada como parte de la Experiencia Educativa:

**Materia:** Introducción a la Inteligencia Artificial

**Universidad:** Universidad Veracruzana

**Facultad:** Ingeniería Eléctrica y Electrónica

**Docente:** Luis Felipe Marín Urias

## 📄 Licencia

Este proyecto es de código abierto y está disponible para uso educativo.

