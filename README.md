# Python para Data Science Alura-Store
Primer Challenge dedicado a Data Science.

# 🛍️ Análisis de Ventas - Tiendas

Este proyecto tiene como propósito realizar un **análisis exploratorio de datos (EDA)** de las ventas de distintas tiendas.  
Se utilizan dos fuentes de datos (`tienda_1.csv` y `tienda_2.csv`) para unificarlas, limpiar inconsistencias y obtener **insights visuales** sobre el comportamiento de las ventas.

---

## 📂 Estructura del Proyecto
```
├── tienda_1.csv # Datos de ventas de la primera tienda
├── tienda_2.csv # Datos de ventas de la segunda tienda
├── analisis_tiendas.ipynb # Notebook con todo el análisis
├── requirements.txt # Librerías necesarias
└── README.md # Documentación del proyecto
```

---

## 📊 Ejemplos de Insights y Gráficos

Algunos resultados obtenidos:

- 📈 Evolución de ventas en el tiempo, mostrando picos estacionales.  
- 🛒 Productos más vendidos en cada tienda.  
- 💸 Comparación de ingresos entre **Tienda 1** y **Tienda 2**.  
- 📦 Distribución de ventas por categorías de productos.

Ejemplo de gráfico generado:

```
python
import matplotlib.pyplot as plt

ventas_por_tienda = df.groupby("tienda")["ventas"].sum()
ventas_por_tienda.plot(kind="bar")
plt.title("Ventas Totales por Tienda")
plt.show()
```

El resultado es un gráfico de barras donde se observa qué tienda vende más en total.

---

⚙️ Instrucciones de Ejecución

1. Clonar este repositorio:

```
git clone https://github.com/USUARIO/NOMBRE_REPO.git
cd NOMBRE_REPO
```

2. Instalar las dependencias:

```
pip install -r requirements.txt
```

3. Abrir notebook en Jupyter:

```
jupyter notebook analisis_tiendas.ipynb
```

4. Ejecutar celda por celda para efectuar el analisis.
