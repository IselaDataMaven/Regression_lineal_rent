# 🏡 Renta lineal de regresión (2026–2029)

Proyecto de análisis exploratorio y modelado de **regresión lineal** para estimar y proyectar rentas residenciales del **2026 al 2029**, combinando propiedades base (`Original`) y registros generados (`Sintetico`) con variables estructurales, de ubicación y amenidades.

---

## 📌 Resumen del dataset (`house_rent.csv`)

| Métrica | Valor |
| :--- | :--- |
| **Registros totales** | `480` filas (panel de 4 años: 2026–2029) |
| **Propiedades únicas** | `120` (`PROP-001` a `PROP-120`) |
| **Variables (columnas)** | `16` |
| **Fuentes (`Source`)** | `Sintetico` (320 filas) · `Original` (160 filas) |
| **Renta promedio (`Rent`)** | `$13,010.60` (Mediana: `$11,855.68`) |
| **Rango de renta** | `$1,020.00` – `$43,575.00` |
| **Crecimiento anual promedio** | `3.76%` (`Annual_Growth_Pct`) |

### Diccionario de variables

* **Identificación y temporalidad:** `Property_ID`, `Source` (`Original` / `Sintetico`), `Year` (`2026`–`2029`).
* **Dimensiones y antigüedad:** `Area` (478–1,850, media 992.58), `Bedrooms` (1–5), `Bathrooms` (1–4), `Age` (0–53 años).
* **Tipología y zona:** `Property_Type` (4 categorías, p. ej. `Departamento`, `Casa`), `Location_Tier` (`Centro`, `Suburbano`, etc. — 3 niveles), `Furnished` (3 estados, p. ej. `Amueblado`, `Sin amueblar`).
* **Amenidades y movilidad:** `Parking_Spots` (0–2), `Has_Elevator` (`Si`/`No`), `Has_Security` (`Si`/`No`), `Distance_to_Transit_km` (0.21–7.99 km).
* **Dinámica y objetivo:** `Annual_Growth_Pct` (0.00%–7.11%), `Rent` (variable objetivo).

---

## 🗂️ Estructura del repositorio

```text
IA_ENGINEER_PORTAFOLIO/
├── hose_rent/
│   ├── hose_rent.ipynb
│   └── house_rent.csv
├── house_rent_prediction/
│   ├── house_rent_prediction.ipynb
│   └── house_rent.csv
└── README.md
