# RustPlanetX

[Инженерный редактор на глобусе · руководство и примеры](https://valery35.github.io/planetx-lite/editor.html)

RustGIS 0.11 · «Показ метеостанций». Выберите точечный слой и режим. Группы показывают количество точек, разнесение разделяет совпадающие значки. «Исходные точки» отключает агрегацию. Команда заменяет текущий режим агрегации слоя на карте RustGIS и сохраняет координаты объектов.

RustPlanetX links [RustGIS](https://github.com/opengeos/RustGIS) with the
[PlanetX Lite](https://github.com/Valery35/planetx-lite) 3D globe, as the PlanetX plugin links
QGIS with its globe.

- The layers of the RustGIS project are listed in the globe's RustGIS project section, as the
  PlanetX plugin lists the QGIS project's layers. They start switched off: a check shows a
  layer on the globe in the colours of its RustGIS renderer (single symbol, graduated and
  unique values). The checks and the opacity of the globe are its own and do not change the
  RustGIS map.
  The list follows the project: a layer added, removed or restyled in RustGIS changes on the
  globe within a second.
- The globe follows the RustGIS map, and the map follows the globe once it stops moving.
- A feature clicked on the globe with Identify is selected in RustGIS.
- A layer of the globe goes to the RustGIS project from its menu, To the RustGIS project.
- View to the RustGIS layout, on the globe's toolbar, puts the view in a page layout as a
  picture kept in the project, as the PlanetX plugin's View to QGIS layout: in the only layout,
  else the open one, else a new A4 layout.
- RustGIS's AI Assistant drives the globe: the plugin's commands `fly` (the globe to the map's
  view tilted 60°, or to a point or an extent with a heading and a tilt) and `layout` (the view
  to a page layout), and its skill `rustplanetx:globe` telling the assistant when to use them.
  The commands are on the ribbon too, as 3D View and View to Layout.
- What the PlanetX plugin puts into the QGIS project goes to the RustGIS project, into the group
  RustPlanetX - globe layers: view objects and pictures of catalogue layers, view contours,
  placemark layers, pictures on the surface, satellite images, trend maps and Rumsey maps.
  Analysis rasters come with the colours of the globe.
- Terrain, imagery, site analysis, tours, KML and `.planetx` scenes are PlanetX Lite's.

## Sources and build

The programs in the package are
[PlanetX Lite](https://github.com/Valery35/planetx-lite) built for RustGIS, one for each system:

| System | Program | Built on |
|---|---|---|
| Windows x86_64 | `bin/planetx-lite.exe` | `windows-latest` |
| Linux x86_64 | `bin/linux/planetx-lite` | `ubuntu-22.04` (glibc 2.35) |
| macOS, Apple Silicon and Intel | `bin/macos/planetx-lite` (universal) | `macos-latest` |

The sources are public under Apache 2.0. Each release is built by GitHub Actions in this
repository: [`.github/workflows/release.yml`](.github/workflows/release.yml) checks out
PlanetX Lite at the commit in [`lite.ref`](lite.ref) and runs
`cargo build --profile size --locked -p planetx-rustgis` with a pinned Rust version on each system.
The `size` profile of PlanetX Lite is its release build with LTO and `opt-level = "s"`, keeping
the renderer, terrain, wgpu, egui and the image decoders at `opt-level = 3`.
The release notes name that commit and the workflow run.

## Use

1. Install RustPlanetX in RustGIS 0.7.0 or newer from **Plugins › Plugin Manager › Browse**.
   RustGIS downloads the package of its own system. The packages are also on the
   [releases](https://github.com/Valery35/rustplanetx/releases) page, for
   **Plugins › Plugin Manager › Settings › Install From File…**.
2. Click **PlanetX Globe** on the **Plugins** tab.

RustGIS keeps the plugin running in a session
([opengeos/RustGIS#1553](https://github.com/opengeos/RustGIS/pull/1553)), and the globe is
linked at once.

## How it works

The plugin is a [process plugin](https://github.com/opengeos/RustGIS/blob/main/docs/plugins.md#process-plugins):
its program is PlanetX Lite itself. RustGIS runs the program of its system with the argument
`rustgis-plugin`, on Windows `bin/planetx-lite.exe rustgis-plugin`.

- With `"session": true` RustGIS keeps the program running. The globe opens in that process
  and talks to RustGIS over its standard input and output: no port, no token. It reads the
  project with `info.project` and the features with `host.features`, and rereads them when
  RustGIS sends an event. The globe closes with RustGIS.

The plugin asks for `edit` (selection, visibility, layers to the project), `files` (layer
styles and raster tiles come as files, analysis rasters go as GeoTIFF) and `network` (the
globe follows tile layers with `map.setTiles`). The link is in PlanetX Lite,
`crates/ui/src/rustgislink.rs` and `crates/data/src/rustgis.rs`. A process plugin is not
sandboxed, and the install prompt says so.

## Where changes go

PlanetX comes as three products: the PlanetX plugin for QGIS, PlanetX Lite and RustPlanetX. A
feature lives in one of them, by its role. Analysis and project layers are the QGIS plugin's,
viewing, scenes and tours are Lite's, the link with RustGIS is RustPlanetX's. The `.planetx`
scene and placemark format is shared by all three, in
[planetx-scene](https://github.com/Valery35/planetx-scene). Details are in PlanetX Lite's
`doc/PLAN.md`, section «Как снять перегруз».

In PlanetX Lite, the code of RustPlanetX:

- `crates/ui/src/app/rustgis.rs` - the RustGIS section of the globe window and the link steps;
- `crates/ui/src/rustgislink.rs` and `crates/data/src/rustgis.rs` - the session and relay
  clients and the reading of RustGIS state;
- `apps/planetx-rustgis` - the program, built without terrio and add-ins.

A new layer of the globe's catalog is one line in `crates/ui/src/registry.rs`, under the
build feature of its theme (`live`, `earth`, `imagery`, `analysis`, `sky`, `ai`).
`apps/planetx-rustgis/Cargo.toml` names the themes RustPlanetX is built with.

## Packaging

```sh
pwsh -File scripts/package.ps1 -Windows rustplanetx.exe -Linux rustplanetx-linux -Mac rustplanetx-macos
```

It writes `dist/rustplanetx-<version>.rgplugin` with every program, a package of one system
`dist/rustplanetx-<version>-<system>.rgplugin` for each, the folder `dist/rustplanetx/` for
**Add Plugin Folder…**, and the registry entry `dist/rustplanetx.json`. A system without a
program is left out of the package's `run`. With `-PerPlatform` the registry entry names the
package of each system, and RustGIS downloads only its own. With `-CatalogPlatform windows`
the entry names the Windows package. Without either, the entry names the package with every
program. The release uses `-PerPlatform`: the preview of a registry pull request holds packages
up to 25 MiB, and RustGIS reads a package per system from 0.7.0, the plugin's
`minRustgisVersion`. The Unix file mode the registry asks of the Linux and macOS
programs is kept only when `pwsh` packs on Linux or macOS.

A tag `v<version>` starts the Release workflow. It builds the program from the PlanetX Lite
commit named in `lite.ref` on Windows, Linux and macOS, packs them on Linux into the package
with every program and a package for each system, runs the registry checks of
`opengeos/rustgis-plugins` on each and attaches the packages, the registry entry and the
Windows symbols to the GitHub release. Started by hand, the workflow
builds and checks the package without a release.

## Release

```sh
powershell -File scripts/release.ps1 -Version 0.5.8 -Notes "что нового" -NotesEn "what is new"
```

The script takes the last PlanetX Lite commit on `main` with a green CI, or `-LiteRef`, writes
it to `lite.ref` and the version to `plugin.json`, commits, tags `v<version>` and pushes. It
waits for the Release workflow, checks the package against its registry entry, copies it to
Dropbox with the version note and puts the registry entry to the branch of the open
`opengeos/rustgis-plugins` pull request, or to a new branch. `-Install` installs the release
in RustGIS, `-SkipCatalog` leaves the registry alone, `-DryRun` only checks and prints the plan.

## License

Apache 2.0, © 2026 Inform++ LLC.

## Panoramas

Right-click a point on Earth and choose **Panoramas**. The Google, Yandex and
Mapillary links open in your browser without a key. On Mapillary, select a
green dot to view a street photo or panorama. For **Interactive viewer…**,
select a provider, enter your own JavaScript API key or
[Mapillary client token](https://www.mapillary.com/dashboard/developers)
and choose a search radius. Mapillary selects the closest photo returned
in the search area, which can include regular photos and 360° images. Click **Open**. Requests may incur charges. The selected provider
receives the point and its key. Use **Forget key** or close the viewer to
clear it. For local Yandex testing, add `localhost` to the JavaScript API key's
HTTP Referer list. Do not include a scheme or port. The desktop viewer
serves one page on a temporary loopback port, then closes the listener.
For web use, allow the actual website domain instead.

The desktop viewer requires WebView2 (Windows), WKWebView (macOS) or Python 3 with PyGObject, GTK 3 and WebKit2 4.1 (Linux).
