# open-datasets
Repositorio centralizado de conjuntos de datos en formato CSV para prácticas académicas y proyectos abiertos.

---

## Catálogo de Datasets

| Archivo | Dimensiones | Fuente | Enlace Raw |
| :--- | :---: | :--- | :--- |
| `superstore_sales.csv` | 9,800 × 18 | Kaggle (Superstore Sales) | `https://raw.githubusercontent.com/IscoProjects/open-datasets/refs/heads/main/datasets/superstore_sales.csv` |
| `us_flights_network.csv` | 5,348 × 11 | Vega Datasets (`flights_airport` + `airports`) | `https://raw.githubusercontent.com/IscoProjects/open-datasets/refs/heads/main/datasets/us_flights_network.csv` |

---

## Descripción de los conjuntos de datos

### `superstore_sales.csv`
* **Descripción:** Registro transaccional de ventas minoristas de una cadena de tiendas departamentales en Estados Unidos (pedidos realizados entre 2015 y 2018).
* **Contenido (18 variables):**
  * **Pedido y envío:** `Row ID`, `Order ID`, `Order Date`, `Ship Date`, `Ship Mode`.
  * **Cliente y ubicación:** `Customer ID`, `Customer Name`, `Segment`, `Country`, `City`, `State`, `Postal Code`, `Region`.
  * **Producto y monto:** `Product ID`, `Category`, `Sub-Category`, `Product Name`, `Sales`.
* **Enlace directo:** `https://raw.githubusercontent.com/IscoProjects/open-datasets/refs/heads/main/datasets/superstore_sales.csv`

### `us_flights_network.csv`
* **Descripción:** Registro relacional de rutas aéreas comerciales entre aeropuertos de Estados Unidos, enriquecido con ubicación administrativa y coordenadas geográficas (WGS84) de origen y destino.
* **Contenido (11 variables):**
  * **Origen:** `origin` (código IATA), `origin_city`, `origin_state`, `origin_lat`, `origin_lon`.
  * **Destino:** `destination` (código IATA), `dest_city`, `dest_state`, `dest_lat`, `dest_lon`.
  * **Volumen:** `count` (cantidad de vuelos registrados en la ruta).
* **Enlace directo:** `https://raw.githubusercontent.com/IscoProjects/open-datasets/refs/heads/main/datasets/us_flights_network.csv`
