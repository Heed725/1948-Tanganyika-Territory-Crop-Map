# 1948 Tanganyika Territory Crop Map

[Download the corrected QGIS project ZIP](https://raw.githubusercontent.com/Heed725/1948-Tanganyika-Territory-Crop-Map/refs/heads/main/Tanganyika_Agriculture_1948_QGIS.zip)

![Preview of the Tanganyika Territory crop map in QGIS](Tanganyika_Agriculture_1948.png)

A portable QGIS reconstruction of plate 19 from the 1948 *Atlas of the Tanganyika Territory*, second edition. The historical sheet depicts agriculture in July 1946. Its footer credits the Survey Division, Department of Lands & Mines, Dar-es-Salaam, and notes a 1942 drawing and 1946 revision. The original map is labelled 1:4,000,000 and Polyconic Projection.

## Open the project

Extract the whole ZIP and open `Tanganyika_Agriculture_1948.qgz`. The project was checked in QGIS 3.40.6 and opens offline. Under **Project → Layouts**, choose **Agriculture — editable remake** for the reconstructed map or **Original agriculture plate — full sheet** for the complete historical page.

The GeoPackage contains the 16 editable crop-combination groups, a separate sisal layer for group 17, and selected places. The optional **Selected estate crop labels** layer shows legible coffee, tea, pyrethrum and tobacco label locations transcribed from the historical map. They are label positions rather than surveyed estate coordinates. For every original label, spelling, symbol, margin and key, use the full-sheet layout. Turn on **Atlas plate 19 • georeferenced scan** to use the historical plate in map coordinates.

## Registration and interpretation

The public reference scan is 1,477 × 1,600 pixels. The supplied JPEG retains the complete available sheet. The accompanying GeoTIFF was registered to a working WGS 84 grid with a third-order polynomial fitted to 52 measured graticule positions. The holdout check measured 0.76 source-pixel RMS across 10 grid controls. This describes fit to the printed grid. The original datum was unspecified and the result carries the uncertainty of a historical scan.

The polygons were digitized from printed colors, group labels and patterning, with shared contacts generalized together. Natural Earth 1:10m coastline, country and lake layers provide contemporary context. The printed crop group on Mafia uses the reference coastline for its outline. The historic map has large blank or sparsely populated areas, so the theme shows where crop combinations were mapped and gives no acreage, yield or coverage estimate. Some contact locations and small sisal marks are approximate or indistinct. Main roads and railways remain visible in the historical raster.

Group 13 was checked against the original plate. False olive outlines from scanned linework and yellow print edges were reassigned to the adjacent land or blank paper. The printed Group 13 patches near Kigoma, Iringa, Morogoro, the coast and the Southern Highlands were retained.

The editable legend uses compact crop lists. The wording “or” in these lists follows the atlas's inclusive “and/or” group descriptions.

## Sources

- [Alamy reference listing](https://www.alamy.com/tanganyika-territory-agriculture-tanzania-department-of-lands-mines-1948-map-image710070615.html)
- [Antiqua Print Gallery reference scan and atlas description](https://www.antiquemapsandprints.com/products/tanganyika-territory-agriculture-tanzania-department-of-lands-mines-1948-map-p-8-006319)
- [Natural Earth countries and lakes](https://www.naturalearthdata.com/about/terms-of-use/)
