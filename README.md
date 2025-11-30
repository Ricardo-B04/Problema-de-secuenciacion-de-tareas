# Problema de Secuenciación de Tareas en Máquina Única

Implementación de un problema de scheduling con costos de earliness (retención) y tardiness (penalización), resuelto mediante programación lineal entera mixta (MILP) y un algoritmo genético.

## 📋 Descripción del Problema

Dado un conjunto de tareas a secuenciar en una sola máquina, cada tarea tiene:
- **Tiempo de procesamiento** ($t_i$)
- **Fecha límite** ($d_i$)
- **Costo de retención** ($h_i$): por completar antes de tiempo
- **Costo de penalización** ($c_i$): por completar después de tiempo

**Objetivo**: Minimizar el costo total de earliness y tardiness.

### Datos del Problema

| Tarea | $t_i$ | $d_i$ | $h_i$ | $c_i$ |
|:-----:|:-----:|:-----:|:-----:|:-----:|
| 1 | 10 | 15 | 3 | 10 |
| 2 | 8 | 20 | 2 | 22 |
| 3 | 6 | 10 | 5 | 10 |
| 4 | 7 | 30 | 4 | 8 |
| 5 | 4 | 12 | 6 | 15 |

## 🛠️ Métodos Implementados

### 1. Solución Exacta (PuLP)
- Modelo MILP con variables binarias de asignación
- Solver CBC (COIN-OR Branch and Cut)
- Garantiza solución óptima global

### 2. Algoritmo Genético
| Parámetro | Valor |
|:----------|:------|
| Tipo de cromosoma | Permutación |
| Tamaño de población | 50 |
| Generaciones | 100 |
| Probabilidad de cruce | 0.85 |
| Probabilidad de mutación | 0.15 |
| Selección | Torneo (k=3) |
| Cruce | OX1 (Order Crossover) |
| Mutación | Swap |
| Reemplazo | Elitismo |

## 📊 Resultados

| Método | Secuencia | Costo Total |
|:-------|:----------|:------------|
| PuLP (Exacto) | [3, 5, 2, 1, 4] | 206 |
| Algoritmo Genético | [3, 5, 2, 1, 4] | 206 |

✅ El algoritmo genético encontró la **solución óptima**.

## 🚀 Instalación

```bash
# Clonar el repositorio
git clone <url-del-repositorio>
cd "Problema de secuenciación de tareas"

# Crear entorno virtual (opcional)
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate

# Instalar dependencias
pip install -r requirements.txt
```

## 📁 Estructura del Proyecto

```
Problema de secuenciación de tareas/
├── secuenciacion_tareas.ipynb  # Notebook principal
├── requirements.txt            # Dependencias
└── README.md                   # Este archivo
```

## 📖 Contenido del Notebook

1. **Descripción del Problema** - Definición matemática y datos
2. **Modelo Matemático (MILP)** - Formulación con variables de decisión y restricciones
3. **Solución Exacta (PuLP)** - Implementación del modelo de optimización
4. **Diseño del Algoritmo Genético** - Tabla de parámetros y pseudocódigo académico
5. **Implementación del GA** - Código Python con operadores genéticos
6. **Visualizaciones** - Gráficas de convergencia, diagramas de Gantt, comparativas
7. **Conclusiones** - Análisis de resultados y trabajo futuro

## 🔧 Uso

Abrir el notebook `secuenciacion_tareas.ipynb` en Jupyter Notebook o VS Code y ejecutar todas las celdas secuencialmente.

```bash
jupyter notebook secuenciacion_tareas.ipynb
```

## 📈 Visualizaciones Incluidas

- **Gráfica de convergencia**: Evolución del fitness del GA por generación
- **Diagramas de Gantt**: Comparación visual de las secuencias
- **Gráficos de barras**: Costos por tarea y totales

## 🎓 Contexto Académico

Este proyecto fue desarrollado para el curso de **Algoritmos Matemáticos Bioinspirados** como parte del programa de Ciencia de Datos en el Tecnológico de Monterrey.

## 📝 Licencia

Proyecto académico - Uso educativo.

## 👤 Autor

Ricardo B.
