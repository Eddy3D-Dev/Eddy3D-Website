1.28.1.827 (Dec. 29, 2026)

!!! Compatibility

    Tested with [**Rhino 8.27**](https://rhinoversions.github.io/?version=8.27.26019.16022&locale=en-us) (RhinoCommon/Grasshopper `8.27.26019.16021`). It might work with newer Rhino versions but they are untested. It does not work with Rhino 7 due to incompatibility issues introduced by McNeel (see below). If you need to downgrade or upgrade, please check the bottom of this page for specific Rhino download links.

## Known Issues

[Eddy3D-Dev Discussions - GitHub](https://github.com/orgs/Eddy3D-Dev/discussions)

## Changelog

### 1.28.1.827 (December 29, 2026)

Eddy3D 1.28.1.827 replaces 1.28.0.827, which was withdrawn on the day it came out because of packaging faults, including a missing default NSRDB weather key. Version 1.28 moves every OpenFOAM workflow to OpenFOAM 14, runs natively on Windows without an administrator, adds GPU wind solves, and extends Noise, PALM-4U, Radiance and Stormwater. Install through Rhino's Package Manager (`PackageManager`, search **Eddy3D**; Rhino 8.27 and Rhino 9, Windows and Mac).

## Read before upgrading

- **OpenFOAM 14 replaces OpenFOAM 12 and blueCFD-Core.** Open **Eddy3D Setup** (`Eddy3D -> 00 | Setup`) once and install the engine you use: FoamWin on Windows, WSL, or the container image. Definitions saved with BlueCFD run on FoamWin.
- **EnergyPlus may have to be installed again (Windows).** An EnergyPlus folder under `C:\` that other accounts of the machine can write to is no longer used. Eddy3D Setup says so and installs it for your account, without an administrator.
- **Noise Map has five outputs.** In an older file the wires on Ground, Facade and Roof Mesh, Colors and Legend are dropped, and the component says so: use Analysis Mesh and Flex Legend.
- **PALM Results:** Times are dates, not seconds, and Frame is now a Time dropdown. A saved frame number is carried over.
- **An Outdoor+ weather file must hold a whole year.** A shorter or incomplete file, such as a few measured days, is now refused, on the canvas and in `eddy3d-cli build-campus`. Missing hours used to shift every later hour without a word.
- **Rare outputs start behind the zoom +** on 35 components. Saved files keep every output and wire; on a new component, zoom in to add one.
- **Meshing Progress is now part of Parse Case Logs, and Plot Residuals part of Live Residuals.** Saved files still open with the old components.

## New

- **GPU wind solves on NVIDIA cards:** `SIMPLE (GPU)`, and `COUPLED (GPU)` with FoamWin on Windows. Auto uses the GPU when the mesh fits its memory and the CPU otherwise. Outdoor+ can solve its air on the GPU too.
- **FoamWin and MS-MPI install without administrator rights.**
- **Context Buildings on Outdoor Case:** wire surrounding buildings separately and they are meshed more coarsely than the ones you study.
- **Wind meshing:** cells sealed between buildings are removed before snapping, which used to stop dense sites, and **Gap Refinement Levels** meshes narrow gaps. **Perimeter Surface Level** and **Perimeter Layer Count** are new on Mesh Settings.
- **Noise:** railways (from OpenStreetMap or drawn), acoustic barriers, exposure per building, a what-if comparison and a report.
- **PALM-4U:** PALM Surface, a Fresh Air study that opens the domain along the wind, and live progress on Apple Silicon.
- **Radiance:** Illuminance, Comfort Autonomy, a cumulative sky for Solar Irradiation and DLI, and path tracing with reflections for Solar Irradiation.
- **Wind, weather and site:** Field Contours, Representative Days, 3DBAG buildings for the Netherlands, and ArcGIS services in Import GIS Layer. Site Context takes the height of a building that states none from Google Open Buildings (Africa, South and South-East Asia, Latin America).
- **Stormwater:** Soil From Database and Stormwater Probe.
- **Portable case folders:** MRT, Noise and Stormwater write a folder that `eddy3d-cli` solves later, and every run script comes for Windows and for macOS/Linux.

## Fixes

- **MRT with the Radiance engines:** sunlight at a point could be wrong by several hundred W/m² in single hours, in every earlier version. The In-House engine had the same error above Draft quality. Averages were right. Run an MRT study again if you use its single hours.
- **PALM-4U with radiation:** on a busy computer a run could crash or finish with a wrong radiation field and no message. New cases use another PALM raytracing option that does not. Run an earlier case again if its result matters. Two runs of the same case now differ slightly from moment to moment, so compare averages.
- **Resuming a run in `eddy3d-cli`** keeps a solved field that was not yet reconstructed, and a failed solve is no longer hidden by a later step.
- **`eddy3d-cli` reports a diverged run** for Indoor, campus, CHT, HAM and species cases too.
- **Windows:** folders that a virus scanner is still reading no longer make a step fail.
- **SurfaceTemp:** more of the work runs on the GPU.

## Known limits

- Buildings that touch each other can stop Outdoor+ meshing.
- Indoor and Outdoor+ meshing can still keep sealed cells ([1715](https://github.com/Eddy3D-Dev/Eddy3D/issues/1715)).
- OpenLB validation runs are accepted when the two halves of the averaging window differ by up to 7 % (was 5 %).

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.26.0.827...v1.28.1.827

### 1.28.0.827 (December 29, 2026)

Withdrawn on the day it came out because of packaging faults. Use 1.28.1.827.

### 1.27.0-beta.827 (December 14, 2026)

Eddy3D 1.27.0-beta.827 is a pre-release following 1.26.0.827. It upgrades every OpenFOAM workflow to OpenFOAM 14 across native Windows (FoamWin), WSL2, and Containerized engines, adds GPU-accelerated air solves (`gpuSimpleFoam` and Outdoor+ GPU air loop), and brings ReCliDaR representative-days clustering, cumulative sky solar irradiation, perimeter mesh controls, and portable MRT/Stormwater/Noise case folders. Install through Rhino's Package Manager (`PackageManager`, tick **Include pre-releases**, search **Eddy3D**; Rhino 8.27 and Rhino 9, Windows and Mac).

## Read before upgrading

- **OpenFOAM 14 cutover (clean replacement for OpenFOAM 12 / blueCFD-Core):** Windows workflows now run natively on `dhanninacs/foamWin` (`v14.0.0-win.19`) plus Eddy3D's precompiled `of14-win64-27f98ba` solver overlay (`urbanMicroclimateFoam`, `viewFactorsGen`, `solarRayTracingGen`, `calcLAI`, `hamFoam`, `faceAgglomerate`), WSL uses Ubuntu 24.04 + `openfoam14` with `$FOAM_USER_LIBBIN` patches, and Containerized uses `ghcr.io/eddy3d-dev/openfoam:14-umcf-27f98ba`. Legacy `.gh`/`.ghx` definitions saved with `BlueCFD` automatically run on `FoamWin`.
- **Re-open OpenFOAM engines in `Eddy3D Setup`:** Run **Eddy3D Setup** (`Eddy3D -> 00 | Setup`) to install/update `FoamWin`, the Windows solver overlay, MS-MPI (for parallel FoamWin), or the shared OF14 container image before running studies.

## New

- **Native Windows & multi-platform OpenFOAM 14 support:** Verified across Outdoor Wind, Indoor (`multicomponentFluid` species), CHT (`foamMultiRun`), HAMSTAD (`hamFoam`), and Outdoor+ 4-region coupled UMF workflows with OpenFOAM 12 cell-product `DivDevTau` stability restored across UMF, incompressible/compressible momentum transport, atmospheric, and GPU libraries.
- **GPU air solvers:** Opt-in `SIMPLE (GPU)` (`gpuSimpleFoam`) and `COUPLED (GPU)` / `COUPLED (CPU)` options on Windows and x86-64 Linux NVIDIA containers, plus `GPU Air Loop` on UMF **Simulation Settings** (`-gpuAir`) and pre-launch GPU VRAM checks + single-GPU determinism in the container build.
- **Representative Days component** (`Outdoor`): ReCliDaR climate clustering directly on the Grasshopper canvas and `eddy3d-cli`.
- **Cumulative Sky & Perimeter Mesh controls:** **Solar Irradiation** / **DLI** gain a **Sky** cumulative-sky input; **Mesh Settings** adds **Perimeter Surface Level** and **Perimeter Layer Count**.
- **Portable host scripts & CLI parity:** **MRT**, **Stormwater**, and **Noise Run** write portable case folders, and `PALM`, `WRF`, `FluidX3D`, `Outdoor`, `Outdoor+`, `Indoor`, and `LBM` carry both `.bat` and `.sh` launchers across OSes.

## Fixes

- **FoamWin / WSL2 / Container reliability:** Parallel `viewFactorsGen` ray-search alignment on 4-region vegetated campus cases, `CampusCommands.IsParallel` forcing serial steps when `Subdomains = 1`, stale-mesh refusal before `Simulate`, and Windows CUDA library discovery via `FOAMWIN_CUDA_BIN`.
- **Viewers & MRT:** Preserved Vertex colour mesh geometry/colours when toggled, and recorded `SurfaceTemp` stage metadata cleanly in MRT case folders.
- **Cross-platform Windows CLI & encoding fixes:** Clean CSV output on `eddy3d-cli representative-days`, Python discovery bypassing the WindowsApps stub, and LF normalization for portable shell scripts.

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.26.0.827...v1.27.0-beta.827

### 1.26.0.827 (December 2, 2026)

Eddy3D 1.26.0.827 follows 1.25.0.827. It makes MRT faster and lighter on memory (GPU sun, sky view and Two-Phase, sparse view factors), fixes templates that never updated once downloaded, and polishes LiDAR Site, City Surface and the weather browser. Install through Rhino's Package Manager (`PackageManager`, search **Eddy3D**; Rhino 8.27 and Rhino 9, Windows and Mac).

## Read before upgrading

- **LiDAR Site: smaller default site.** Size defaults to 200 m (was 400 m) and Terrain Size to 250 m. When Terrain Size is not wired and Size is larger than it, the terrain is 1.25 x Size (it was 2 x Size), so an existing definition with an unwired Terrain Size gets a smaller terrain: 500 m instead of 800 m for a 400 m site. Wire Terrain Size to keep the old extent.
- **`eddy3d-cli mrt` defaults to the In-House engine**, as the canvas already did. Native and Containerized are still selectable and still checked when asked for.
- **Sky Exposure, Engine = Auto** uses the OpenCL GPU from 4,000 positions up and Embree below.

## New

- **Select Template keeps templates current.** A downloaded template is opened from the cache only when it is byte for byte the file on the template branch; otherwise it is downloaded again, and the cached copy is used when GitHub cannot be reached. Upgrading Eddy3D re-syncs the list for the new version by itself. Until now a template was never downloaded again once opened.
- **MRT on the GPU:** sun, sky view factor and Two-Phase run on OpenCL, view factors are stored sparse, and annual Radiance results are read in slabs, so large scenes need much less memory. MRT Scene checks the memory a run needs before it starts and says how to reduce it.
- **Two-Phase (preview) runs on the In-House engine** instead of falling back to native Radiance.
- **Download Weather:** the climate browser opens on the station wired into the component instead of the one nearest your IP address.
- **City Surface:** Roof Hints sits right after Footprints on a newly placed component, so LiDAR Site's outputs wire across in the same order. Existing definitions keep their layout.
- **Templates:** MRT_Radiance is the annual MRT template again, and MRT_Mixed and MRT_Radiance are updated.

## Fixes

- **MRT Surface:** a Material list laced against a single Geometry branch no longer stacks identical copies of the surfaces (which stalled shortwave at 0%); the copies are removed with a warning.
- **City Surface:** degenerate faces are removed, so complex urban blocks no longer produce invalid meshes.
- **SurfaceTemp (EnergyPlus) and MRT Solve** show the default Working Directory remark consistently.
- **Climate browser:** exporting a chart no longer freezes the window.
- **Simulation node:** a full broker store no longer blocks the backup folder or a restart, is reported once instead of once per part, and sizes read in MB/GB; old builds are pruned to the five newest.

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.25.0.827...v1.26.0.827


### 1.25.0.827 (November 30, 2026)

Eddy3D 1.25.0.827 follows 1.23.0.827 and includes everything from the 1.24.0 beta. It brings the In-House MRT and SurfaceTemp engine as the default, Import GIS Layer, Stormwater and Screenshot in the release build, and a rebuilt material and library browser. Install through Rhino's Package Manager (`PackageManager`, search **Eddy3D**; Rhino 8.27 and Rhino 9, Windows and Mac).

## Read before upgrading

- **MRT, MRT Solve and SurfaceTemp (EnergyPlus) default to the In-House engine** on a newly placed component: no Radiance or EnergyPlus install is needed. Existing definitions keep the engine they were saved with; Native and Containerized stay selectable.
- **SurfaceTemp results change.** The solver has a black-body sky with a matching exterior film, conducts through each hour's own film, and solves each point at the wind of its own height. Re-run studies you want to compare.
- **Radiance sun term changes.** Each hour's sun is spread along its path, so hourly values at a shadow's edge differ from 1.23.0.
- **MRT View Factors is now MRT Scene.** Same component; existing definitions keep working.
- **Deconstruct Weather: Period reads hours of the year.** A number (or a list of numbers) wired to Period is now a 0-based hour of the year, the numbers the Hour of Year output writes. A single text value 0-16 is still a period index.
- **Live Wind Tunnel:** the side boundaries are open far-field boundaries instead of slip walls, so flow round a large block is no longer squeezed through the side corridor. Values near the sides differ from 1.23.0.

## New

- **Import GIS Layer** (01 | Pre): GeoJSON, ESRI Shapefiles and GeoPackages placed in the same site frame as Site Context and City Surface, one branch per feature, with a Class Field, a Radius around the site and a Layer picker for GeoPackages. Its Layer Outlines and Layer Names feed City Surface's ground layers, and Legend Names / Legend Colours feed Grasshopper's Legend.
- **Stormwater ships** (09 | Stormwater): design storms, runoff, ponding and flow lines, with the Ponding Report and Region Report in 07 | Post.
- **Screenshot** ships (07 | Post): views and legends exported beside the canvas (Rhino stays responsive), an 8K preset, *Crop whitespace*, legends readable in every view, and file names that carry the picture's size.
- **MRT and SurfaceTemp (EnergyPlus): In-House engine** with Eddy3D's own Radiance DDS and EnergyPlus-style thermal and green-roof solvers and OpenCL GPU acceleration; GPU longwave is chunked so city-scale scenes no longer overflow.
- **Reopening a document** brings back MRT results, MRT Scene and SurfaceTemp (EnergyPlus). EnergyPlus is not run twice on the same model.
- **MRT Surface** takes a SurfaceTemp Material assembly, and EnergyPlus solves every layer of it. **One material table** serves SurfaceTemp, CHT, UMF and MRT.
- **SurfaceTemp Material:** 30 more assemblies (EU, US, Asia), outdoor surfaces included, plus irrigated turf; optional Emissivity, Wetness and Wind Exposure inputs. **SurfaceTemp:** optional nonlinear surface exchange and an "Unconditioned behind" setting.
- **Deconstruct SurfaceTemp** reads an EnergyPlus run from a VF Model or MRT Result: values per sensor or point, surface outlines and a coloured polygon mesh.
- **One set of inputs across models:** a tree canopy, an ABL inflow (WRF's included), weather (an EPW path or an in-memory Weather record such as WRF Weather) and building/terrain geometry are accepted by every component that takes them — Outdoor, Outdoor+, LBM, MRT and PALM-4U. Mesh-only Buildings/Terrain/Vegetation inputs take any geometry, Live Wind Tunnel takes a Box Domain, and Deconstruct Case / Check Geometry read LBM, PALM, CHT and indoor species cases.
- **Outdoor+:** Albedo and Emissivity inputs on Terrain Region and Building Region.
- **Live Wind Tunnel:** tree crowns slow the wind (new Vegetation input); the banner shows simulated time and step rate.
- **Library browsers:** redrawn tree crowns, material sections, terrain and chart figures, glyphs across the catalogs, accent-insensitive search and a Group filter.
- **Climate browser:** an outdoor comfort (UTCI) matrix by sun and wind, wind roses by time of day, Lawson activities on the wind-rose legend, and more heat maps (direct normal, diffuse horizontal, sky cover, precipitation).
- **Site Context** draws water and land-cover zones in their own colours without flickering against the terrain. **LiDAR:** free sources for Canada, NRW, São Paulo, Poland, Great Britain, Finland, Latvia, Lithuania, Belgium, Ireland, Spain and Slovenia.
- **Calendar** has a Date output and **Convert Units** a Unit output.

## Fixes

- **MRT Run:** a Run toggle wired as true runs once instead of looping.
- **MRT view-factor cache:** the key includes the geometry that blocks each view, so moving only that geometry no longer reuses old view factors.
- **Radiance:** negative diffuse values at a shadow's edge are repaired.
- **Live Wind Tunnel on macOS** no longer leaks memory until Rhino runs out.
- **Setup** names Windows 11 correctly and finds the GPU on machines without Docker or Podman ([discussion 121](https://github.com/orgs/Eddy3D-Dev/discussions/121)).
- **Extrusions** with a single face are no longer dropped by PALM-4U, Stormwater and Noise.

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.23.0.827...v1.25.0.827

### 1.24.0-beta.827 (November 26, 2026)

Eddy3D 1.24.0-beta.827 follows 1.23.0.827. It is a pre-release: in Rhino's Package Manager tick **Include pre-releases** and search **Eddy3D** (Rhino 8.27 and Rhino 9, Windows and Mac).

#### Read before upgrading

- **SurfaceTemp results change.** The solver has a black-body sky with a matching exterior film, conducts through each hour's own film, and solves each point at the wind of its own height. Re-run studies you want to compare.
- **Radiance sun term changes.** Each hour's sun is spread along its path, so hourly values at a shadow's edge differ from 1.23.0.
- **MRT View Factors is now MRT Scene.** Same component; existing definitions keep working.

#### New

- **MRT and SurfaceTemp (EnergyPlus):** an *In-House* engine option, with Eddy3D's own Radiance DDS and EnergyPlus-style thermal and green-roof solvers and OpenCL GPU acceleration. It is new in this beta.
- **Reopening a document** brings back MRT results, MRT Scene and SurfaceTemp (EnergyPlus). EnergyPlus is not run twice on the same model.
- **MRT Surface** takes a SurfaceTemp Material assembly, and EnergyPlus solves every layer of it.
- **One material table** for SurfaceTemp, CHT, UMF and MRT.
- **SurfaceTemp Material:** 30 more assemblies (EU, US, Asia), outdoor surfaces included, plus irrigated turf. Optional Emissivity, Wetness and Wind Exposure inputs.
- **SurfaceTemp:** optional nonlinear surface exchange and an "Unconditioned behind" setting.
- **Deconstruct SurfaceTemp:** reads an EnergyPlus run from a VF Model or MRT Result; values per sensor or point; surface outlines; a coloured polygon mesh.
- **Outdoor+:** Albedo and Emissivity inputs on Terrain Region and Building Region.
- **Live Wind Tunnel:** tree crowns slow the wind (new Vegetation input).
- **Calendar** has a Date output and **Convert Units** a Unit output.

#### Fixes

- **MRT view-factor cache:** the cache key now includes the geometry that blocks each view, so moving only that geometry no longer risks reusing old view factors. The cache lives with Eddy3D's other caches in the local app-data folder.
- **Radiance:** negative diffuse values at a shadow's edge are repaired.

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.23.0.827...v1.24.0-beta.827

### 1.23.0.827 (November 24, 2026)

Eddy3D 1.23.0.827 follows 1.22.1.827. It brings the climate browser as a standalone app and a website, a rebuilt MRT surface and EnergyPlus path, Analysis Grid, and fixed run scripts for WSL and for containers on Windows. Install through Rhino's Package Manager (`PackageManager`, search **Eddy3D**; Rhino 8.27 and Rhino 9, Windows and Mac).

## Read before upgrading

- **WRF Run: Ranks is now CPU Count.** Auto is the machine's physical cores minus two.
- **Changed defaults.** MRT's Radiance quality defaults to Draft, and Site Context's land cover is off by default.
- **MRT surface temperatures.** The EnergyPlus run folder is now `EnergyPlus/Eddy3D.epJSON`, and Surface Exchange picks CarrollMRT (default) or ScriptF.
- **Facade Grid is now Analysis Grid.** Existing definitions keep working; the component carries the new name.
- **NSRDB weather source: no bundled default key in this build.** Set your own key in `NSRDB_API_KEY` or `~/.nsrdbrc`. Every other weather source works as before.

## New

- **Climate browser:** new views for facade irradiation, sun path (also Cartesian), wind-driven rain, freeze-thaw, ground temperature, PV yield, window shading, degree days and a yearly comfort chart, with hover readouts. Each view in Rhino has *Copy link* and *Open online* to the same view on [climate.eddy3d.com](https://climate.eddy3d.com), the browser as a website in 8 languages, where ground temperature, wind rose, psychrometric chart and PV yield now animate through the year. The street map is OpenFreeMap's vector style and pans as one picture.
- **Eddy3D Climate:** the climate browser as a standalone app (in the repository; not part of the YAK package).
- **MRT:** Analysis Grid with one cell per mesh face and terrain and buildings on one clipped lattice; surfaces larger than Patch Size are split; polygons, shades and the Radiance scene leave out what lies under the terrain; View Factors has a Polygons output; the run console has a *Keep in front* tick and a steadier ETA; SurfaceTemp (EnergyPlus) shows the run's percentage.
- **Deconstruct UTCI:** P5 and P95 outputs and comfort autonomy metrics; P5 / P95 on the Statistic dropdowns.
- **WRF Domain** draws a satellite image or a street map under the domains. WRF links only the GRIB files of the run's window, reuses forecast cycles, keeps one GFS cache per machine and names cases by site and start.
- **Stormwater:** water balance over time, a Region Report and classed colours.
- **Flex Legend:** right-click *Draw Field* and *Label Isolines*.
- **Viewshed:** unwired Normals take the Context face each point sits on, and points under the terrain see nothing.
- **Esinti MCP:** canvas tools, resource links and a *Copy MCP config* action.

## Fixes

- **Wind Scripts on Windows** ([discussion 117](https://github.com/orgs/Eddy3D-Dev/discussions/117)): for WSL, `RunAll.bat` is now a Windows batch file (it was a bash script and could not run), and each step keeps its command chain in a `.sh` beside its `.bat`. For Docker and Podman, each step also gets a `.bat` launcher and there is a `RunAll.bat` to double-click.
- **Probe points with no cell** stay empty: AFN Cp reads the Probe's Cp values instead of writing 0, Scalar Field Viewer shows no data instead of 0, and Convert Units no longer returns -273.15 °C.
- **SurfaceTemp (EnergyPlus):** a Run toggle held true delivers its result, and a run stops the EnergyPlus an earlier one left in its folder.
- **UMF Timing** closes the hourly weather tables at endTime.
- **Select Template** lists templates without the GitHub API when it is rate-limited.
- **Indoor Case** warns when a supply is drawn past the room.
- **Climate catalog:** 413 onebuilding entries pointed at files that had moved.

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.22.1.827...v1.23.0.827


### 1.22.2-beta.827 (November 23, 2026)

Eddy3D 1.22.2-beta.827 follows 1.22.1.827 with 135 commits: the climate browser grew into a standalone app and a website, WRF Domain shows maps, and the run scripts written for WSL and for containers on Windows were fixed. This is a pre-release. Install through Rhino's Package Manager (`PackageManager`, search **Eddy3D**, tick *Include pre-releases*; Rhino 8.27 and Rhino 9, Windows and Mac).

#### Read before upgrading

- **WRF Run: Ranks is now CPU Count.** Auto is the machine's physical cores minus two.
- **Changed defaults.** MRT's Radiance quality defaults to Draft, and Site Context's land cover is off by default.
- **NSRDB weather source: no bundled default key in this build.** Set your own key in `NSRDB_API_KEY` or `~/.nsrdbrc`. Every other weather source works as before.

#### New

- **Climate browser:** new views for facade irradiation, sun path (also Cartesian), wind-driven rain, freeze-thaw, ground temperature, PV yield, window shading, degree days and a yearly comfort chart, with hover readouts on every view. Each view in Rhino has *Copy link* and *Open online* to the same view on [climate.eddy3d.com](https://climate.eddy3d.com), the browser as a website in 8 languages. The street map appears under the station dots once zoomed in, and the divider between the panes can be dragged.
- **Eddy3D Climate:** the climate browser as a standalone app (in the repository; not part of the YAK package).
- **WRF Domain** draws a satellite image or a street map under the domains. WRF links only the GRIB files of the run's window, reuses forecast cycles, keeps one GFS cache per machine and names cases by site and start.
- **Stormwater:** water balance over time, a Region Report and classed colours.
- **Flex Legend:** right-click *Draw Field* and *Label Isolines*.
- **Viewshed:** unwired Normals take the Context face each point sits on, and points under the terrain see nothing.
- **Esinti MCP:** canvas tools, resource links and a *Copy MCP config* action.

#### Fixes

- **Wind Scripts on Windows** ([discussion 117](https://github.com/orgs/Eddy3D-Dev/discussions/117)): for WSL, `RunAll.bat` is now a Windows batch file (it was a bash script and could not run), and each step keeps its command chain in a `.sh` beside its `.bat`. For Docker and Podman, each step also gets a `.bat` launcher and there is a `RunAll.bat` to double-click.
- **Probe points with no cell** stay empty: AFN Cp reads the Probe's Cp values instead of writing 0, Scalar Field Viewer shows no data instead of 0, and Convert Units no longer returns -273.15 °C.
- **UMF Timing** closes the hourly weather tables at endTime.
- **Select Template** lists templates without the GitHub API when it is rate-limited.
- **Indoor Case** warns when a supply is drawn past the room.
- **Climate catalog:** 413 onebuilding entries pointed at files that had moved.

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.22.1.827...v1.22.2-beta.827

### 1.22.1.827 (November 17, 2026)

Eddy3D 1.22.1.827 follows 1.22.0.827 with 71 commits, mostly new Sun Path and terrain features, plus a few changed defaults. The fast test suites ran on Windows against this build before release, together with the pedestrian-sample engine tests, and the packaged build was loaded in Rhino 8 (all 289 components).

#### Read before upgrading

- **City Surface: Terrain is now the whole ground.** The separate *Full Terrain* output is retired. A saved document that wired it loads with those wires moved onto **Terrain**, and the component says how many it moved.
- **Share Pack is now Share Bundle.** Same component, new name; saved documents keep working.
- **Changed defaults.** Sun Hours now defaults to an Offset of 0.2 m (it was 0.01 m), and the other Sun components follow. Noise Receivers puts receivers on roofs by default, on the ground grid's spacing.
- **A units change re-solves every Eddy3D component that holds geometry or scales to the model units.**
- **NSRDB weather source: no bundled default key in this build.** Set your own key in `NSRDB_API_KEY` or `~/.nsrdbrc`. Every other weather source works as before.
- **Install:** through Rhino's Package Manager (`PackageManager`, search **Eddy3D**; Rhino 8.27 and Rhino 9, Windows and Mac), or with the Eddy3D Setup app for Windows from the [GitHub release](https://github.com/Eddy3D-Dev/Eddy3D/releases/tag/v1.22.1.827) (installer or portable exe). There is no Mac Setup dmg for this release.

#### What's new since 1.22.0

- **Adaptive Terrain** (panel 01 | Pre): graded, conforming terrain resampling, with a Boundary box input and a guard for slow runs.
- **Sun Path** accumulates the shadows of every wired sun, casts hard shadows from the model's own triangles, drapes them over terrain, carries an hours-in-shade legend and draws a wired sun with its time. It takes a Geometry input for the shadows.
- **Analysis Period** reads an hour of year from Calendar or Hour of Year on its day and hour inputs.
- **City Surface** can drape an aerial photo on the ground, including a satellite mosaic where no aerial photograph is open and Denmark's and Norway's sources through a key of your own. Rivers with no ground returns read as water, and bridge decks no longer land on roofs.
- **Brep Grid Points** has a Cells output (one square face per grid point), samples large grids off the UI thread and sizes its limit to the machine's memory.
- **Noise Map** has a Mesh output (one face per value) for the field viewers; roof receivers stand on the roof under them.
- **Share Bundle** viewer: the map is drawn on WebGL, a print carries it, colour-bar labels fit and a wired site mesh is drawn as what it is.
- **Also:** site trees take their crown shape from a right-click choice; Sun Hours and Solar Irradiation accept geometry wired straight into Canopy shades; Flex Legend writes the unit once along the colour bar; weather inputs take an EPW path and stations can be found by address; the new `Eddy3DRustGIS` plugin in the repository adds annual wind comfort in QGIS (not part of the YAK package).
- **Fixes:** the pedestrian sample has its own 30-minute budget, so a hung sample no longer costs the direction its reconstruction; the ML wind pair reads each direction's own reference speed; Stormwater Legend takes an optional Ground input and no longer previews its label planes.

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.22.0.827...v1.22.1.827

### 1.22.0.827 (November 11, 2026)

Eddy3D 1.22.0.827 is the first stable release since 1.18.0.827. It rolls up the 1.19, 1.20 and 1.21 betas and everything after them: 733 commits and 22 new components. The full test suite ran on Windows against this build before release, and the packaged build was loaded in Rhino 8 (all 288 components).

#### Read before upgrading

- **Wind Predictor: X and Y are now one Points input (breaking for old documents).** A saved document that wired Wind Predictor's X and Y inputs loads with those wires dropped and a Remark on the component. Rewire your points to **Points**. The shipped templates are already updated.
- **NSRDB weather source: no bundled default key in this build.** Set your own key in `NSRDB_API_KEY` or `~/.nsrdbrc` to use the NSRDB source in Download Weather. Every other weather source works as before.
- **Install:** through Rhino's Package Manager (`PackageManager`, search **Eddy3D**; Rhino 8.27 and Rhino 9, Windows and Mac), or with the Eddy3D Setup app for Windows from the [GitHub release](https://github.com/Eddy3D-Dev/Eddy3D/releases/tag/v1.22.0.827) (installer or portable exe). There is no Mac Setup dmg for this release; on a Mac, use the Package Manager.

#### What's new since 1.21.1-beta

- **Terrain from national models in Site Context:** England, France, Scotland, Wales, Norway, Estonia, Tasmania, Austria, Luxembourg, Bavaria, Lower Saxony, North Rhine-Westphalia, Rhineland-Palatinate, Hesse, Brandenburg with Berlin, South Tyrol, Poland, Czechia, the Netherlands (AHN), Switzerland (swissALTI3D) and Emilia-Romagna's coastal surveys.
- **LiDAR Site:** NOAA Digital Coast, Luxembourg, Navarra, Kanton Zürich, Brussels and IGN's overseas departments; only the tiles a site touches are fetched.
- **New components:** Analysis Results (one read of every solver's result), Compare Weather, Compare Wind Climates and Layer Runoff.
- **Esinti:** result objects and legends read back as their fields.
- **Pedestrian sample:** wall points carry their cell's value.
- **Fixes:** the Esinti MCP server parses again (a quoting error on dev had stopped it starting) and the Probe banner says what is cached on disk.

#### Earlier changes

The full lists are in the beta notes: [1.19.0-beta](https://github.com/Eddy3D-Dev/Eddy3D/releases/tag/v1.19.0-beta.827), [1.20.0-beta](https://github.com/Eddy3D-Dev/Eddy3D/releases/tag/v1.20.0-beta.827), [1.21.0-beta](https://github.com/Eddy3D-Dev/Eddy3D/releases/tag/v1.21.0-beta.827), [1.21.1-beta](https://github.com/Eddy3D-Dev/Eddy3D/releases/tag/v1.21.1-beta.827).

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.18.0.827...v1.22.0.827

### 1.21.1-beta.827 (November 9, 2026)

**What's Changed**

* UTCI/PET (Simulation): a velocity vector on Wind Speed is read as its speed
* Material components: the banner names the material
* Probe: wait for a finished output file, not a new one
* Probe: a solid region is sampled on its surface patch
* Probe: an all-times run no longer waits on a stale later segment
* Surface Material and Soil Material: property banner on the Message strip
* Building Material: property banner on the Message strip
* Outdoor+ Case and Outdoor Case: Terrain output
* Outdoor+: CPU -1 is auto, sized from the air mesh
* UMF templates: take humidity out of the air stop test
* Live Residuals: one stacked plot per region of a multi-region case
* Load probe: the COM hang was an em dash, and the dump now prints
* Outdoor+ Case: persistent Message strip like Outdoor Case
* City Surface: a deck's ends run into the hill
* Probe: 'nothing found' names the folder a multi-region case writes
* City Surface: a deck lands only on a bank under its plane, and the ground inside a slab is cleared
* AIJ C-E empty-domain control: wide runs on the r6 datum image
* Result mark: seated on what a component shows, not on its clipping box
* Calendar: enforce minimum body width
* Convert Units: group the unit dropdowns into one submenu per quantity
* UTCI/PET Legend: the Eddy mark sits in the legend's plane, below its labels
* Rename MetaFOAM.CaseFields to ProbeableFields: it broke Eddy3DCli.Tests
* UTCI/PET Legend: Label Points are not previewed
* Result mark: one mark where several results share a place
* Probe: no 'nothing found' warning while its own run is going
* UMF Case: a case already written is loaded without a Read click
* Probe field test: solve inside a document
* Probe: Field lists region/field for a multi-region case; Region input retired
* City Surface: a bridge deck is one plane with two smooth sides, and the ground under it is the riverbed
* Probe: Region and Field are dropdowns read off the case
* Probe: a pasted copy mints its own name
* macOS run windows: every window of a cascade closes itself
* CLI: make a relative case dir absolute once, at the boundary
* Windows container and blueCFD terminal runs: one launcher per launch
* Update README.md
* Convert Units: the From-To banner shows with no values wired
* Delete .jules directory
* Container terminal runs: one launcher script per launch on macOS
* UMF solve: stop sed -i flooding the log with permission warnings
* LiDAR Site: Origin output, printed as a table in the Site Report

### 1.21.0-beta.827 (November 2, 2026)

**What's Changed**

* Weather: Open-Meteo models and satellite radiation, PVGIS, NASA POWER, Copernicus CDS; CCKP in Morph Weather by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1240
* Rank Scalar and Vector Field Viewer inputs by use by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1242
* LiDAR Site: river, stream and canal centrelines become water ribbons by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1241
* Overpass: an empty cell two mirrors agree on stays cached by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1244
* Node smoke test: fail on a native library that did not load by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1245
* City Surface: warn when layer lists arrive with no Layer Outlines by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1247
* Climate browser: open on the nearest file, never on row 0 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1249
* LBM Case: explicit Engine dropdown instead of engine-by-Settings-type by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1243
* Deconstruct Weather: Sun Vector, monthly statistics, ground temperatures by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1246
* City Surface: bridges become decks, bridge roads leave the riverbed by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1250
* LiDAR Site grouped outputs; Deconstruct Weather + menu by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1251
* City Surface: Roof Fit (Auto / Standard / Strict), Auto by the LiDAR programme by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1252
* Wind Climate: ISD years cached only once settled; damaged ERA5 years refetched by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1253
* City Surface: every bridge, whatever the survey calls it by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1254
* City Surface: the needle at a notch corner — reproduction and dump by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1255
* City Surface: notch-corner needle — ground truth beside the open reproduction by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1256
* City Surface: the LoD2.0 form is the floor of every LoD2.x roof by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1257
* LBM: one solver per case, a way to ask what runs, and the solver window back by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1258
* Validation: OpenLB master measured and not adopted; body count fix by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1260


**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.20.0-beta.827...v1.21.0-beta.827

### 1.20.0-beta.827 (October 28, 2026)

**What's Changed**

* feat(wind): ABL self-sustainment check (ASCE CWE AC 5-9) on every profile inlet by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1089
* feat(site): Data Coverage — which layers a site can be built from, before any fetch by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1088
* feat(site): natural-hazard history for the Site Report and site-context by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1084
* test(lbm-cli): the stand-in solver gives up when its case directory is gone by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1090
* feat(fluidx3d): live server phase 1 — memory-mapped slice, command channel, in-place re-voxelisation by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1085
* feat(probes): pedestrian probes written by Outdoor and Outdoor+ Case by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1092
* fix(umf): air seed above every roof; no-terrain floor uncoupled by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1093
* feat(umf): no terrain wired means a flat default terrain, coupled by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1094
* fix(umf): pin the patched 12-umcf-2746fa2 image; guard pin vs Dockerfile by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1095
* Probes follow-ups: one height, circular region, green success, ETA, faster log parse by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1096
* fix(clean): re-solve the case's readers so the viewer drops stale data by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1097
* feat(site-context): cache every raster range on disk; Ground Zones output by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1098
* feat(scripts): Eddy3D status lines in bold in interactive windows by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1099
* Wind probes after the solve; a finished mesh re-solves the case by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1100
* Site Context: draw buildings opaque by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1101
* Live Residuals: dashed residual goal lines by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1102
* Terminal DONE lines in green by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1103
* ParaView pedestrian layer: interpolate, don't terrace by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1104
* Live Residuals: steady study ETA by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1105
* Cylinder refinement box: extension moves the sides; default 33 % by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1106
* Site geometry preview: one palette, no z-fight cascade by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1107
* Live Residuals: residual goals in their own dark colour, labelled by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1108
* Height Bands follow the terrain by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1109
* One OpenLB image for CPU and GPU runs (openlb-wind:1.9.3) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1110
* feat(city-surface): LoD 2.0 and 2.1 roofs, lattice terrain, LiDAR row in Pre by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1111
* validation(lbm): turbulent-inflow arms for AIJ Case A on OpenLB and FluidX3D; synthetic inflow becomes the FluidX3D default by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1091
* Outdoor Case: air wash drawn in the foreground so the site shows inside by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1112
* Translate Date To Hours: move beside the other time tools by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1113
* feat(wind): scale-resolving on the critical directions — kOmegaSSTDES arm, two-phase transient average, sector ranking by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1087
* test(cli): height bands follow the wind template's ground surfaces by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1114
* fix(city-surface): skipped footprints leave the sheet, outlines cut at the lattice, crisp preview by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1115
* feat(viewer): Streamline Map display mode + Blue → Red ramp by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1116
* feat(city-surface): inputs in LiDAR Site's order, result cached on disk, LiDAR links in a column by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1118
* fix(city-surface): first three inputs are LiDAR Site's first three outputs by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1119
* feat(lidar-site): terrain wider than the buildings; city-surface: every footprint built by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1120
* fix(lidar-site): the LiDAR browser is a map, no spec sheet by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1121
* docs(tools): standalone lat/lon picker page by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1122
* Stale-branch triage: Case D probe names, epsilon-only seed arms, SAC signing notes by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1123
* perf(city-surface): roof fits, labels, lattice, roof samples and LAZ decode on every core by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1125
* feat(openlb): CUDA build carries every solver feature (source; guards stay until the image is rebuilt) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1124
* dicehub OF13 leftovers: OF12 time-unit parse, Height Bands estimate, concurrent directions by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1126
* feat(site-picker): pick a site on a satellite map from its own component by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1127
* docs(wind): the steady-RANS wake caveat, one string on three surfaces by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1128
* test(ml): no leeward-wake flag; the surrogate is no worse behind a building (AIJ, pre-registered) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1129
* feat(lidar-site): tree crowns from the cloud, land cover in its frame; City Surface carries z0 per layer by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1130
* docs: open LiDAR point clouds beyond AHN and 3DEP by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1131
* fix(report): the wake caveat quotes Case B's tunnel closure at the solver's height by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1132
* feat(wind): empty-domain twins for the ABL self-sustainment check (F2, PO 4-1) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1133
* fix(ice): a validation job runs the build it started with; a dead test host leaves a dump by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1117
* feat(wind): transient eddy-viscosity cap study (3c-iv) — transient stays at 1e5; ABL reader drops lineCell's ground-entry duplicate by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1134
* docs: ranked feature ideas for what to build next by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/803
* QGIS: ML Wind Predictor + annual comfort as pure Python by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/889
* Open-Meteo: EPW for any coordinate (openmeteo-epw) + attribution by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1135
* docs: LiDAR sources round 2 — a keyless COPC mirror for ~17 countries by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1136
* Node setup: proxy credentials, longer timeout, numbered name on conflict by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1138
* feat(transient): scale-resolving numerics; near-wall record on the validation fixtures by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1137
* docs(ideas): viewshed note names the current panel and the shipped VSC by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1139
* GPU sun hours, viewshed and VSC on OpenCL, with a visible CPU fallback by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1140
* Wind live view and solver features for the two LBM engines by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1141
* City Surface: five national LiDAR sources, roads layer, OSM roof:shape, terrain ring, LoD2 oracle by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1142
* Roof hints on the canvas: LiDAR Site → City Surface by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1143
* OpenCL for every remaining caster; GPU occlusion engine as an opt-in by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1144
* Canopy sun hours take the GPU twin by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1145
* OpenCL ports 1–10: stormwater, 2D tunnel, MRT, sky view, noise, surface temp, comfort, ML grids by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1147
* OpenCL ports, round two: fused comfort pipeline, UTCI, PET, City Surface raster + RANSAC; fp64 verified on a Quadro RTX 6000 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1148
* GPU launches sliced into ~30 ms pieces in the shared host by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1149
* Sliced launches for the sky-view, RANSAC, ML-grid and PET hosts by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1150
* OpenCL round three: device-resident MRT → UTCI chain, single launches up to 256k items, live-Rhino layout checks by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1151
* test(outdoor): two Rhino-hosted fixtures follow the box and cylinder sizing they predate by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1152
* docs(gpu): fp64 re-measurement after the single-launch threshold by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1153
* feat(gpu): MRT direct shortwave's sun visibility traces on the device by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1154
* test(rhino): device-resident MRT → UTCI chain through the real UtciCMP in live Rhino 8 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1155
* test(gpu): PET per-call timing on both parity tests by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1156
* perf(gpu): standalone UTCI post-processing parallel (0.9x → 1.4x on the M2 Max) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1157
* docs(gpu): ICE round five after #1154–#1157 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1158
* feat(gpu): canopy shortwave crown crossings trace on the device (path_inside kernel) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1159
* feat(cli): mrt config takes settings.compute (auto|cpu|gpu) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1160
* docs(mrt): settings.compute on the CLI mrt config by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1161
* feat(gpu): view-factor sweep fused on the device — 28x on the longest MRT stage by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1162
* test(rhino): fused view-factor sweep inside live Rhino 8 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1163
* fix(gpu): Sky Exposure / sky-view trace a named GPU in one launch by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1164
* test(rhino): Sky Exposure's three engines inside live Rhino 8 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1165
* docs(gpu): fused view-factor sweep on the Quadro and in live Rhino by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1166
* feat(gpu): Auto takes the GPU occlusion tester where Embree is absent by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1167
* fix(cli): culture-proof daylight percentages; Auto occlusion test knows the GPU rung by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1168
* test(node): the two sbatch/core tests stop re-probing the machine by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1169
* feat(gpu): AnnualHourTree gather has a device twin (measured a loss; Auto keeps the CPU) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1170
* feat(gpu): shortwave hour loop has a device twin (measured a loss; Auto keeps the CPU) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1171
* docs(gpu): ICE round eleven numbers (hour loop bit-identical on fp64, gather) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1172
* feat(pet): remove the GPU engine option from PET (Simulation) and eddy3d-cli pet by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1173
* feat(lwt): time means are a Mean toggle; Speed/Pressure/Vorticity outputs carry them by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1174
* perf(ml): UMag resample fans its nearest-neighbour queries across the cores (8x, bit-identical) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1175
* docs(mrt): the sun multiply's measured cost, the options, and that it is parked by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1176
* docs(mrt): sun-multiply options projected to 100k sensors by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1177
* docs(mrt): a binary adapter on DdsIllReader makes the binary option whole by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1178
* perf(mrt): binary matrices through the Radiance chain and a sparse sun step on the host by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1179
* feat(mrt): the tutorial's outdoor Two-Phase methods: a Two-Phase preview and an MF:6 sun by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1180
* fix(cli): the real leftovers of the open CLI-parity tickets (#715, #1017, #1020-#1025, #1027) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1181
* Prism layers on terrain: geometry.layers, relaxed ceiling, mergeFaces default; four ICE rounds documented by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1182
* Live Wind Tunnel: Streaks view (speed under moving flow streaks) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1183
* Live Wind Tunnel: Streaks read as lines, not grain by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1184
* Live Wind Tunnel: Streaks as a per-frame LIC by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1185
* Viewport probe: Streaks view seen in Rhino by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1186
* Live Wind Tunnel: Streaks as thin gliding strands, like the reference reel by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1187
* Flow strands on the OpenLB/FluidX3D Live Views and OpenFOAM's Vector Field Viewer by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1188
* LiDAR Site: a reopened document shows the saved result instead of fetching again by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1189
* Name the flow strands LIC (old labels still select it) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1190
* Live Wind Tunnel: LIC runs live on the Mac; Mean averages the smoke by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1191
* feat(site): national terrain models (USGS 3DEP 1 m, Canada HRDEM, Copernicus), a progress bar for LiDAR Site's crowns and land cover, a Site Picker that stays in front by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1146
* OpenLB: whole-cell domain (fixes the stuck geometry), missing-outlet error, platform, generated case names by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1192
* LBM Case: a saved Case Name of "Case" reads as the retired default by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1193
* LBM Case: no remark when a saved "Case" name is read as unset by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1194
* LBM Case: the domain draws as wires and no longer hides the buildings by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1195
* LBM Run: count the solver containers running per case by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1197
* Live tunnel: the smoke's hops run on the GPU (publish 132 ms -> ~15 ms) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1198
* FluidX3D Live View: no dark strip down the right edge and along the top by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1199
* FluidX3D: measure where cell centres sit (i*dx, as assumed) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1200
* LBM settings: the validation inflow arms are named and pinned on the canvas by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1201
* Site Picker: ship it in release builds by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1202
* feat(lidar): download and decode tiles in parallel, and fetch the footprints while the cloud downloads by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1196
* fix(noise): facade receivers follow each building's walls; explain Lden by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1203
* feat(city surface): output all the vegetation - low vegetation beside the tree crowns, both kept with the cached surface by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1204
* fix(city surface): low vegetation nests in the crowns and stands on its own ground; the surface cache is readable across sessions by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1205
* feat(fluidx3d): open side and top faces (free-slip, pressure outlet) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1206
* fix(city surface): say what Low Vegetation leaves out - the trunk space is counted, the tooltip stops claiming "all", the relabel case is named by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1207
* fix(city surface): clean LoD 1.3-2.2 on turned footprints (no saw-tooth, no flutes, no holes) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1208
* fix(city surface): no slits down to the ground, straight borders on skewed lots by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1209
* fix(city surface): no sails from leftover pieces; the oracle ignores slivers by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1210
* docs(domain): City Surface LoD 2.0 tooth tries, remaining walls by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1211
* fix(city surface): no pits down to the terrain at any LoD; seam slivers take the right part by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1212
* feat(city surface): quality benchmark with a ratchet, for the next round of improvements by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1214
* perf(city quality): score a build 3-5x faster, the same numbers by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1215
* fix(city surface): LoD 2.1/2.2 seam strips go to the part beside them (fins) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1216
* feat(stormwater): drainage allowance and Green-Ampt soils from urban-flood-modeling-workflows by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1213
* fix(city surface): a roof plane rises at most one point spacing past its highest return by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1217
* perf(noise): CPU solve 1.8x faster; flat ground follows the buildings by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1218
* fix(noise): a reopened Roads from OSM reads its cache instead of refetching by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1219
* docs(lidar): where a cloud has no building class, and the existing classifiers by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1220
* fix(viewers): Heatmap Mesh reads a wall from its own samples, not blended from the ground and the roof by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1221
* fix(comfort): year-long HOY no longer boxes 254M numbers into an unwired output by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1222
* feat(ribbon): move the foam-dictionary components into 03 | Outdoor+ by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1223
* feat(mrt): View Factors has one Engine dropdown, Compute merged into it by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1224
* feat(lidar): round per-tree crowns, satellite canopy fallback, white-model preview palette by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1225
* feat(lidar): footways, paths, cycleways and steps as a City Surface paths layer by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1226
* feat(lidar): Layer Kinds output — sand, rock, pitch, grass, park, forest and more as layer names by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1227
* feat(lidar): OSM gardens as a land cover layer — own query, z0 0.10 like a park by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1228
* feat(climate): Climate radials view in the climate browser by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1229
* feat(site-picker): remember the last 20 places searched for or used, and let the user select by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1230
* feat(lidar): barriers and street furniture as LiDAR Site outputs 13 and 14 (Roads switch), city-surface --roads files by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1231
* feat(climate): Climate radial opens first with a name card and the zone by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1232
* feat(site-look): bake sun shadows and ambient occlusion into vertex colours so Rhino shows the clay look by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1233
* feat(city-surface): Full Terrain output, the whole ground in one mesh with nothing cut out by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1234
* feat(gui): library browser opens where the user clicked by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1235
* feat(lidar): land cover and gardens are cached per fixed cell, like the roads, buildings and street objects by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1236
* fix(overpass): a fresh client finds silent mirrors in seconds, not in 150 s request timeouts by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1237
* fix(site-look): positions at UTM scale, speckle from coincident wall faces; probes that drive Site Look and City Surface in live Rhino by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1238


**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.19.0-beta.827...v1.20.0-beta.827

### 1.19.0-beta.827 (October 21, 2026)

**What's Changed**

* docs(validation): AIJ Case D at 45° — all three headings scored by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1015
* Validation: AIJ UWE Cases F, G, J, K, L, M solved (OpenFOAM 12 / UMF), probe CSV precision fix by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1036
* eddy3d-cli parity with the Grasshopper plugins (#1016-#1031) and a Stormwater solver fix by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1035
* AIJ validation on PACE ICE: OpenLB G-L, OpenFOAM 12 isothermal J/L, build-lbm vegetation by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1037
* Validation: AIJ FluidX3D H/I (ICE) and ML surrogate F/K/M by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1038
* Climate browser: status text no longer re-lays out the chart pane by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1039
* Climate browser: Weibull pane redesign by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1040
* fix(installer): ship the macOS first-launch fix in the dmg, lead the README with it by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1041
* Canvas feedback batch: Run All preflight, zones guard, weather site, probe time, Share Pack, libraries by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1042
* Live Wind Tunnel: interactive in-process 2D LBM by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1043
* Esinti 300-object cap, Flex Legend title, blueCFD ParaView detection by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1044
* Refuse Simulate when a tree cellZone is missing from the mesh by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1045
* Comfort heat maps: component, climate browser year views, diurnal profile by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1046
* Share Pack viewer: orbiting 3D view by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1047
* Climate browser: one heat map per window, readable legend, Ladybug-style diurnal, Weibull layers by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1048
* Replace "provenance" with "origin" everywhere by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1049
* fix(lbm): Live Wind Tunnel review — blockage, rebuilds, doc switch, trees by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1050
* feat(canopy): Meta/WRI CHMv2 crowns — recipe cyl-1008/of12-v7, canvas on v2 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1051
* Auto cylinder sizes under the blockage limits (2/16/16 %), not onto them by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1052
* Live Residuals: direction label shows n/N by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1053
* OpenLB: fix corner/edge velocities (one material per edge cell) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1054
* docs: measured OpenLB empty-domain inflow profile by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1055
* OpenLB GPU image supports Pascal (SM 61); pin gpu-1.9.3 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1056
* City Surface: watertight terrain + LoD1.2 buildings in one surface (native) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1057
* OpenLB: opt-in ground wall model (GroundWallModel), measured by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1058
* Wind Run: no false 'no mesh' after Run All; re-mesh clears stale solve logs by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1059
* City Surface: verified in Rhino + snappyHexMesh + real LiDAR; three fixes by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1060
* Test + Clean Case: stale run_*.txt logs removed on re-mesh and clean by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1061
* City Surface: LoD2.2 roofs (roof planes), manifold surface by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1062
* feat(canopy): v7 drops crowns where a building stands today; scene year by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1063
* fix(wind): lift OpenFOAM's eddy-viscosity cap; campaign recipe of12-v8 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1064
* City Surface: snap roof ridges to the planes' intersection by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1065
* OpenLB: rough-wall ground law + Ground setting (LBM Run Settings, CLI) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1066
* OpenLB: displacement height d for the log-law inflow by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1067
* OpenLB: opt-in outlet sponge layer (LBM Run Settings, CLI) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1068
* City Surface: no roof needles/spikes, smoother ground by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1069
* Read LAZ point clouds natively (LASzip decoder port) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1070
* LiDAR Site: automatic AHN / USGS 3DEP download + dataset browser by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1071
* LiDAR Site: any LAS/LAZ URL source; fix LAS writer overflow on map grids by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1072
* feat(canopy): v7 classes the crowns by Köppen, not by latitude band by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1073
* City Surface: LoD1.3, ground buffer, city-surface CLI verb; LiDAR browser holes by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1074
* OpenLB: keep the wall-modelled first fluid layer out of the outlet sponge by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1075
* OpenLB: pollutant transport (LBM Case Pollutants, LBM Field Concentration, CLI) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1076
* OpenLB: opt-in synthetic inflow turbulence (vortex method) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1078
* OpenLB: time-varying wind schedule (LBM Run Settings, CLI) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1079
* LBM Live View with recording, settle stop for OpenLB runs by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1077
* OpenLB: thermal buoyancy from surface heat fluxes (LBM Run Settings, LBM Field, CLI) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1080
* OpenLB: static grid refinement around the buildings (LBM Run Settings Refine, CLI) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1081
* fix(outdoor): stale tree porosity after trees are disconnected (Templates#9) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1082
* Release 1.19.0-beta.827 (+ one-script Run All clears old solve logs) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1083


**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.18.0.827...v1.19.0-beta.827

### 1.18.0.827 (October 17, 2026)

**What's Changed**

* Release 1.4.1.827 (stable) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/746
* Release 1.6.0.827 (beta) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/750
* Release 1.7.0.827 (stable) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/767
* Release 1.8.0.827 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/774
* feat(setup): plugin tabs in Eddy3D Setup, the OpenFOAM row split, a container-runtime row, grouped diagnostics by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/865
* feat(weather): bundled 60,868-file climate catalog and a map-backed Station picker by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/866
* feat(weather): interactive station map, Earth Anchor Point as default site, tile text that fits by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/867
* feat(wrf): ship the WRF panel to the public ribbon by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/864
* ci: run the PR workflows only against pre-release and release by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/868
* ui(library): larger map pane, tiles sized to their text, zoom kept across a dot click by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/869
* feat(weather): faint sea/land fill under the station map, and a colour-by switch by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/870
* fix(cht): residual NaN/divergence detection with real fixtures by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/871
* feat(umf): residual column parser, live residuals, and a reachable residualControl key set by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/872
* fix(umf): finish the residualControl key set in the CFDHAM templates, both copies by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/873
* ui(library): pole-safe projection, view kept on dot click, +25 % pane, zoom-out capped at a continent by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/874
* ui(library): Dataset and Period as separate columns in the climate picker by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/875
* ui(library): Period as numeric From / To columns in the climate picker by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/876
* build(installer): the Windows installer builds on a Mac by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/877
* feat(setup): live progress for the elevated installers and the Radiance image pull by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/878
* fix(installer): stage the Windows build under dist/, not /tmp by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/879
* build(installer): the Windows publish is one file — no symbols, no Embree natives beside the exe by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/880
* ci: on-demand Windows build of the standalone Setup exe, as an artifact by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/881
* ui(library): station, state and country as three columns in the climate picker by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/882
* fix(installer): keep the single-file app exe in dist/, and say which exe is which by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/883
* build(installer): a Windows Release build produces the single-file exe (and the installer) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/884
* build(installer): say in the Output window why a build produced no single-file exe by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/885
* release: attach the single-file Eddy3DSetup exe to every GitHub release by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/886
* ui(library): the ASHRAE zone as Zone | Thermal | Moisture columns by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/887
* ui(library): a faint halo around the selected station on the map by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/888
* fix(ml): Wind Predictor derives SDF and Bldg_height through the Dataset Curator's helper by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/890
* fix(setup): container runtime row names the installed engine, links Podman when none is by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/891
* fix(setup): UMF row subtitle no longer ends in the WSL route word by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/892
* feat(climate): psychrometric chart with Givoni strategy zones in the Climate files browser by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/893
* fix(cli): four silent-wrong-answer bugs in the wind-study pipeline by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/895
* fix(cli): decompose the mesh case, and stop silent wrong answers in eddy3d-cli by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/894
* feat(cli): cylindrical wind domain — one mesh for every direction by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/897
* fix(gui): fit the library browser to the monitor it opens on by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/898
* feat(cli): probe, report, OpenLB, and real failure diagnosis — plus a full GH-vs-CLI gap scan by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/899
* Fix three confirmed bugs from GitHub issue review by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/903
* Drop the monthly Umami event cap now that we're self-hosted by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/905
* Written-case preflight, foamToC selection tables, and a function-object catalogue by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/904
* feat(cli): every OpenFOAM setting the canvas exposes reaches eddy3d-cli by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/909
* eddy3d-cli: deployment commands for remote Linux/HPC targets (#902) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/906
* Read Results component, one restart-stitching rule, and an idle guard on Clean Case by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/907
* feat(outdoor): Wellington wind comfort, user-defined criteria, GEM on CFD path by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/901
* Measure #597's wind IC levers — they do not hold, so do not ship them by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/908
* perf(ml): Wind Predictor runs only the missing directions, bounds its width by memory, fixes the CoreML cache by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/916
* fix(gh): variable-parameter components reopen the documents they saved while FIXED (#914) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/918
* perf(wind): Brep Grid Points stops latticing the parent surface of a split face and fans out the curved-face evaluation (#915) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/917
* fix: auto-stop can fire for k-epsilon runs (#911); InstallLock probe builds under SDK 8 (#910) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/921
* feat(node): a simulation node that is one executable by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/920
* feat(esinti): add_component and build_graph report the solve's runtime messages by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/919
* Measure #597's wind IC levers at 2M cells with residual decay by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/912
* Indoor: transient buoyant solve, and say which solver a case runs (Discussions#100) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/924
* Wind conditions record, per-direction z0, Height Bands, measured numerics defaults by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/922
* feat(cht): meshed-but-unsolved exterior regions carrying surface films by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/896
* ci(node): build E3D.exe automatically; an idle node says so by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/925
* feat(node): the executable is E3D, and a node reports what it is doing about an update by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/926
* docs(campaign-experiments): lessons from running ground+warmstart on a shared Windows box by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/927
* Probe: load results past an empty newest segment; Case Run: warn when case not on disk by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/930
* blueCFD: probe per-user AppData installs by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/931
* A timeout the clocks call too slow is not climbed; one they call paused or rising is by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/929
* run: continue a stable unconverged rung instead of re-solving from 0 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/932
* fix(build-case): refuse a turned box that leaves the terrain; withdraw fixed-box-1008/of12-v3 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/934
* feat(node): every archived case ships a pedestrian-height wind sample by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/935
* Case Run: warn when case has not been written yet by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/933
* MRT: an EnergyPlus run period for event studies (Discussions#102) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/928
* fix(node): the stationarity stop works on Windows, a slow case is not killed at 24 h, cleanup is one rm by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/936
* fix(node): ask Syncthing to ship a finished archive, as run_case.sh does by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/937
* fix(node): the solve line names the case, phase, rung and iteration -- read off the log being written by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/938
* feat(mesh): recipe cyl-1008/of12-v5 -- a campaign mesh that passes checkMesh by construction by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/940
* feat(run): opt-in warm start of a direction from its converged neighbour -- off by default by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/939
* feat(node): Windows node diagnosis ships in E3D and runs after setup-sim-node by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/941
* feat(node): a case outlives its machine -- the next node continues on the master's mesh by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/946
* fix(cli): help keeps its layout on a terminal, grouped and coloured by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/943
* fix(node): a case never runs beside what an earlier run of it left; a stuck heartbeat abandons its solve by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/942
* fix(indoor): seed snappy in the room's air, and let Indoor Case pick its engine (Discussions#104) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/947
* feat(node): a full disk is the machine's fault -- room is checked before every lease, and a failed write gives the case back by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/950
* feat(node): default --cpus is 40% of the physical cores; a node without MPI is refused by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/948
* fix(cli): the node's live view redraws in place on Windows by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/949
* feat(node): the thermal campaign recipe -- surface temperatures from Radiance by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/951
* test(validation): wind-tunnel and exact-solution validation suite by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/953
* fix(umf): a campus build no longer drops entries into ModLogs by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/952
* Stormwater reads stitched multipolygons; smallest polygon wins in Stormwater and PALM by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/957
* fix(mrt): bind a custom Radiance material to its surface with an alias by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/955
* Land Cover Roughness: colour by land use or roughness, paved surfaces, draped zones, 13x faster; zGround from the terrain by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/954
* fix(outdoor): a box domain's terrain is its whole floor -- no air under the sheet by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/956
* feat(node): each direction's pedestrian field goes to the broker as it finishes by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/962
* feat(outdoor): zGround per inlet face, read from the meshed rim by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/959
* fix(outdoor): the cylinder's floor and top come from the terrain it contains by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/961
* Competitor-gap features: share pack, scheme compare, authority presets, tree canopies in MRT, wind climate, ML guardrails, remote run, site context, WBGT/SET*, indoor compliance, geometry repair, Agent Skill by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/960
* fix(cli): climate-index find answers when a station has no statistics by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/964
* fix(lbm): a refused FluidX3D.Core.dll no longer stops OpenLB (discussion #107) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/966
* feat(node): declare the canopy recipe only where the site build has a canopy source by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/965
* fix(windows): clear dev's 11 Windows-only test failures (#959/#960 and the merges between them) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/967
* test(templates): check in the Rhino template re-save and its Templates.Tests stage by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/968
* fix(indoor,outdoor+): Wall Temp °C, Initial Temp, terrain trimmed to domain (Discussions #106/#109/#110) — for 1.16.1 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/970
* Test infra: cap CPUs (EDDY3D_MAX_CPUS), re-arm the engine phase, fix the Release build's pdb race by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/971
* Release 1.16.0.827 (beta) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/969
* feat(node): send every part to the broker too, and continue from the broker's mesh by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/977
* Open discussions 2026-10-05: humidity units (#99), UMF preflight (#112), probes not in mesh (#111), indoor write schedule (#113) + reply drafts by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/978
* feat(node): run-sim-node --broker re-points a paired node; clear-node unpairs it by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/979
* build(outdoor-tests): reference MetaFOAM.Site directly by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/980
* fix(node): the supervisor applies --broker itself and never hands it to the child by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/981
* feat(node): no more Syncthing, and scripts/node-update builds dev and switches to it by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/982
* fix(node): the live view draws only glyphs a Windows console font has by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/984
* feat(site): the frontal area index per wind direction by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/985
* Fixes from the #978 full battery: PALM exit code, indoor age-of-air on x86, Jiang timeout, bash tests on Windows, terrain-zones aspect by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/983
* fix(comfort): MRT inputs decide their unit — Kelvin converted with a Warning, a mix refused (#963) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/986
* test(wind): the initial-condition fixture derives its iteration cap from the baseline by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/987
* feat(node): what did not reach the broker goes later, in bulk by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/988
* feat(node): backfill a finished case's pedestrian fields from its archives by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/989
* fix(node): the runner reads the progress file once more after the script exits by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/991
* docs: sync AGENTS.md with CLAUDE.md by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/992
* icons: ship the Eddy3D_QGIS glyph by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/993
* feat(library): PDF beside every exported figure, and the station map exported by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/994
* Season filter on Deconstruct Weather (#995); refuse geometry outside metres (#996) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/999
* ci(templates): point the template gallery at the newest version branch by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/998
* fix(packaging): publish the YAK package for rh8_27 again, not "any" by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1001
* Setup window: real pull progress, and Ready/done only when true by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1000
* City of London wind guideline: Harris & Deaves inlet, set-up preset, colour code (+ 4 fixes) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1005
* Site Report: plan, Rhino-free PDF report engine and a first climate-chapter component by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1006
* feat(noise): road-traffic noise maps after CNOSSOS-EU — a new 15 | Noise panel (prototype) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1003
* Repo hygiene: pinned downloads and images, central packages, Run-last guard, leaner agent instructions by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1004
* fix(lbm): a GPU rung runs the CUDA image whatever default the caller handed in by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1008
* feat(ml): warn when the Wind Predictor's field does not change with the wind direction by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1011
* validation(aij): AIJ UWE Cases A–E — OpenFOAM fixtures, tabulated inlet, ML surrogate scoring by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1009
* fix(lbm): the resolved runtime kind names the engine of the executable by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1012
* docs(triage): inputs that make ML, RANS and LBM pedestrian wind comparable by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1014
* fix(fluidx3d): ABL inlet evaluates the same shifted log law as OpenFOAM and OpenLB by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1013
* LBM run progress + leaf season, material runoff, shadow animation, wind-rose months, flowline recording by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1010
* Site Context: GlobalBuildingAtlas without DuckDB, refetch on press, sharp prisms; Site Report: climate-type design strategies by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/1007


**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.13.0.827...v1.18.0.827

### 1.17.0-beta.827 (October 7, 2026)

**What's Changed**

* feat(node): send every part to the broker too, and continue from the broker's mesh by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/977
* Open discussions 2026-10-05: humidity units (#99), UMF preflight (#112), probes not in mesh (#111), indoor write schedule (#113) + reply drafts by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/978
* feat(node): run-sim-node --broker re-points a paired node; clear-node unpairs it by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/979
* build(outdoor-tests): reference MetaFOAM.Site directly by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/980
* fix(node): the supervisor applies --broker itself and never hands it to the child by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/981
* feat(node): no more Syncthing, and scripts/node-update builds dev and switches to it by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/982
* fix(node): the live view draws only glyphs a Windows console font has by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/984
* feat(site): the frontal area index per wind direction by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/985
* Fixes from the #978 full battery: PALM exit code, indoor age-of-air on x86, Jiang timeout, bash tests on Windows, terrain-zones aspect by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/983
* fix(comfort): MRT inputs decide their unit — Kelvin converted with a Warning, a mix refused (#963) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/986
* test(wind): the initial-condition fixture derives its iteration cap from the baseline by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/987
* feat(node): what did not reach the broker goes later, in bulk by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/988
* feat(node): backfill a finished case's pedestrian fields from its archives by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/989
* fix(node): the runner reads the progress file once more after the script exits by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/991


**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.16.0-beta.827...v1.17.0-beta.827

### 1.16.0-beta.827 (October 4, 2026)

**What's Changed**

* feat(node): the thermal campaign recipe -- surface temperatures from Radiance by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/951
* test(validation): wind-tunnel and exact-solution validation suite by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/953
* fix(umf): a campus build no longer drops entries into ModLogs by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/952
* Stormwater reads stitched multipolygons; smallest polygon wins in Stormwater and PALM by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/957
* fix(mrt): bind a custom Radiance material to its surface with an alias by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/955
* Land Cover Roughness: colour by land use or roughness, paved surfaces, draped zones, 13x faster; zGround from the terrain by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/954
* fix(outdoor): a box domain's terrain is its whole floor -- no air under the sheet by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/956
* feat(node): each direction's pedestrian field goes to the broker as it finishes by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/962
* feat(outdoor): zGround per inlet face, read from the meshed rim by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/959
* fix(outdoor): the cylinder's floor and top come from the terrain it contains by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/961
* Competitor-gap features: share pack, scheme compare, authority presets, tree canopies in MRT, wind climate, ML guardrails, remote run, site context, WBGT/SET*, indoor compliance, geometry repair, Agent Skill by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/960
* fix(cli): climate-index find answers when a station has no statistics by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/964
* fix(lbm): a refused FluidX3D.Core.dll no longer stops OpenLB (discussion #107) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/966
* feat(node): declare the canopy recipe only where the site build has a canopy source by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/965
* fix(windows): clear dev's 11 Windows-only test failures (#959/#960 and the merges between them) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/967
* test(templates): check in the Rhino template re-save and its Templates.Tests stage by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/968
* fix(indoor,outdoor+): Wall Temp °C, Initial Temp, terrain trimmed to domain (Discussions #106/#109/#110) — for 1.16.1 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/970
* Test infra: cap CPUs (EDDY3D_MAX_CPUS), re-arm the engine phase, fix the Release build's pdb race by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/971


**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.15.0-beta.827...v1.16.0-beta.827

### 1.15.0-beta.827 (September 27, 2026)

**What's Changed**

* fix(cli): four silent-wrong-answer bugs in the wind-study pipeline by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/895
* fix(cli): decompose the mesh case, and stop silent wrong answers in eddy3d-cli by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/894
* feat(cli): cylindrical wind domain — one mesh for every direction by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/897
* fix(gui): fit the library browser to the monitor it opens on by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/898
* feat(cli): probe, report, OpenLB, and real failure diagnosis — plus a full GH-vs-CLI gap scan by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/899
* Fix three confirmed bugs from GitHub issue review by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/903
* Drop the monthly Umami event cap now that we're self-hosted by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/905
* Written-case preflight, foamToC selection tables, and a function-object catalogue by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/904
* feat(cli): every OpenFOAM setting the canvas exposes reaches eddy3d-cli by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/909
* eddy3d-cli: deployment commands for remote Linux/HPC targets (#902) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/906
* Read Results component, one restart-stitching rule, and an idle guard on Clean Case by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/907
* feat(outdoor): Wellington wind comfort, user-defined criteria, GEM on CFD path by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/901
* Measure #597's wind IC levers — they do not hold, so do not ship them by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/908
* perf(ml): Wind Predictor runs only the missing directions, bounds its width by memory, fixes the CoreML cache by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/916
* fix(gh): variable-parameter components reopen the documents they saved while FIXED (#914) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/918
* perf(wind): Brep Grid Points stops latticing the parent surface of a split face and fans out the curved-face evaluation (#915) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/917
* fix: auto-stop can fire for k-epsilon runs (#911); InstallLock probe builds under SDK 8 (#910) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/921
* feat(node): a simulation node that is one executable by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/920
* feat(esinti): add_component and build_graph report the solve's runtime messages by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/919
* Measure #597's wind IC levers at 2M cells with residual decay by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/912
* Indoor: transient buoyant solve, and say which solver a case runs (Discussions#100) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/924
* Wind conditions record, per-direction z0, Height Bands, measured numerics defaults by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/922
* feat(cht): meshed-but-unsolved exterior regions carrying surface films by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/896
* ci(node): build E3D.exe automatically; an idle node says so by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/925
* feat(node): the executable is E3D, and a node reports what it is doing about an update by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/926
* docs(campaign-experiments): lessons from running ground+warmstart on a shared Windows box by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/927
* Probe: load results past an empty newest segment; Case Run: warn when case not on disk by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/930
* blueCFD: probe per-user AppData installs by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/931
* A timeout the clocks call too slow is not climbed; one they call paused or rising is by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/929
* run: continue a stable unconverged rung instead of re-solving from 0 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/932
* fix(build-case): refuse a turned box that leaves the terrain; withdraw fixed-box-1008/of12-v3 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/934
* feat(node): every archived case ships a pedestrian-height wind sample by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/935
* Case Run: warn when case has not been written yet by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/933
* MRT: an EnergyPlus run period for event studies (Discussions#102) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/928
* fix(node): the stationarity stop works on Windows, a slow case is not killed at 24 h, cleanup is one rm by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/936
* fix(node): ask Syncthing to ship a finished archive, as run_case.sh does by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/937
* fix(node): the solve line names the case, phase, rung and iteration -- read off the log being written by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/938
* feat(mesh): recipe cyl-1008/of12-v5 -- a campaign mesh that passes checkMesh by construction by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/940
* feat(run): opt-in warm start of a direction from its converged neighbour -- off by default by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/939
* feat(node): Windows node diagnosis ships in E3D and runs after setup-sim-node by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/941
* feat(node): a case outlives its machine -- the next node continues on the master's mesh by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/946
* fix(cli): help keeps its layout on a terminal, grouped and coloured by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/943
* fix(node): a case never runs beside what an earlier run of it left; a stuck heartbeat abandons its solve by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/942
* fix(indoor): seed snappy in the room's air, and let Indoor Case pick its engine (Discussions#104) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/947
* feat(node): a full disk is the machine's fault -- room is checked before every lease, and a failed write gives the case back by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/950
* feat(node): default --cpus is 40% of the physical cores; a node without MPI is refused by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/948
* fix(cli): the node's live view redraws in place on Windows by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/949


**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.14.0-beta.827...v1.15.0-beta.827

### 1.14.0-beta.827 (September 7, 2026)

**What's Changed**

* fix(umf): Run All ordering, terrain coverage guard, solid-mesh audit, bounded logs by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/855
* fix(umf): refuse an uncovered terrain at WRITE time and keep the Domain Box on the canvas by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/856
* fix(umf): skip the terrain extraction pass when a terrain surface is supplied by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/858
* feat(umf): several terrain pieces with their own surface materials by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/859
* feat(setup): standalone Eddy3D Setup installer for Windows and macOS, built per release by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/857
* fix(umf): write the OF12 uniformValue dictionary instead of uniformValueCoeffs by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/860
* fix(templates): download templates through a host + TLS-stack ladder, and say why a download failed by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/861
* fix(umf): reachable residual controls and a 200-iteration floor for the hourly fluid solve by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/863
* feat(setup): plugin tabs in Eddy3D Setup, the OpenFOAM row split, a container-runtime row, grouped diagnostics by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/865
* feat(weather): bundled 60,868-file climate catalog and a map-backed Station picker by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/866
* feat(weather): interactive station map, Earth Anchor Point as default site, tile text that fits by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/867
* feat(wrf): ship the WRF panel to the public ribbon by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/864
* ci: run the PR workflows only against pre-release and release by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/868
* ui(library): larger map pane, tiles sized to their text, zoom kept across a dot click by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/869
* feat(weather): faint sea/land fill under the station map, and a colour-by switch by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/870
* fix(cht): residual NaN/divergence detection with real fixtures by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/871
* feat(umf): residual column parser, live residuals, and a reachable residualControl key set by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/872
* fix(umf): finish the residualControl key set in the CFDHAM templates, both copies by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/873
* ui(library): pole-safe projection, view kept on dot click, +25 % pane, zoom-out capped at a continent by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/874
* ui(library): Dataset and Period as separate columns in the climate picker by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/875
* ui(library): Period as numeric From / To columns in the climate picker by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/876
* build(installer): the Windows installer builds on a Mac by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/877
* feat(setup): live progress for the elevated installers and the Radiance image pull by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/878
* fix(installer): stage the Windows build under dist/, not /tmp by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/879
* build(installer): the Windows publish is one file — no symbols, no Embree natives beside the exe by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/880
* ci: on-demand Windows build of the standalone Setup exe, as an artifact by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/881
* ui(library): station, state and country as three columns in the climate picker by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/882
* fix(installer): keep the single-file app exe in dist/, and say which exe is which by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/883
* build(installer): a Windows Release build produces the single-file exe (and the installer) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/884
* build(installer): say in the Output window why a build produced no single-file exe by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/885
* release: attach the single-file Eddy3DSetup exe to every GitHub release by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/886
* ui(library): the ASHRAE zone as Zone | Thermal | Moisture columns by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/887
* ui(library): a faint halo around the selected station on the map by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/888
* fix(ml): Wind Predictor derives SDF and Bldg_height through the Dataset Curator's helper by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/890
* fix(setup): container runtime row names the installed engine, links Podman when none is by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/891
* fix(setup): UMF row subtitle no longer ends in the WSL route word by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/892
* feat(climate): psychrometric chart with Givoni strategy zones in the Climate files browser by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/893


**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.12.0.827...v1.14.0-beta.827

### 1.12.0.827 (September 2, 2026)

**What's Changed**

* perf(shadow): one sweep per study, a Result/Deconstruct split, and a mesh cache by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/817
* feat(setup): the setup window answers whether anything needs doing by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/818
* Indoor and outdoor validation: Zhang & Chen (2006) UFAD chamber, Jiang (2003) cross-ventilated cube by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/821
* Fix TestHeavyWarning going red on non-en-US dev boxes by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/823
* fix(gui): pin HeavyWarning count formatting to the invariant culture by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/822
* Add CHT (conjugate heat transfer) and HAM (heat-moisture) solvers by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/826
* fix(setup): tell Windows users to install a container runtime (#828) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/829
* CHT: write residuals per region, and stop probe NaNs crashing the field viewers by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/830
* Add Vertical Sky Component and Daily Light Integral by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/831
* Water-pond (simpleWater) validation against Syafii/Robitu papers + the veg-less UMF solve path it unblocked by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/833
* feat(esinti): Cordyceps-inspired MCP bridge upgrades + panel-driven lifecycle hardening by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/824
* fix(paraview): move the Open toggle last, with a layout migration by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/834
* Document: Water Surface writes a UMF grassModel the solver never implemented by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/832
* Water-body (pond) evapotranspiration — case-only route by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/820
* Consolidate dead code, fix culture bugs, add process capture & tests by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/825
* CHT: steady-state solve mode, and the ISO 10211 A.3 ten-region fixture by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/836
* CI: run build and template-branch checks on pull requests only by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/839
* Truncate Viewshed's rendered view cones against the context by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/838
* fix(gui): dispose canvas-owned menus so Rhino stops aborting by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/841
* Add a WRF front end that drives Eddy3D's CFD from the mesoscale by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/840
* Flex Legend: Openness/Visibility metrics and the Blue → Yellow view ramp by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/842
* Publish a WRF + WPS container image and wire it into the setup window by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/843
* Merge Sun/Shadow/Daylight + Post/Comfort ribbon panels, fix exposure bugs by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/844
* feat(esinti): busy-vs-dead bridge status, mid-solve guard, port data modifiers by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/845
* feat(palm): PALM-4U plugin — ribbon tab 14, full loop container-proven by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/846
* Seasonal wind comfort + animated stream lines in ParaView by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/847
* feat(palm): results reload across sessions and cache across recomputes by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/848
* fix(palm): dropdown labels must not contain commas by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/849
* Pond validation follow-up: the two remaining solve unlocks, the nightly's test fixes, and publication figures by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/837
* feat(openfoam): user refinement regions and function objects in every workflow by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/850
* feat(palm): PALM Case writes the whole case and renders the domain in Rhino by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/851
* fix(outdoor): Cull Ground Mesh derives its ray height from the buildings, reports what it did by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/852
* build(wrf): keep naturalearth.bin.gz in the main assembly — MSBuild read ".bin" as a culture on Windows by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/853
* LBM Case → Run → Probe for both LBM engines, null-outside probes, FluidX3D launch window auto-close by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/854


**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.10.0.827...v1.12.0.827

### 1.12.0.827 (September 2, 2026)

Stable release of the 1.12 line. Everything in 1.12.0-beta.827 below, plus:

**LBM (Lattice-Boltzmann wind)** — LBM Case → LBM Run → Probe for both LBM engines: the case is built once by the new **LBM Case** component (the Settings object wired into it picks OpenLB or FluidX3D), LBM Run only runs it, and probes outside the domain return null instead of a bogus value (#854). Documents saved with the old twelve-input LBM Run migrate on load; a Remark says which setup wires must move to an LBM Case. FluidX3D: the Run strip shows cells · spacing · steps before a run, Memory 0 means "detected from this machine's GPU", Clear also wipes source-tree results, Grid Spacing fixes the lattice, and the launch window closes itself when the solve ends.

**Case files** — every file Eddy3D writes for OpenFOAM now carries the Eddy3D banner, list-shaped time tables included, and reads back clean.

**Credits** — Ilker Karadag joins the author list (CITATION.cff, plugin metadata).

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.10.0.827...v1.12.0.827

### 1.12.0-beta.827 (September 2, 2026)

Pre-release. Tick *Include pre-releases* in the Rhino Package Manager to see it.

**PALM-4U** — PALM Case writes the whole case (static driver + `_p3d` namelists) and renders the domain in Rhino (#851). Cores lives on PALM Settings; left empty, the MPI rank count is picked automatically. PALM Run launches in a terminal (#849 and follow-ups).

**Outdoor (wind CFD)** — Pollutant dispersion: passive-scalar Pollutant Sources on the wind case (#807). One engine per study: the OpenFOAM engine (BlueCFD / WSL / Containerized) is chosen once, on Outdoor Case's new Engine input, and read from the study by Wind Run, Wind Scripts, Probe and Streamlines; documents saved with the old per-component Engine dropdowns migrate on load. snappyHexMesh custom refinement regions (#850); VizExport gets its own File Name input; STL Exporter's Mode is a dropdown. ParaView stream lines on by default, coloured by U and seeded from the building corridor.

**Comfort · Weather · Setup** — Annual PET (Simulation) on the UTCI pipeline. Download Weather shows the selected station in its banner. Install Engines rows re-probe after their install; the Water Surface image is tracked with real pull progress. The update prompt has a *What's New* button that opens this changelog.

**Ribbon** — Panels re-banded by workflow stage: Outdoor+ grouped by domain with a `01 | Pre` band; Sun / CHT / WRF / PALM re-banded; Parse Case Logs and CheckMesh moved to Post's monitor row.

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.11.0-beta.827...v1.12.0-beta.827

### 1.11.0-beta.827 (August 29, 2026)

Two components were folded into others and no longer exist under their old names: **FluidX3D Run** (use **LBM Run**, which now drives both LBM engines — pick a FluidX3D Run Settings to select the FluidX3D engine) and **Wind Legend** (use **Flex Legend**, which now also speaks Viewshed's Openness/Visibility metrics). Saved documents wired to either will show an unresolved component; everything else opens unchanged.

* **WRF mesoscale front end** — drive Eddy3D's CFD from a WRF/WPS run: WRF Map (Natural Earth base map, terrain probing), WRF Animate, WRF Probe and WRF Progress, one case-folder contract across all of them, plus a published WRF+WPS container image wired into Setup
* **CHT (conjugate heat transfer) and HAM (heat-and-moisture) solvers** — steady-state and transient conduction through building envelopes, pinned against the ISO 10211 A.3 ten-region benchmark and the HAMSTAD tutorials
* **Viewshed and View Target** — one merged BVH instead of two, parallelized ray casting, view cones rendered as real geometry and truncated against context; Flex Legend now speaks Viewshed's Openness/Visibility metrics on a fixed 0–1 ramp
* **Ribbon reorganized again**: Sun &middot; Shadow &middot; Daylight and Post &middot; Comfort panels each merge into one
* **UMF water surfaces** — ponds as a case region, with evapotranspiration
* **Esinti** — busy-vs-dead bridge, a mid-solve guard, port data modifiers, and a new component defaults to the machine's last-used agent
* **Validation**: Zhang & Chen (2006) UFAD chamber and Jiang (2003) cross-ventilated cube (Indoor + Outdoor), plus COSMO pond studies against Syafii and Robitu/Fleuriot
* **Radiance**: Vertical Sky Component and Daily Light Integral
* Streamlines now trace while a solve is still running
* EPW-driven wind rose on the wind compass
* Setup window reports whether anything actually needs doing before you open it, installs blueCFD elevated, and tells Windows users when they need a container runtime

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.10.0.827...v1.11.0-beta.827

### 1.10.0.827 (August 25, 2026)

No breaking changes — Grasshopper documents saved with `1.9.0.827` open unchanged.

**The ribbon is reorganised**: 19 panels become 13, one panel per workflow instead of one per stage. The five `Outdoor &middot; …` panels collapse into a single **02 | Outdoor**, and the two `MRT &middot; …` panels into **06 | MRT**. Saved documents are unaffected (Grasshopper finds components by GUID, not by panel), but where you click has moved.

* **Esinti** — a new assistant plugin on `00 | Setup`. Opens a Codex, Claude Code or Antigravity session against a generated workspace, reads the live canvas, and inserts a confirmed template or STL connection
* **Transient (URANS) wind runs** — pick `PIMPLE` on Run Settings for a time-marching solve, with Duration / Time Step / Max Courant / Averaging Window controls; read `UMean`/`pMean` downstream
* **Outdoor pollutant dispersion** — passive-scalar sources on the wind case, with species selection
* **Indoor mean age of air**, and the CO&#8322;/species case is now runnable, openable and clearable straight from the canvas
* **Study Report** — a CWE study report generator backed by a persisted study manifest (ASCE F5), with the report path autofilled from the study
* **Facade Cp export into the EnergyPlus AirflowNetwork**
* **EN ISO 7730 PMV and PPD**, pinned against the standard's published reference rows
* **Probe a parallel case in its decomposition** — no `reconstructPar` needed to read points out of a running or unreconstructed solve
* **Scalar Field Viewer**, beside the renamed **Vector Field Viewer** (formerly Wind Field Viewer — same component and GUID, so existing documents keep working)
* Setup panel now shows the engine diagnostics it already computed, detects the native OpenLB solver, and can build it locally (installing MSYS2 via winget when missing)
* Fixed: the indoor fan did nothing, the Heat Source wrote watts where it asked for K/s, emitter sources were ignored, and a source zone smaller than the background cell was silently dropped
* Fixed: Cp used the dynamic head where `pInf` is the free-stream static pressure
* Fixed: indoor and UMF cases could not be meshed on a comma-decimal locale
* Fixed: containers are isolated from Podman networking, which could abort a valid run before OpenFOAM started; the CUDA image now covers every GPU generation, not just Ada
* ~1.4x faster FluidX3D solves, plus batched wind comfort, a PET batch API and a tiled DDS transpose

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.9.0.827...v1.10.0.827

### 1.9.0.827 (August 20, 2026)

No breaking changes — Grasshopper documents saved with `1.8.0.827` open unchanged.

* **Surface runoff / Stormwater plugin** — design storms, DEM rasterization with breaklines, and ponding/velocity/hazard maps on graded terrain
* **OpenLB native (container-free) runtime** — the GPU/CPU LBM wind engine now installs and runs directly on Windows, no Docker/Podman required; the container path remains available
* **EPW-driven Sun &middot; Shadow panel** — Sun Hours, Shadow, and Solar Irradiation now sample sub-hourly straight from the weather file, plus daylight factor and annual sDA/ASE/UDI
* **Future climate morphing** — morph an EPW to a projected future climate scenario
* **UTCI output carries the annual comfort field as one item** (Deconstruct UTCI), and ML wind prediction now connects through to annual UTCI via the VAF component
* **Wind CFD point probing under MPI** — 96.6 s &rarr; 1.9 s on a 6k-point grid
* Inline dropdowns for wind comfort and VAF settings; Deconstruct Wind gains an inline legend
* Land-cover fetch no longer silently returns empty results from a region-limited Overpass mirror

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.8.0.827...v1.9.0.827

### 1.8.0.827 (August 16, 2026)

No breaking changes — Grasshopper documents saved with `1.7.0.827` open unchanged.

* **Trees as porous media in the LBM engine** — crowns become HLBM porous cells driven by a physical Cd&middot;LAD, so vegetation slows wind without blocking it
* **Vegetation library** — 30 tree types (5 archetypes + 25 urban species) carrying crown-average LAD and foliage Cd; one trees object now feeds both the OpenFOAM and LBM engines
* **Inflow direction jitter and a perturbed-inflow UQ ensemble**, with a per-point speed *Spread* output flagging wake regions where results are inflow-sensitive
* **Native Apple silicon LBM solver** — the container image is now multi-arch, ending emulation on M-series Macs; thread count is pinned to the container's real CPU allotment, with a warning when the VM is starved
* **Davenport roughness dropdown** on the ABL component — eight canonical z<sub>0</sub> classes from open sea to city core
* **Named dropdowns** replacing raw numeric selectors across CO<sub>2</sub> standards, facade zones, terrain categories, occupant activity, UTCI legend metric, and tree density
* **MRT fix** — View Factors and MRT Run now solve one scene regardless of upstream tree branching; previously they split into per-branch solves that never saw each other's geometry
* **ParaView pedestrian layer follows the terrain** instead of a flat plane

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.7.0.827...v1.8.0.827

### 1.7.0.827 (August 13, 2026)

First stable release since `1.4.1.827`, superseding the never-promoted `1.5.0`/`1.6.0` beta line.

* **LBM/OpenLB container engine** — GPU-accelerated wind solves via Docker/podman, with automatic CPU fallback
* **Indoor species + buoyant thermal** — CO<sub>2</sub> as a transported species, breathing manikin, IAQ against 7 standards, and the two-node comfort models
* **Staged MRT components** with Embree occlusion (2.7–6× faster)
* **ASCE CWE Prestandard** checks
* **Wind Predictor ML** with CoreML acceleration on Apple silicon
* **Wind & comfort visualization** — Wind Legend, speed-coloured streamlines, and class-coloured comfort meshes with colourblind-safe palettes

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.4.1.827...v1.7.0.827

### 1.6.0-beta.827 (August 7, 2026)

* Legend mode for actual UTCI/PET values by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/749


**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.5.0-beta.827...v1.6.0-beta.827

### 1.5.0-beta.827 (August 7, 2026)

* Urban radiance validation tests + SolarCal shortwave dMRT fix (discussion #91) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/747
* New *Settle Data* component (Outdoor) by @kastnerp


**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.4.1.827...v1.5.0-beta.827

### 1.4.1.827 (August 5, 2026)

* Release 1.4.0.827 (stable) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/742
* perf(mrt): build the Sun Hours BVH in parallel by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/743
* fix(mrt): Sun Hours stalls when Rhino's ThreadPool is busy by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/744
* fix(package): stop shipping Rhino's System.Resources.Extensions (Grasshopper fails to open) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/745


**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.4.0.827...v1.4.1.827

### 1.4.0.827 (August 4, 2026)

First stable release since 1.1.0.827 &mdash; includes everything from the 1.2.0, 1.2.1 and 1.3.0 betas below.

**MRT / Comfort**

* Sun Hours: a new interactive direct-sun preview by shadow ray casting &mdash; annual studies in about a second, accelerated by a SIMD BVH. A preview tool; use the MRT/UTCI path for defensible numbers.
* Deconstruct Weather now outputs hourly Solar Elevation and Solar Azimuth, ready to wire into Sun Hours.
* MRT results become first-class Result objects with per-orientation solving, a Radiance quality preset (Draft to Reference) and sensor-chunk parallelism; fixes five silent bugs in the previous chain.
* The MRT run log narrates real steps with sizes and timings, and the run's progress bar tracks the Radiance stage instead of freezing.
* MRT projects without a name get a friendly auto-generated folder, shared with the wind case in the same document.
* A new dataset curator turns a solved MRT field into an ML-ready dataset.
* EnergyPlus surface-temperature runs move from 9.4.0 to 26.1.0.
* Fixed: the containerised Radiance chain failed before tracing anything (a shell syntax error).

**Engines / Outdoor+**

* Podman is now a drop-in alternative to Docker for every container engine.
* Simulation Mesh Settings are verifiable instead of silently inert.
* ParaView state files open across platforms (path-separator conversion).

### 1.3.0-beta.827 (July 28, 2026)

Beta channel. Tick *Include pre-releases* in the Rhino Package Manager to install.

* Every component now draws from the shared v4 icon set (106 glyphs; the last 12 components got theirs).
* The Docker availability probe no longer times out on a busy machine (3 s to 10 s), which had made healthy setups read as "no Docker".


### 1.2.1-beta.827 (July 25, 2026)

Beta channel. Tick *Include pre-releases* in the Rhino Package Manager to install.

**Outdoor+ / urbanMicroclimateFoam**

* Fixed a solver crash (SIGFPE) on mapped patches &mdash; the coupled boundary no longer selects the `patchToPatch` nearest engine.
* Extruded-region mapped patches now keep `isExtrudedRegion` through `changeDictionary`.
* Stale result-time directories from an earlier run no longer poison the next solve; the cleanup now also covers the blueCFD meshing path.
* Building material selection no longer reaches the case as a raw dropdown index.
* Interactive run windows close on the shared countdown instead of waiting for a keypress.
* Docker and WSL now use the Eddy3D urbanMicroclimateFoam fork with the mapper fix, on a rebuilt multi-architecture image; blueCFD is pinned to the matching solver build.

**Engines and robustness**

* Selecting Docker while Docker Desktop is stopped now warns instead of failing later as a missing-file error.
* WSL interactive commands are escaped so Windows Terminal no longer splits them at semicolons.
* The ParaView component opens multi-region (Outdoor+) cases.

**Updates and templates**

* Update notifications follow your installed channel: beta users are offered newer betas, stable users are never offered a beta.
* Shipped templates are now gated against stale component parameter layouts, fixing canvases that raised errors such as `Input parameter index [5] too high for Component Probe`.

Changes since `v1.2.0-beta.827`: [compare on GitHub](https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.2.0-beta.827...v1.2.1-beta.827){ aria-label="Compare version 1.2.0-beta.827 to 1.2.1-beta.827 on GitHub" }

### 1.2.0-beta.827 (July 24, 2026)

Beta channel. Superseded by `1.2.1-beta.827`.

Changes since `v1.1.0.827`: [compare on GitHub](https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.1.0.827...v1.2.0-beta.827){ aria-label="Compare version 1.1.0.827 to 1.2.0-beta.827 on GitHub" }

### 1.1.0.827 (July 15, 2026)

* Release 1.0.7.827 (beta) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/647
* Fix Docker --cpus cap starving parallel wind runs on one core by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/658
* Fix blueCFD run scripts failing at the auto-close timeout by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/659
* MRT perf, indoor engine fixes, WSL Server-2022 guard, arm64 Radiance image by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/660
* Scan #2 fixes: WSL drive letters, UMF MPI/CPU caps, MRT robustness, widget dedupe by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/661
* MRT Settings: high-fidelity defaults + Engine Timeout input by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/662
* Probing without Grasshopper: per-setup post-process scripts + missing-dict guard by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/663
* chore: remove orphaned FluidX3D icons by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/664
* Dial-staged nNonOrthogonalCorrectors: drop pressure passes once stable by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/665
* perf: bounded-pass nearest-neighbour selection in Interpolate UMag + CI regression tests by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/667
* Plateau auto-stop: 1000-iteration floor, 300 window, deeper-baseline metric by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/668
* Silence vtkPolyhedron non-manifold warning wall in generated ParaView scripts by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/669
* ParaView component: right-click version selector with Auto default by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/670
* refactor: dedupe macOS Docker paths, Util dead-code sweep, shared solve/subdomain helpers by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/671
* Fix veg-stage log filenames (BlueCFD serial) + terrain WSL hardcoded distro by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/672
* Mesh-aware CPU counts: 50k cells/core + pre-mesh estimator + domain-model docs by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/674


**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.0.9.827...v1.1.0.827

### 1.0.9.827 (July 14, 2026)

* Add CI-runnable PET regression test guarding the Syst() hot path by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/654
* OutdoorCase: overhaul the viewport domain preview by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/655
* Merge PET.Tests and UTCI tests into Comfort.Tests by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/656
* OutdoorCase preview: tree visibility, speed-scaled inflow columns, thicker refinement cage by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/657

**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.0.8.827...v1.0.9.827

### 1.0.8.827 (July 13, 2026)

* 1.0.4.827 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/620
* CI: auto-create the Eddy3D-Templates version branch on release/pre-release by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/621
* ⚡ Bolt: cache preview DisplayMaterials in Check Geometry (fewer per-frame allocations) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/622
* test: pin DisplayMaterial caching in Check Geometry preview (PR #622) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/623
* ⚡ Bolt: RTree-index nearest-sample coloring in Wind Field Viewer by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/624
* test: pin Wind Field Viewer nearest-sample heatmap coloring (PR #624) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/625
* TemplateSync.Cli: parse library ids from source; warn on template drift before release by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/626
* Retarget OutdoorPlus to plain net8.0 by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/627
* test: pin CreateMesh face-selection overload behavior by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/635
* ⚡ Bolt: resolve GH_Structure face branches once in CreateMesh by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/634
* Vegetation Properties: show only kc / l / rsMin by default; advanced coefficients behind right-click (#600) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/630
* Probe: select the result time to probe — latest (default), a specific time, or all (#124) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/631
* Finish native age-of-air: limitMag guard, probe/ParaView field wiring (#217, #211) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/632
* Auto-stop the solver when residuals plateau (#598) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/629
* Comfort Hours: seasonal/period binning and %-hours-in-comfort-band (#185) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/633
* Warn when Outdoor Case gets a direction-less Boundary Conditions value (discussion #86) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/637
* Warn when blueCFD-Core is installed in a path with spaces by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/639
* ⚡ Bolt: bulk-append combined buildings mesh in Check Geometry by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/638
* ⚡ Bolt: bulk-marshal mesh in RhinoMeshToSTLMesh by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/636
* CI tests, one-click release cut, RELEASE_TOKEN wiring, session-start hook by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/640
* Track Outdoor and Indoor usage in Umami, not just Outdoor+ by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/641
* ⚡ Bolt: inline sample selection in ComfortBinning (drop yield iterator) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/642
* Add oracle-based regression guard for ComfortBinning selection (post #642) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/643
* Repo hygiene: remove stale AGENT_SUMMARY.md + weekly artifact cleanup by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/645
* CI: consolidate release workflows (github + yak pairs) by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/646
* Probe: move Run to the last input, after Time by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/648
* ABL z0 rewire (#628), engine warning at selection time, mac auto-close fix by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/649
* Install Engine: report every engine's status, not just the selected one by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/650
* Install Engine: include Radiance/EnergyPlus/FluidX3D in the status report by @kastnerp in https://github.com/Eddy3D-Dev/Eddy3D/pull/651


**Full Changelog**: https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.0.4.827...v1.0.8.827

### 1.0.7-beta.827 (July 13, 2026)
Pre-release — install by ticking *Include pre-releases* in the Rhino Package Manager.

- **Added:**
    - Anonymous usage analytics now cover all three modules (Outdoor, Outdoor+, Indoor) — see the [analytics disclosure](https://docs.eddy3d.com/#anonymous-usage-analytics) for what is and isn't collected.

- **Improved:**
    - Check Geometry preview performance (cached display materials, bulk mesh marshalling).
    - Internal: tests now run in CI on every change; one-click channel-switched release pipeline.

Changes since `v1.0.6-beta.827`: [compare on GitHub](https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.0.6-beta.827...v1.0.7-beta.827){ aria-label="Compare version 1.0.6-beta.827 to 1.0.7-beta.827 on GitHub" }

### 1.0.6-beta.827 (July 12, 2026)
Pre-release — install by ticking *Include pre-releases* in the Rhino Package Manager.

- **Added:**
    - **blueCFD install-path check:** if blueCFD-Core 2024 is installed in a folder with spaces in the name (e.g. `C:\Program Files\...`), Eddy3D now warns everywhere the engine is used — the Install Engines component flags it directly in its callout (`BlueCFD ⚠ spaces in path`), in its status log, and on the Run components. Spaces break the OpenFOAM toolchain, so the UMF solver could never be built; previously this failed silently with "UMF Solver: Not Found". Install to a path like `C:\blueCFD-Core\2024` instead.

- **Improved:**
    - Check Geometry preview: display materials are cached per status color and mesh buffers are bulk-marshalled — smoother canvas on large models.

Changes since `v1.0.5-beta.827`: [compare on GitHub](https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.0.5-beta.827...v1.0.6-beta.827){ aria-label="Compare version 1.0.5-beta.827 to 1.0.6-beta.827 on GitHub" }

### 1.0.4.827 (July 7, 2026)
- **Fixed:**
    - **Outdoor / WSL:** After a simulation on a machine without the Windows symbolic-link privilege (no admin rights / Developer Mode), the mesh link `constant/polyMesh` was unreadable from Windows — Explorer showed "The file cannot be accessed by the system" and ParaView reported the case "contains no meshes". Direction cases now provision the mesh as an NTFS directory junction (works without any privilege), and the Open In ParaView component repairs existing broken cases automatically.
    - Headless-safe BlueCFD environment setup and distro-aware WSL engine installation (Install Engines no longer assumes a hardcoded WSL distribution).
    - BlueCFD/UMF build environment on newer Windows 11 builds.
- **Improved:**
    - Faster terrain vertex projection (batched into a single interop call).
    - Cached wind-comfort threshold tables to cut per-probe allocations, plus string/allocation optimizations across UTCI/PET, thermal comfort, and WSL command generation.
    - Progress dialogs: tooltips, word wrap, interactive hand cursor, and larger clickable areas for toggles and dropdowns.

Distributed via Yak: https://yak.rhino3d.com/packages/Eddy3D
Changes since `v1.0.2.827`: [compare on GitHub](https://github.com/Eddy3D-Dev/Eddy3D/compare/v1.0.2.827...v1.0.4.827){ aria-label="Compare version 1.0.2.827 to 1.0.4.827 on GitHub" }

### 1.0.2.827 (July 4, 2026)
First unified stable release of Eddy3D.

The previously separate plugins — wind (Outdoor), microclimate (Outdoor+ / urbanMicroclimateFoam), Indoor, MRT (Radiance/UTCI), and FluidX3D — are merged into a single **Eddy3D** package, available cross-platform on **Windows and macOS** (Rhino 8.27).

**Install:** via the Rhino Package Manager — run `PackageManager` in Rhino and search for **Eddy3D**. The standalone `UMCF` package has been retired.

- **Improved:**
    - Show both OpenFOAM 12 and UMF install/reinstall toggles simultaneously in WSL mode.
    - Fetch and display accurate publish dates in the Yak version update prompt dialog.
    - Clean up custom Label UI intercept hacks to restore native GH component messages.

- **Fixed:**
    - WSL OpenFOAM 12 repository URL (HTTPS to HTTP downgrade issue).
    - WSL bash grouping bug that falsely reported success on failed OpenFOAM installs.
    - UI logic bug in OpenFOAM 12 installation detection.
    - Generated Docker/shell scripts (e.g. `run_docker.sh`) shipped with Windows (CRLF) line endings, causing `bad interpreter: /bin/bash^M` on macOS. Scripts are now written with LF line endings.
    - The Select Template component now loads examples from the correct `Eddy3D-Templates` repository.

Distributed via Yak: https://yak.rhino3d.com/packages/Eddy3D
Changes since `v0.7.1-beta.827`: [compare on GitHub](https://github.com/Eddy3D-Dev/Eddy3D/compare/v0.7.1-beta.827...dev){ aria-label="Compare version 0.7.1-beta.827 to the unified release on GitHub" }

### 0.7.0-beta.827 (March 24, 2026)
- **Added:**
    - Template Sync CLI tooling for synchronizing templates.
    - Async loading feedback while component templates are downloading.

- **Improved:**
    - Simulation progress dialogs with elapsed time, numeric percentages, copy-log support, keyboard shortcuts, confirmations, accessibility updates, and better theme support.
    - Performance across Sky View Factor, NVAnalysis, OpenFOAM probe/log parsing, Radiance parsing and file writing, wind processing, CSV generation, and UTCI/PET calculations.
    - Hover feedback for Grasshopper component buttons and the Live Residuals empty state.

- **Fixed:**
    - Command injection in the `Probe` component.
    - Cylindrical domain handling when geometry is not located at `Z=0`.
    - General bug fixes, cleanup, and internal robustness updates.
    - **Tested:**
    - Added test coverage for `JsonHelper`, `Deg2Rad`, and UTCI legacy regression baselines.

Changes since `v0.6.2.821`: [compare on GitHub](https://github.com/Eddy3D-Dev/Eddy3D/compare/v0.6.2.821...v0.7.0-beta.827){ aria-label="Compare version 0.6.2.821 to 0.7.0-beta.827 on GitHub" }

### 0.6.2.821 (February 11, 2026)
- **Fixed:**
    - Docker logs
    - General fixes

### 0.6.1.821 (February 10, 2026)
- **Added:**
    - Cross-platform Docker execution support for OpenFOAM workflows.
    - A Live Residuals component and icon for improved simulation monitoring.
    - Installer/build automation updates, including a PowerShell-based installer build script.

- **Improved:**
    - Path and working-directory handling across Windows and macOS.
    - OpenFOAM run command generation and case portability behavior.
    - Template, run settings, and simulation component robustness.

- **Fixed:**
    - ParaView pipeline loading behavior on macOS.
    - Installer version propagation and build metadata consistency.
    - Multiple edge cases in wind/radiation execution paths and related tests.

Changes since `v0.5.8.815`: [compare on GitHub](https://github.com/Eddy3D-Dev/Eddy3D/compare/v0.5.8.815...dev){ aria-label="Compare version 0.5.8.815 to dev on GitHub" }

### 0.5.8.815 (February 4, 2026)
- **Added:**
    - GNU GPL v3 license.
    - EPW downloader for streamlined weather file handling.
    - OpenFOAM log parsing and status reporting utilities.

- **Improved:**
    - Centralized UI strings using `GH_Strings` for consistency and easier localization.
    - Updated simulation component robustness and input handling.

### 0.5.7.815 (January 29, 2026)
- **Improved:**
    - Renamed "Templates" component to "Select Template" for better clarity.
    - Enabled left-click interaction for the "Select Template" component to trigger the selection menu directly.
    - Updated the component button text to "Select Template".

- **Fixed:**
    - Resolved build issues and dependency conflicts in `EddyLib`.
    - Optimized the plugin's loading process by making `.ghlink` dynamic and removing redundant AppData copies.

### 0.5.6.815 (January 27, 2026)
- **Added:**
    - New utility to delete `processor*` folders from cases to save disk space.

- **Improved:**
    - Replaced `pause` with `timeout` in batch files for a smoother user experience.
    - Refined `9_ML_basic` and `9_ML_FormFlux` templates.
    - General code cleanup and removal of unused utilities.

- **Fixed:**
    - Resolved a bug in the `Wind Factors` component where the "No interpolation" option incorrectly reverted to wind direction 0.
    - Fixed a "Solution exception: Input parameter index [-1] too low" error in the `Wind Simulation` component.
    - `Dataset Curator` component now correctly handles complex geometry without requiring bounding box simplification.

### 0.5.5.815 (January 23, 2026)
- **Improved:**
    - Dataset Curator component can handle complex urban geometries more accurate and quick, now.

### 0.5.4.815 (January 15, 2026)
- **Improved:**
    - Some of the batch files are renamed for better clarity.

### 0.5.3.815 (January 15, 2026)
- **Added:**
    - Ability to change number of cores for both meshing and simulation without grasshopper dependency over update_cores.bat file.
    - Ability to run the simulation with all available cores without grasshopper dependency over use_all_cores.bat file.
    - Ability to run the cases in any directory then they have created for the first time. There is no hardcoded paths, anymore.

- **Improved:**
    - Several improvements including better handling of batch files, and more straightforward machine learning workflow.
    - All the batch files are being stored in the case folder for more clear case folder organization.
    - The template component and the probe component is improved.
    - The 9_ML_Basic template is redesigned.

### 0.5.1.815 (January 14, 2026)
- **Added:**
    - Ability to specify custom installation paths for simulation engines (Radiance, EnergyPlus, BlueCFD).

- **Fixed:**
    - Fixed Log Parser button behavior and added explicit 'Run' toggle.
    - Resolved Radiance pathing issues for more robust installation detection.
    - Fixed various OpenFOAM simulation crashes and boundary condition errors.
    - Restored functionality for multi-region simulations including vegetation (LAD).

### 0.5.0.815 (January 12, 2026)
- **Added:**
    - New indoor test cases and examples; Install Engines icon.

- **Improved:**
    - Templates updated; Outdoor Comfort tests and Indoor setup restored.
    - Consistent naming and general refactoring.

- **Fixed:**
    - Installer now uses user profile paths; fixed path formatting in TwoPhaseDDS.

### 0.4.17.815 (December 27, 2025)
- **Added:**
    - A new visualiser interface at [Eddy3D Visualizer](https://eddy3d-dev.github.io/Eddy3D-Visualizer/)

- **Improved:**
    - Better output handling for more reliable exports and processing for DatasetCurator component.
    - Introduces a 'Run' boolean parameter to BrepGridPoints component to control execution and sets output to idle when not running. Updates DatasetCuratorCMP to check bounding boxes using only XY coordinates, improving handling of stacked geometries.

### 0.4.16.815 (December 19, 2025)
- **Added:**
    - DatasetReaderCMP component to read processed CSV datasets into Grasshopper
    - Supports all spatial features and simulated wind speed
    - New resources, icons, and Python post-processing scripts
    - Mesh settings updated to support nCellsBetweenLevels
    - Project + resource files updated to include new components and assets

- **Improved:**
    - DatasetCuratorCMP now supports multiple wind directions
    - Added CSV / batch / script generation workflows
    - Improved output handling for more reliable exports and processing

### 0.4.15.14 (December 13, 2025)
- **Added:**
    - New template files added.

- **Improved:**
    - Cylindrical computational domain is enhanced.

### 0.4.15.13 (November 9, 2025)
- **Added:**
    - DatasetCurator component creates datasets ready to use by Fourier Neural Operator models. Please check the 3_SimpleWindAnalysisCylDomain_ML template file to quick start.

- **Improved:**
    - Most of the template files renewed.

### 0.4.15.12 (November 6, 2025)
- **Added:**
    - Brep to Grid Points component for fast generation of probe points from building Breps (has spacing option to better define the distances between probe points).
    - \_AccBuildingMax input on Mesh Settings component to control the maximum target cell size over/around buildings for local mesh refinement.

- **Improved:**
    - 3_SimpleWindAnalysis template wired to use Brep2points for sensors and passes \_buildingsMax to meshing by @karadagi.

### 0.4.15.11 (October 19, 2025)
- **Added:**
    - Additional inputs for finer control of cylindrical domain by @karadagi.

### 0.4.15.10 (October 4, 2025)
- **Improved:**
    - Stability of cylindrical domain by @karadagi.

### 0.4.15.8 (September 14, 2025)
- **Added:**
    - [issue #35](https://github.com/orgs/Eddy3D-Dev/discussions/35){ aria-label="View issue #35 on GitHub" }

- **Fixed:**
    - [issue #39](https://github.com/orgs/Eddy3D-Dev/discussions/39){ aria-label="View issue #39 on GitHub" }

### 0.4.15.7 (September 12, 2025)
- **Fixed:**
    - CellSize component in wrong tab
    - IndoorDomain not respecting CPUs input

### 0.4.15.6 (August 18, 2025)
- Refactored and cleaned up code for function object handling in the indoor domain, including removal of obsolete and commented-out code.
- Updated scalar transport configuration generation in ControlDict to use a new helper method.
- Standardized solver settings for AoA and Covid19 in FvSolutionDict.
- Fixed property naming in ViralEmitter.
- Updated parameter descriptions in CO2Emitter_Component and ViralEmitter_Component.
- Updated Grasshopper template metadata and viewport settings.
- **Fixed:**
    - [discussion comment #1](https://github.com/orgs/Eddy3D-Dev/discussions/31#discussioncomment-14137270){ aria-label="View discussion comment #1 for issue #31 on GitHub" }

### 0.4.15.5 (August 13, 2025)
- Refactor cell size component and improve Weibull comfort logic
- Refactored the Cell Size Grasshopper component for clarity, improved input validation, and updated parameter descriptions.
- Enhanced the wind comfort Weibull metric logic to handle edge cases, filter invalid data, and robustly select comfort thresholds.
- Updated Eddy version to 0.4.15.5, increased CPUs in test settings, and made minor template and Grasshopper document adjustments.
- **Fixed:**
    - [discussion comment #1](https://github.com/orgs/Eddy3D-Dev/discussions/2#discussioncomment-13782927){ aria-label="View discussion comment #1 for issue #2 on GitHub" }.

### 0.4.15.3 (Mar 27, 2025)
- Fixed [bug](https://github.com/orgs/Eddy3D-Dev/discussions/14#discussioncomment-12647741){ aria-label="View bug discussion for 3_SimpleWindAnalysis on GitHub" } in: `3_SimpleWindAnalysis.ghx` Template. Thank you `@YanivHatiel`

### 0.4.15.2 (Mar 10, 2025)
- **Fixed:**
    - `5_PressureOnBuildingFacade.ghx` Template

### 0.4.15.1 (Jan 28, 2025)
- **Fixed:**
    - Indoor probing issue

### 0.4.15.0 (Jan 21, 2025)
- **Fixed:**
    - ***In Rhino 8.9 McNeel introduced a breaking change, see [the discussion on curve extension methods](https://discourse.mcneel.com/t/rhino-8-9-update-behavior-of-curve-extension-methods-changed/192560/5).*** If you upgraded to Rhino 8.9 already, below are links to downgrade to various versions Rhino 8.8:
    - [Download Rhino 8.8.24170.13001](https://files.mcneel.com/dujour/exe/20240618/rhino_en-us_8.8.24170.13001.exe)
    - [Download Rhino 8.8.24163.12481](https://files.mcneel.com/dujour/exe/20240611/rhino_en-us_8.8.24163.12481.exe)

### 0.4.8.0 (Mar 4, 2024)
- **Fixed:**
    - [Wind Factor Component version 4.2 is throwing error in Annual wind study template](https://github.com/EnvironmentalSystemsLab/Eddy3D-Public/issues/9)

### 0.4.2.1 (Jan 21, 2024)
- Recompiled for Rhino 7, due to Rhino 8 introducing breaking changes in the UI, see below.

### 0.4.2.0 (Dec 23, 2023)
- **Added:**
    - custom boundary conditions per individual wind direction.
    - Added alpha/experimental Rhino 8 compatibility. R8 introduces breaking changes, see [issue #9 on GitHub](https://github.com/EnvironmentalSystemsLab/Eddy3D-Public/issues/9){ aria-label="View issue #9 regarding Rhino 8 breaking changes on GitHub" }.

### 0.4.1.4 (Nov 23, 2023)
- Fixed issue with "covid19" function object for the indoor module.

### 0.4.1.1 (Apr 29, 2022)
- New installer to fix BlueCFD 2017 [issue](https://github.com/EnvironmentalSystemsLab/Eddy3D-Public/issues/1){ aria-label="View issue #1 regarding BlueCFD 2017 on GitHub" } with Indoor module.

### 0.4.1.0 (Apr 17, 2022)
- Updated both outdoor and indoor module to [BlueCFD 2020](https://github.com/blueCFD/Core/releases/download/blueCFD-Core-2020-1/blueCFD-Core-2020-1-win64-setup.exe).
- Updated MRT calculation, still experimental.

### 0.4.0.10 (Apr 6, 2022)
- Update to [BlueCFD 2020](https://github.com/blueCFD/Core/releases/download/blueCFD-Core-2020-1/blueCFD-Core-2020-1-win64-setup.exe).
- Indoor Module
- Updated MRT calculation.
- Improved numerical robustness by [Tobias Holzmann](https://holzmann-cfd.com/).

### 0.3.8.0 (Feb 17, 2021)
- Age of air in simulation domain can be evaluated.
- Simulation of trees modeled as porous media is supported.
- MRT component was updated with the TwoPhase method, see [the publication on predicting space usage by multi-objective assessment](https://www.researchgate.net/publication/346039200_Predicting_space_usage_by_multi-objective_assessment_of_outdoor_thermal_comfort_around_a_university_campus).
- General stability has been improved.
- Culling of probing points outside of domain is now robust.

**Known issues**

- Probing on decomposed cases doesn't work for now (need to reconstruct first).
- The latest release of Eddy3D (v0.3.8.0) currently *only* works with **Rhino 6**. McNeel made changes to the SDK in **Rhino 7** which renders the box-shaped simulation domain incompatible with v0.3.8.0. Fixed on beta branch.

### 0.3.6.3 (June 28, 2020)
- Fix for problem with cp probing.
- Added switch for potentialFoam initialization and mesh renumbering.
- Added Lawson, Davenport, and NEN8100 pedestrian comfort indices.

### 0.3.5 (November 27, 2019)
- Fix for change in latest Rhino release.
- Probing component automatically refreshes after probing has finished.

### 0.3.0 (July 16, 2019)
- **Added:**
    - cellPoint interpolation instead of cellPointFace
    - Fix: WindFactors, MRT, UTCI running
    - Fix: Many bug fixes
    - Paraview/Residual component now select from executable of
      choice
    - Template engine implemented

### 0.2.3 (April 11, 2019)
- Fix: turbulentEpsilon was 0 if the ABL BC was in use

### 0.2.2 (April 7, 2019)
- Fix: Both Box and Cylinder are converging properly when terrain is in use
- Fix: Alwas load the residuals for the first wind direction instead of wind direction "0" if the selection is empty
- Fix: locationInMesh works with Terrain for BoxDomain
- Change: fvSchemes according to SimScale
- Change: New mesh settings
- Change: Slip BC for all symmetry patches instead of symmetry
- Fix: Domain has correct size if TerrainMesh is being used
- Fix: Perim .stls were written in snappyHexMeshDict if TerrainMesh was connected
- **Added:**
    - Option to adapt dimensions of box domains
    - Fix: Erroneous case decomposition with BlueCFD
    - Change: Renamed output of settings components
    - div(U) batch files

### 0.2.1 (March 25, 2019)
- New component: ParaView can now be opened from the canvas
- Fixes:
- The ParaView are now called as their respective wind directions which helps to distinguish them if more than one if opened in ParaView

### 0.1.0 (March 21, 2019)
- First release
