# PLATEAU Multi-Hazard Simulator

[日本語の原文](README.ja.md)

Explore building footprints from Japan’s PLATEAU city models. Switch between a flat map and extruded buildings, then compare how simple rules change the number of highlighted buildings.

![Concept illustration for PLATEAU Multi-Hazard Simulator](overview.svg)

*Concept illustration*

## Try a sample city

From the repository root, use a Python virtual environment with a POSIX shell.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Select `toda.geojson` in the sidebar. Choose **洪水** (flood), move **水位(m)** (water level) and compare the highlighted count with the total. Toggle **3D View** to inspect building heights.

## What the colors mean

Red buildings match the selected rule. Blue buildings fall outside it. For example, the flood rule flags buildings when the selected water level reaches half their height. Other options include **地震** (earthquake), **火災** (fire) and **土砂災害** (landslide).

**Educational prototype only.** The rules are illustrative. Missing floor counts and construction years can be randomly generated on each run. Do not use these results for emergency planning or property assessment.

## Add a dataset

Place a building feature collection in [data/](data/) with a `.geojson` or `.json` extension. Check that coordinates are geographic longitude and latitude. The app looks for a field containing `height` and uses fallback values when needed.
