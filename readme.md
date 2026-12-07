# EVspot Milan

A Streamlit prototype for exploring potential EV charging locations in Milan. It ranks a grid using two indicators: proximity to mapped retail features and distance from existing mapped charging sites. The weights can be changed in the app.

[Open the app](https://evspot-milan.streamlit.app/). Streamlit may put it to sleep after inactivity; use its wake-up button if needed.

## Method

OSMnx retrieves OpenStreetMap charging stations, supermarkets, marketplaces and retail buildings. Point and polygon features are retained, with a representative point for each feature. Distances are straight-line distances in EPSG:32632, not road-network distances or travel times.

The 500 m grid covers the bounding box of the retrieved retail features. It is not clipped to Milan's municipal boundary. Each indicator is scaled by its maximum distance in the current grid. The app combines the two scores using normalised slider weights and displays a relative suitability index.

Feature and cell counts depend on the OSM extract. Retail proximity is a demand proxy; distance from another charger is a supply-gap proxy. Neither establishes commercial demand or technical feasibility. OSM charging features do not necessarily identify fast chargers or confirm that they are operating.

## Run locally

Use a Python environment with the packages in `requirements.txt`:

```sh
pip install -r requirements.txt
streamlit run app.py
```

The first load needs internet access to OpenStreetMap services. Queries are cached for the running app. The download button exports the current scored grid as GeoJSON. Record the query date and weights when comparing outputs; the export does not replace an archived raw OSM snapshot.

## Limitations

The model does not include grid capacity, land ownership, installation cost, traffic demand or charger availability. The weighted score is exploratory, without an independent site-selection evaluation. Duplicate OSM representations may remain. A reproducible study needs archived input extracts and a documented study boundary before comparing scores across runs.

Project maintained by Hafizullah Sarwary. OpenStreetMap data ? OpenStreetMap contributors, under ODbL.
