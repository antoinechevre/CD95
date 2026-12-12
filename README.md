# CD95 — Analyses transports du Val-d'Oise

Notebooks d'analyse des transports dans le Val-d'Oise (95) et en Île-de-France, à partir du GTFS
Île-de-France Mobilités (IDFM) et des services de la Géoplateforme IGN. Le dossier `src/` reprend
les modules du projet [Accessibility_analysis](https://github.com/antoinechevre/Accessibility_analysis).

## Notebooks

| Notebook | Contenu | Sorties |
|---|---|---|
| `carte_reseau_TC_IDF.ipynb` | Carte du réseau de transports collectifs (RER, Transilien, TER, métro, tram, bus du 95), avec deux onglets « Réseau actuel » / « Projets futurs », densité de population INSEE, aplat du 95, gares principales du 95 proportionnelles à leur fréquentation. Trois fonds de carte (CartoDB Positron, CartoDB Dark Matter, OpenStreetMap). | `output/cartes_reseau/reseau_TC_IDF.html`, `.gpkg` |
| `isochrones_VP_90min.ipynb` | Isochrones en voiture 30 / 60 / 90 min depuis les 10 gares principales du 95 (une carte par gare + une carte d'ensemble), service isochrone de la Géoplateforme, avec réseau TC et réseau routier principal (BD TOPO) à cocher. | `output/isochrones_VP/` |
| `isochrones_TC_r5py.ipynb` | Isochrones en transports collectifs 30 / 60 / 90 min depuis les 10 gares principales du 95, calculées avec r5py (R5) sur le GTFS IDFM complet et OSM (temps médian 8 h – 9 h, correspondances comprises), avec population atteignable (INSEE Filosofi 2019) par tranche. | `output/isochrones_TC/` |
| `index_accessibility_CD95_1km.ipynb` | Indice d'accessibilité aux équipements (BPE) sur le Val-d'Oise, carreaux de 1 km. | `output/CD95/` |
| `index_accessibility_notebook_Cergy.ipynb` | Même analyse pour le réseau de bus de Cergy-Pontoise. | `output/Cergy/` |
| `index_accessibility_notebook_IDF_1km.ipynb` | Même analyse sur toute l'Île-de-France (1 km). | `output/IDFM/` |

Scripts d'extraction (`src/`) : `extraire_gtfs_cd95.py`, `extraire_gtfs_cergy.py`, `extraire_gares_val_oise.py`.

## Données

Versionnées (petites) :

- `data/Top10_gares_Val_d_Oise_2025.xlsx` : fréquentation 2025 des gares du 95 (SNCF Open Data) ;
- `data/Liste_gares_Val_Oise/` : gares ferroviaires du 95 extraites du GTFS IDFM ;
- `data/projets_lignes_idf/` : lignes en projet (IDFM, [data.gouv.fr](https://www.data.gouv.fr/datasets/lignes-de-transport-en-projet-en-ile-de-france)), retéléchargées par le notebook si absentes.

Non versionnées (volumineuses, à placer localement) :

- `data/GTFS/IDFM-gtfs.zip` : GTFS IDFM complet (~160 Mo) ;
- `data/extracted/carreaux_200m_met.gpkg` : carroyage INSEE Filosofi 2019 200 m (~1,1 Go), téléchargé automatiquement si absent (cache Hugging Face du projet ou insee.fr, nécessite `7z`) ;
- `data/GTFS_agrege/CD95.zip`, `Cergy.zip` : produits par les scripts d'extraction ;
- `data/memory_pbf/agglo_osm_pbf_IDFM.osm.pbf` : extrait OpenStreetMap Île-de-France (~300 Mo), pour r5py.

r5py demande Java 21 et ~10 Go de mémoire pour le réseau de toute l'Île-de-France.

Les caches (`data/memory_*`) et les sorties (`output/`) sont recalculés par les notebooks.

## Environnement

```bash
python -m venv env && env/bin/pip install -r requirements.txt
```

Les fonds CartoDB demandent une clé : `CARTO_API_KEY` en variable d'environnement ou dans un fichier `.env`
à la racine (`CARTO_API_KEY=...`, jamais versionné). Sans clé, seul OpenStreetMap est proposé.
