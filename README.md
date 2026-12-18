# Laikipia site selection: Boolean screening and MCE

Automated with PyQGIS (QGIS 3.38.2) and Folium.

## Results
- Buildings assessed: 71,513
- Boolean screening: 12 sites
- MCE: top 12 of 20 eligible buildings
- Sites in both: 11
- Mean stability: 0.958

## Outputs
- [Dashboard](https://immaculategis.github.io/automated-laikipia-site-selection/phase3_dashboard.html)
- [MCE map](https://immaculategis.github.io/automated-laikipia-site-selection/phase2b_mce.html)
- [Boolean map](https://immaculategis.github.io/automated-laikipia-site-selection/phase2_site_selection.html)
- Selected sites: `suitable_sites.geojson`
- Large files: see Releases

## Limits
Only trunk roads were treated as main highways. Sites are not field-verified.

## Credits
Code adapted from qgis-ai-site-selection by SALTCO Training (saltco.org), MIT License.

## Data sources
- Buildings: OSM
- Roads: OSM
- Rivers: OSM
- Schools: OSM
- Urban areas: OSM
## Data: © OpenStreetMap contributors, available under the ODbL.

