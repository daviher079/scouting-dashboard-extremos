# Scouting Dashboard — Segunda División

Análisis de la posición de extremo en Segunda División española: clasifica a cada jugador en tres perfiles y publica el resultado en un dashboard interactivo, desplegado en Streamlit Community Cloud.

**Demo en vivo:** [https://davidvh-scouting.streamlit.app](https://davidvh-scouting.streamlit.app)

---

## Qué hace

Describe y clasifica la posición de extremo en Segunda División. Cada jugador recibe tres notas independientes de 0 a 100 —**regateador**, **finalizador** y **creador**— construidas como índices de percentiles con pesos declarados.

- **109 extremos** extraídos de La Liga 2 2025-26 (Sofascore API)
- **84 en el pool** tras el corte de muestra (450 minutos ≈ 5 partidos), elegido barriendo el coste de cada umbral
- **Tres notas por jugador**, no una: los pesos de cada perfil suman 100 y están declarados en `clasificacion_por_perfiles.py`
- **Sello `jugador_seguro`** (18 de 84): atributo que se cuelga encima del perfil, no un cuarto perfil — pocas pérdidas *relativas al pool* y ≥75% de acierto en el pase, *absoluto*
- **Percentiles** calculados sobre los 84 del pool, que es el grupo de referencia declarado

**Sin modelo, a propósito.** El proyecto tuvo una regresión logística y se retiró: el target se construía con las mismas columnas que alimentaban las features —e incluía los minutos jugados como criterio positivo— así que premiaba haber jugado mucho. Sin target real no hay nada que predecir, y un índice no puede equivocarse porque no predice: su validez descansa en que los pesos estén declarados.

**Contraste con el mercado** (`baseline_extremos.py`): correlación de Spearman de cada nota contra el valor de mercado — **0,14 / 0,22 / 0,15**. No es un detector de precio.

---

## Pipeline

| Script | Descripción |
|---|---|
| `get_dataset.py` | Extracción de métricas vía Sofascore API (tournament_id=54, season_id=77558) |
| `limpieza_de_datos.py` | Duplicados, fechas legibles, tipos de dato · 109 filas |
| `contextualización_y_filtrado.py` | Normalización por 90 y corte de muestra en 450 minutos · 109 → **84** |
| `clasificacion_por_perfiles.py` | Percentiles, inversión de las métricas negativas, pesos y sello · produce las tres notas |
| `baseline_extremos.py` | Contraste de cada nota con el valor de mercado (Spearman) |
| `dashboard_extremos.py` | Dashboard Streamlit con 3 pestañas |

Los scripts `exploracion_inicial.py`, `frontera_metricas_generacion_de_peligro.py` y `modelado_de_datos.py` están **fuera del flujo** y se conservan a propósito: son el andamio del que salió el diagnóstico del sesgo de minutos y del target circular.

---

## Dashboard

Un selector de **perfil** y otro de **tramo de nota** viven fuera de las pestañas: los tres primeros tabs comparten la misma selección; el cuarto no los usa.

- **Tab 1 — Resumen general:** medias del perfil elegido, distribución por pie dominante y listado de extremos con su nota, sus minutos y el sello
- **Tab 2 — Análisis individual:** radar de seis ejes (tres comunes a todo extremo y tres del perfil activo), ficha del jugador, y sus estadísticas con el valor bruto y el por 90 juntos
- **Tab 3 — Comparativa:** dos jugadores sobre los mismos ejes, tabla enfrentada y la nota y el sello de cada uno
- **Tab 4 — Recomendaciones:** ocho extremos con su informe. Cuatro **por nivel**, sin mirar el precio, para enseñar el techo real de la categoría; cuatro **por oportunidad**, donde el mercado les pone menos de lo que rinden

### El apartado de recomendaciones

Un dashboard de scouting no está terminado hasta que dice a quién ficharía el analista: un director deportivo no ficha por un 86,43. La selección y los informes son **criterio del analista**, no salida del cálculo, y van firmados como tales.

La lista de candidatos sale de una **discrepancia entre dos ejes**: percentil de nota menos percentil de valor de mercado, los dos dentro del mismo pool. No dice "te lo puedes permitir" —eso daría por supuesto un presupuesto que nadie ha declarado, y lo que es caro para un club es calderilla para otro— sino **"el mercado le pone menos de lo que rinde"**, que es cierto lo lea quien lo lea. Salen 22 de 83 por condición, nunca cortando por número de filas.

El único umbral del apartado, un mínimo de 900 minutos, está **medido y no elegido a ojo**: es el codo donde la dispersión por franja deja de bajar, y por encima lo que queda ya no es ruido de muestreo sino diferencia real de talento.


Los números del radar son **percentiles** dentro de los 84, y las etiquetas lo dicen. Dos botones de información explican en pantalla cómo se calcula la nota del perfil activo —con sus pesos— y qué es un jugador seguro.

---

## Stack técnico

- **Python 3.14** — lenguaje principal
- **Streamlit** — framework del dashboard web
- **pandas / NumPy / SciPy** — procesamiento y estadísticas
- **scikit-learn** — modelo de clasificación
- **mplsoccer / matplotlib / plotly** — visualizaciones
- **Streamlit Community Cloud** — despliegue

---

## Despliegue

El dashboard está publicado en **Streamlit Community Cloud**, que lo construye directamente desde este repositorio:

- **Archivo principal:** `pipeline_extremos_segunda_division/dashboard_extremos.py`
- **Dependencias:** `requirements.txt` en la raíz
- **Tema:** `.streamlit/config.toml` en la raíz
- Cada push a `master` actualiza la app sola.

Si la app lleva tiempo sin visitas, Streamlit la pone en reposo: al abrirla aparece un botón para despertarla y tarda unos segundos en arrancar.

### Ejecutarlo en local

```bash
pip install -r requirements.txt
streamlit run pipeline_extremos_segunda_division/dashboard_extremos.py
```

Desde la raíz del repositorio, para que se cargue `.streamlit/config.toml`.

### Historial

Hasta diciembre de 2026 corrió en un VPS propio (Hostinger, Ubuntu) dentro de un contenedor Docker, detrás de Nginx como proxy inverso y con HTTPS de Let's Encrypt. Se migró a Streamlit Community Cloud porque el dashboard no necesita un servidor dedicado. El `Dockerfile` se conserva para quien quiera ejecutarlo en un contenedor.

---

## Estructura del proyecto

```
scouting-dashboard-extremos/
├── pipeline_extremos_segunda_division/
│   ├── dashboard_extremos.py                  # Dashboard principal
│   ├── limpieza_de_datos.py                   # 1 · duplicados, fechas, tipos
│   ├── contextualización_y_filtrado.py        # 2 · por 90 y corte de muestra
│   ├── clasificacion_por_perfiles.py          # 3 · percentiles, pesos y sello
│   ├── baseline_extremos.py                   # contraste con el valor de mercado
│   ├── frontera_metricas_generacion_de_peligro.py   # andamio (fuera del flujo)
│   ├── modelado_de_datos.py                   # andamio (fuera del flujo)
│   └── exploracion_inicial.py                 # andamio (fuera del flujo)
├── get_dataset.py                     # Extracción vía Sofascore API
├── dataset_extremos.csv               # crudo de la API (109)
├── dataset_extremos_limpio.csv        # tras limpieza (109)
├── dataset_extremos_filtrado.csv      # el pool, tras el corte de muestra (84)
├── dataset_extremos_perfiles.csv      # con las tres notas y el sello — lo que lee el dashboard
├── .streamlit/config.toml             # Tema visual
├── Dockerfile                       # para ejecutarlo en contenedor fuera de Streamlit Cloud
└── requirements.txt
```
