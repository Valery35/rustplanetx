# RustPlanetX in RustGIS

## Install and open the globe

1. Find RustPlanetX in the RustGIS Plugin Manager. If the catalogue has an earlier version, download the [0.8.2 package](https://github.com/Valery35/rustplanetx/releases/download/v0.8.2/rustplanetx-0.8.2.rgplugin) and choose Install From File. The combined package supports Windows x64, Linux x64 and macOS.
2. Open a familiar layer in RustGIS. Click PlanetX Globe on the Plugins tab.
3. Enable the layer in the RustGIS project section on the globe. Adjust its opacity and verify that the map keeps its own settings.
4. Pan the map and wait for the globe to settle. Use Identify on a feature on the globe and check the selection in RustGIS.

## Return results to RustGIS

Choose To the RustGIS project from the globe layer menu. For weather stations, check the station codes and UTC timestamps in the table. For a viewshed, select Build, check the legend and select OK. With an active link the result and site outline appear in a project group. If the connection drops, look in the results folder for saved GeoTIFFs.

Use View to the RustGIS layout to place an image on a page. Transfer the underlying layer for further spatial analysis.

## Examples on the globe

**Weather stations.** Open **Add data → Earth now → Weather → Weather stations**. Select a station at an airport to see the station code, observation time in UTC, temperature, wind and original METAR report. Compare observation times before comparing conditions at two airports.

### Map a pond with six samples

1. Open central Yekaterinburg on the globe. Under **Area analysis**, choose **Recognition**, your own samples and AlphaEarth.
2. Choose 2025 and a 3 km square. Place three samples of the first class on built-up land and three of the second on water, away from the shore.
3. Select **Build**. Compare the City Pond shoreline with the imagery. Check locations away from the samples. The percentages describe area, not accuracy.
4. To compare years, open **Changes of the terrain** and select 2017 and 2025. A high score indicates a change in features. Compare the imagery to investigate its cause.



### 3D trees and canopy height

Zoom in on a road and open **Add data → Earth and life**. Turn on the CHMv2 vegetation height layer. Colours indicate height above ground in metres. Zero values are transparent. The 3D crowns layer shows the canopy surface. Both layers can be visible together.

**Inspect individual trees**

1. Right-click the road and choose **3D trees** under area analysis.
2. Start with the default 150 m circle. Choose a rectangle for a city block or draw a polygon along the road.
3. Choose rounded or conical crowns. A width of 100% keeps the estimated width. Set the assumed crown base above ground. This dialog starts at 2 m.
4. Select **Build** and tilt the view to inspect the gap under the branches.

**Where did the continuous canopy go?** The surface and local trees share the same CHMv2 3D crowns entry. Building closes the dialog and switches the layer to local trees. Building another site replaces the previous one. Turn the layer off and on again to restore the continuous surface. Local trees do not create a separate results group.

**Viewsheds, shadows and sunlight.** In each analysis dialog, enable CHMv2 crowns separately and set the assumed crown base. Compare the same area with and without crowns. Try 0 m and 3 m to see how clearance affects the result. Solar calculations include crowns within 150 m of each sample.

Use a bare-earth elevation model. CHMv2 estimates vegetation height from imagery. Trunk locations, branch clearance and foliage density are assumptions. This model cannot predict which tree will fall onto a road.

Data from [CHMv2, WRI and Meta, CC BY 4.0](https://registry.opendata.aws/dataforgood-fb-forestsv2/).

### Street imagery at a point

Right-click a street and open **Panoramas**. Choose Google Street View, Yandex Panoramas or Mapillary. Follow the link without a key, or supply your own provider key or Mapillary token for the embedded viewer. Yandex requires a JavaScript API key. If there is no coverage at the selected point, try a nearby junction. Check the camera location and capture date before comparing with the globe.
