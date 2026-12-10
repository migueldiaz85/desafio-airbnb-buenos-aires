# Desafío Profesional · AirBnB Buenos Aires

**¿Conviene comprar un departamento en Buenos Aires para alquilarlo en AirBnB? Si conviene, ¿qué tipo, dónde y cómo?**

Proyecto final del curso de **Data Analytics de Digital House**. El análisis estudia el mercado de AirBnB en la Ciudad de Buenos Aires con datos de abril de 2020 y arma una recomendación para un grupo de inversores.

**Autor:** Miguel Díaz

## Estado del proyecto

| Etapa | Contenido | Estado |
|---|---|---|
| 1 · Análisis exploratorio (Python) | Limpieza, análisis y conclusiones en 8 notebooks | ✅ Terminada |
| 2 · Limpieza en SQL (MySQL) | La limpieza de la Etapa 1, rehecha en SQL | ⏳ Pendiente |
| 3 · Visualización (Power BI) | Tablero, presentación y video de 5 minutos | ⏳ Pendiente |

## Conclusión principal

**Comprar un departamento para AirBnB solo conviene si se lo gestiona de forma profesional y en el barrio correcto.**

- El anuncio **típico** rinde menos que un alquiler tradicional: 0,7%–1,8% bruto anual contra 2,1%–3,1%. Solo el 30% de los anuncios le gana.
- Para ganarle hace falta una ocupación de **25%–35%** (90 a 130 noches al año); la mediana está en 8%–18%.
- Los **bien gestionados** rinden mucho más: el 25% que más gana rinde 3%–5,5% en los barrios turísticos.
- **Dónde:** San Telmo y San Nicolás (recomendados); Palermo, Retiro y Recoleta (menor riesgo); Constitución y Monserrat (con cautela).
- **Qué:** un departamento entero de 1 dormitorio.
- **Riesgos principales:** dependencia del turismo (COVID), cepo y brecha cambiaria, estacionalidad y regulación.

El detalle está en [`docs/informe_inversores.md`](docs/informe_inversores.md) y en el notebook `08_conclusiones.ipynb`.

## Estructura del repositorio

```
├── README.md
├── requirements.txt
├── etapa1_python/
│   ├── 01_carga_y_exploracion.ipynb
│   ├── 02_limpieza_preliminar.ipynb
│   ├── 03_mercado_en_el_tiempo.ipynb
│   ├── 04_ocupacion_e_ingresos.ipynb
│   ├── 05_que_tipo_de_propiedad.ipynb
│   ├── 06_donde_conviene_invertir.ipynb
│   ├── 07_cuanto_rinde.ipynb
│   ├── 08_conclusiones.ipynb
│   └── *.csv                    ← datos generados por los notebooks (ver "Datos")
├── etapa2_sql/                  ← próximamente
├── etapa3_powerbi/              ← próximamente
└── docs/
    ├── bitacora.md              ← todas las decisiones del análisis (D01–D26)
    ├── informe_inversores.md
    └── informe_inversores.pdf
```

## Los notebooks de la Etapa 1

| Paso | Notebook | Pregunta | Genera |
|---|---|---|---|
| 1 | `01_carga_y_exploracion` | ¿Qué datos tenemos? | — |
| 2 | `02_limpieza_preliminar` | ¿Están en condiciones de usarse? | `listings_limpio.csv` |
| 3 | `03_mercado_en_el_tiempo` | ¿Cómo evolucionó la demanda? (estacionalidad, COVID) | — |
| 4 | `04_ocupacion_e_ingresos` | ¿Cuánto se alquila y cuánto se gana? | `listings_ocupacion.csv` |
| 5 | `05_que_tipo_de_propiedad` | ¿Qué tipo de propiedad conviene? | — |
| 6 | `06_donde_conviene_invertir` | ¿En qué barrios? | `resumen_barrios.csv` |
| 7 | `07_cuanto_rinde` | ¿Rinde más que un alquiler tradicional o un bono? | `resumen_rentabilidad.csv` |
| 8 | `08_conclusiones` | Conclusiones, riesgos y recomendaciones | — |

Cada notebook explica el código línea por línea y lo que debería verse en cada resultado. Se corren **en orden**, porque cada uno usa archivos que genera el anterior.

## Datos

- **Originales:** `listings.csv` y `reviews.csv` de [Inside Airbnb](https://insideairbnb.com/get-the-data/), Buenos Aires, 26–27 de abril de 2020 (provistos por Digital House para el desafío). **No están en el repositorio** porque superan el tamaño que permite GitHub (`reviews.csv` pesa unos 112 MB). Para correr los notebooks, hay que copiarlos en la carpeta `etapa1_python/`, junto a los notebooks.
- **Generados:** los CSV que producen los notebooks 2, 4, 6 y 7 sí están en `etapa1_python/`, así que los notebooks 5 a 8 se pueden correr sin los originales.
- **Externos:** precios de compra y alquiler por barrio (Estadística Ciudad – GCBA, 4.º trimestre de 2019), rendimiento del bono del Tesoro de EE.UU. y otras fuentes, detalladas en la bitácora.

## Cómo correrlo

1. Instalar Python 3 y las librerías: `pip install -r requirements.txt`
2. Copiar `listings.csv` y `reviews.csv` en la carpeta `etapa1_python/`.
3. Abrir los notebooks en VS Code o Jupyter y correrlos en orden (01 → 08).

## Herramientas

Python · pandas · numpy · matplotlib · seaborn · statsmodels · Jupyter · VS Code
