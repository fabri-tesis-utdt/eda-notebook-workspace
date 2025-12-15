# Trajectory EDA

Analisis exploratorio y visualizacion de trayectorias geoespaciales (por ejemplo, migracion de aves) con notebooks que usan GeoPandas, MovingPandas, hvPlot/Bokeh y Plotly.

## Estructura
- `notebooks/01_data_overview.ipynb`: notebook principal de EDA sobre trayectorias.
- `examples/bird-migration.ipynb`: ejemplo con datos de migracion en `examples/data/`.
- `config/secrets.env.example`: plantilla de variables sensibles; define `PLATE_HMAC_KEY_B64`.
- `config/secrets.env`: valores locales (no versionados).
- `scripts/secret_generation.py`: genera un secreto Base64 de 32 bytes para `PLATE_HMAC_KEY_B64`.
- `data/`: datos locales crudos/procesados (no versionados).
- `reports/`: salidas exportadas (plots, CSVs, etc.).
- `src/`: espacio para codigo productizable (actualmente vacio).

## Requisitos
- Python 3.12
- `pip` y entorno virtual recomendado (`python -m venv .venv`).

## Instalacion
1) Crear y activar el entorno virtual:
```bash
python -m venv .venv
.\.venv\Scripts\activate
```
2) Instalar dependencias:
```bash
pip install -r requirements.txt
```

## Configuracion de secretos
1) Copiar la plantilla y editar valores sensibles:
```bash
cp config/secrets.env.example config/secrets.env
```
2) Generar un secreto Base64 de 32 bytes si lo necesitas:
```bash
python scripts/secret_generation.py
```
3) Coloca el valor en `PLATE_HMAC_KEY_B64` dentro de `config/secrets.env`.

## Uso
- Arrancar Jupyter y abrir el notebook principal:
```bash
jupyter lab
# o
jupyter notebook
```
- Coloca tus datasets locales en `data/` (o usa los de `examples/data/`) antes de ejecutar los notebooks.
- Ajusta rutas/configuracion dentro de los notebooks segun tus fuentes de datos.

## Notas
- No hay tests automatizados definidos aun; si agregas modulos en `src/`, considera sumar tests y linting.
