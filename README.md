# open-datasets
Repositorio centralizado de conjuntos de datos en formato CSV para prácticas académicas y proyectos abiertos.

---

## Catálogo de Datasets

| Archivo | Dimensiones | Fuente | Enlace Raw |
| :--- | :---: | :--- | :--- |
| `superstore_sales.csv` | 9,800 × 18 | Kaggle (Superstore Sales) | `https://raw.githubusercontent.com/IscoProjects/open-datasets/refs/heads/main/datasets/superstore_sales.csv` |
| `us_flights_network.csv` | 5,348 × 11 | Vega Datasets (`flights_airport` + `airports`) | `https://raw.githubusercontent.com/IscoProjects/open-datasets/refs/heads/main/datasets/us_flights_network.csv` |
| `ventas_mensuales.csv` | 36 × 7 | Sintético / Académico | `https://raw.githubusercontent.com/IscoProjects/open-datasets/refs/heads/main/datasets/ventas_mensuales.csv` |
| `ventas_sucursales.csv` | 500 × 8 | Sintético / Académico | `https://raw.githubusercontent.com/IscoProjects/open-datasets/refs/heads/main/datasets/ventas_sucursales.csv` |
| `ventas_detalle.csv` | 300 × 8 | Sintético / Académico | `https://raw.githubusercontent.com/IscoProjects/open-datasets/refs/heads/main/datasets/ventas_detalle.csv` |
| `notas_estudiantes.csv` | 30 × 7 | Sintético / Académico | `https://raw.githubusercontent.com/IscoProjects/open-datasets/refs/heads/main/datasets/notas_estudiantes.csv` |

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

### `ventas_mensuales.csv`
* **Descripción:** Serie mensual agregada de ventas por línea de producto y total consolidado correspondiente al periodo comprendido entre enero de 2023 y diciembre de 2025 (36 meses).
* **Contenido (7 variables):**
  * **Dimensión temporal:** `periodo` (`YYYY-MM`), `anio`, `mes`.
  * **Montos de venta:** `ventas_producto_a`, `ventas_producto_b`, `ventas_producto_c`, `ventas_totales`.
* **Enlace directo:** `https://raw.githubusercontent.com/IscoProjects/open-datasets/refs/heads/main/datasets/ventas_mensuales.csv`

### `ventas_sucursales.csv`
* **Descripción:** Registro operativo y comercial de 500 transacciones distribuidas en tres sucursales (*Norte*, *Sur*, *Centro*), cinco categorías de productos tecnológicos y tres métodos de pago.
* **Contenido (8 variables):**
  * **Identificación y clasificación:** `id_registro`, `sucursal`, `categoria`, `metodo_pago`.
  * **Métricas operativas y comerciales:** `clientes_atendidos`, `tiempo_atencion_min`, `ingreso_venta`, `satisfaccion`.
* **Enlace directo:** `https://raw.githubusercontent.com/IscoProjects/open-datasets/refs/heads/main/datasets/dventas_sucursales.csv`

### `ventas_detalle.csv`
* **Descripción:** Registro detallado de 300 operaciones de venta en cinco categorías tecnológicas a través de dos canales comerciales (*Tienda* y *Online*), incluyendo variables de inversión publicitaria, descuentos y valoración del cliente.
* **Contenido (8 variables):**
  * **Identificación y clasificación:** `id_venta`, `categoria`, `canal`.
  * **Variables comerciales y de desempeño:** `inversion_publicidad`, `descuento_pct`, `unidades`, `monto_venta`, `calificacion_cliente`.
* **Enlace directo:** `https://raw.githubusercontent.com/IscoProjects/open-datasets/refs/heads/main/datasets/ventas_detalle.csv`

### `notas_estudiantes.csv`
* **Descripción:** Registro académico individual de 30 estudiantes (`E01` a `E30`) clasificados en cuatro perfiles de desempeño (*Alto*, *Medio*, *Riesgo* y *Atipico*), con indicadores de asistencia, dedicación semanal y calificación final.
* **Contenido (7 variables):**
  * **Identificación y clasificación:** `id_estudiante`, `perfil`.
  * **Asistencia y dedicación:** `asistencia` (%), `horas_practicas` (horas/semana), `horas_estudio` (horas/semana), `faltas` (conteo).
  * **Rendimiento:** `nota` (escala `0.0` – `10.0`).
* **Enlace directo:** `https://raw.githubusercontent.com/IscoProjects/open-datasets/refs/heads/main/datasets/notas_estudiantes.csv`
