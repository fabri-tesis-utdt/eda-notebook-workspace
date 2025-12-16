# EDA Notebook Workspace

Analisis exploratorio de los datos y visualizacion. Trabajo preliminar al procesamiento de datos para la construcción de modelos.

## Pages

[Navegar Notebooks en HTML desde GitHub Pages](https://fabri-tesis-utdt.github.io/eda-notebook-workspace)

## Estructura
- `notebooks/01_data_overview.ipynb`: notebook inicial para el análisis del dataset de telemetría.
- `examples/bird-migration.ipynb`: ejemplo con datos de migracion en `examples/data/`.
- `config/secrets.env.example`: plantilla de variables sensibles; define `PLATE_HMAC_KEY_B64`.
- `config/secrets.env`: valores locales (no versionados).
- `scripts/secret_generation.py`: genera un secreto Base64 de 32 bytes para `PLATE_HMAC_KEY_B64`.
- `data/raw/`: datos locales crudos/procesados (no versionados).
- `reports/`: salidas exportadas (plots, CSVs, etc.).
- `src/`: espacio para codigo productizable (actualmente vacio).

## Requisitos
- Python 3.12
- `pip` y entorno virtual recomendado (`python -m venv .venv`).
- Las dependencias se encuentran definidas en requirements.txt.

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
