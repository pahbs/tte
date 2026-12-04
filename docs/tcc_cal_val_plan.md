# Tree canopy cover (TCC) calibration and validation for the TTE map: draft plan

Draft, 2026-12-03. For discussion.

Two activities, kept independent so the validation stays honest. The VHR reference is never used
for calibration.

| | Calibration | Validation |
|---|---|---|
| Question | How do we turn a TCC product into the TCC the TTE classes expect? | How good is the (calibrated) TCC, and the TTE classes made from it? |
| Reference | Airborne lidar (G-LiHT, LVIS, NEON, Canadian and Nordic ALS) | Photo-interpreted VHR (WV-2/3, QuickBird, GeoEye-1), plus lidar where it overlaps |
| Output | A calibration model per TCC source (`lib/tte_tcc_sources.py` option) | Accuracy by stratum: TCC error, zone/class agreement, with confidence intervals |
| Where | `calibration/` | `validation/` |

## 0. Decisions to make first

1. **What TCC means.** The TTE map needs one definition, and every reference has to match it.
   The candidates:
   - Hansen: canopy closure of vegetation taller than 5 m.
   - Lidar: fraction of the area taller than 1.37 m or 2 m.
   - Meta CHM: share of ~1 m pixels taller than 2 m.

   Photo-interpreters can't see height. They will count shrubs as trees unless the protocol
   gives them a rule, for example "crown with a visible shadow longer than X". **Decided
   (nominal): TCC = vertical projection of crowns of trees taller than 2 m.** The lidar
   calibration also keeps 1.37 m and 5 m cut-offs as variants, to show how sensitive the results
   are. For reviewers, a 2 m tree casts a shadow 2 / tan(sun elevation) long: 4.3 m at 25°,
   2.9 m at 35°, 2.4 m at 40°. The app can draw a 2 m shadow-length scale bar on each chip, along
   the sun azimuth taken from the chip metadata.
2. **The unit being validated.** One 30 m pixel of the TTE map, on the map's own grid (north polar
   LAEA, 30 m, GEE asset origin). See section 2.
3. **Target year(s).** Circa 2010 (the published map) and circa 2020 (the new inputs). The
   reference data span roughly 2003 to 2025, so every reference record keeps its date and the
   gap to the map year.
4. **Licensing of VHR chips.** This needs checking before the app design. Vantor imagery through
   CSDA is licensed to US-government-funded users, so chips can't go out to an open crowd. The
   licence may still allow reviewers who are authorized CSDA users, or derived products such as
   point labels and TCC values. This decides who can review and where chips can be hosted.

## 1. Calibration with lidar

**Reference sources**

| Source | Where / when | Notes |
|---|---|---|
| G-LiHT | Alaska 2014, 2018 | Already used in GEE (`gliht_2018_tree_fcover`) |
| LVIS | ABoVE 2017, 2019 | Already used in GEE (`lvis2_30m_above2017_retge_1p37m`, n >= 12 returns) |
| NEON AOP | AK sites BONA, DEJU, HEAL, TOOL (yearly to biennial) | Discrete-return point clouds and CHM |
| Canadian ALS | NFIS / provincial (NWT, Yukon, QC, ON, ...) | Access to be checked |
| Nordic national ALS | Norway, Sweden, Finland (open, nationwide) | Gives Eurasian calibration; Russia has none |
| ICESat-2 ATL08 | Circumpolar, along-track | Sparse, but the only one over Siberia; a check or a weak calibration |

**Steps**

1. **Lidar TCC on the map grid.** For each 30 m map pixel, take the share of the area (from the CHM)
   or of first returns above the height threshold, at several thresholds. Keep the return count and
   date for QC; GEE kept LVIS pixels only where n >= 12.
2. **Pair with each TCC source** for the nearest year, after removing disturbance between the two
   dates (Hansen lossyear, fire perimeters).
3. **Fit the calibration.** Options:
   - quantile/CDF matching;
   - beta or zero-inflated beta regression;
   - a model with covariates such as region, sun angle of the source composite, or landform.

   Weight the 0-30 % range, because the TTE zone breaks are at 5 and 30 %.
4. **Cross-validate by site/region** (leave one lidar campaign out), so the model doesn't just learn
   Alaska.
5. **Report the effect on TTE classes**, not only on TCC: re-run `tte_map.py` with the calibrated
   TCC on the lidar tiles and compare the classes with those from lidar TCC.

## 2. Validation reference from VHR

### 2.1 Where the VHR imagery is (step 1 of your list)

- Search Earthdata CMR (provider CSDA) with `csda_summaries/lib/multistac.py`:
  - L1B only: WV02, WV03, GE01, QB02 and IKONOS, both MSI and Pan (pan-sharpening needs both).
    IKONOS covers circa 2000-2008;
  - region: the TTE domain (`tte_tiles.gpkg`, 4,809 1-degree tiles) plus a buffer.
- Keep the acquisition geometry: date, sun elevation and azimuth, off-nadir, satellite azimuth,
  cloud cover and GSD.
- Summarize per TTE tile × year × month × sensor, before and after quality filters (first guess):
  - June-August (leaf-on, no snow);
  - sun elevation >= 25°;
  - off-nadir <= 25°;
  - cloud <= 20 %.

  Reuse the archive density code (`lib/archive_density.py`) for the maps.
- Outputs: a footprint index (GeoParquet), a tile summary and a coverage map. These define where
  validation is possible and which part of the TTE domain it can speak for.

### 2.2 Sample design (step 2)

- **The box.** 90 m × 90 m = 3 × 3 map pixels, snapped to the TTE map grid rather than to UTM:
  - Each box has a centre pixel and a ring of 8 pixels. VHR geolocation error (about 3-10 m, more
    off-nadir in relief) would otherwise blur a single-pixel comparison.
  - Validate both the centre pixel and the 3 × 3 mean.
  - The boxes stay north polar LAEA polygons, with UTM coordinates stored for display.
- **The points.** A 9 × 9 grid in each box (10 m spacing, 5 m inset), with 1 m circles:
  - That is 9 points per 30 m pixel, so each pixel gets its own estimate.
  - 81 points give a standard error of about 3 % TCC at 10 % cover.
  - Points have IDs `<box_id>_<row><col>`, linked to their box.
  - If you prefer 10 × 10 in 100 m, the box no longer lines up with 30 m pixels.
- **Labels per point:** tree crown, shrub/low veg, shadow, ground/other, water, can't tell.
  Shadow and can't-tell stay separate rather than counting as "not tree", so shadow handling can be
  checked later.
- **Strata.** Use something that doesn't depend on any one product, so the same sample can validate
  Hansen, Meta, ABoVE and calibrated TCC alike:
  - region: AK, W Canada, E Canada, Fennoscandia, W Siberia, C Siberia, E Siberia, Chukotka;
  - a TCC bin from the median of the products: 0, 1-5, 6-15, 16-30, 31-50, > 50;
  - optionally, TTE domain in or out (a buffer zone).

  Sample at random inside each stratum, only where a quality-filtered image exists. Store each
  box's inclusion probability so estimates are design-based (Stehman; Olofsson et al. 2014).
- **Size.** About 50 boxes per stratum cell. With 8 regions × 6 bins that is ~2,400 boxes and
  ~190,000 point labels. Plan for a pilot first (section 4).
- **Image choice.** Pick the image closest to the map year that passes the filters, including the
  off-nadir limit in 2.3. Keep a second image for a subset of boxes to measure the effect of date and view geometry.

### 2.3 Chips (part of step 2)

- **Imagery is L1B from Earthdata CMR, orthorectified chip by chip with ASP `mapproject`**
  (decided). L1B is in sensor geometry, so chips must be map-projected to line up with the 30 m
  pixels. No full scene is orthorectified; only the chip window is:
  - Download the L1B scene (NTF/TIF with its XML and RPCs, rational polynomial coefficients).
    Pan and MSI go through the same steps.
  - Run `mapproject --t_srs <local UTM> --t_projwin <box + margin> --tr 0.5 (pan) / 2 (MSI)
    <DEM> <scene> <scene.xml> chip.tif`. The DEM is Copernicus GLO-30 or ArcticDEM. Restricting
    to the window makes each chip a seconds-long job.
  - Existing examples to reuse:
    - `pahbs/evhr`: `mapproject_catid_list.sh` (wv_correct and dg_mosaic per strip, then
      `mapproject` on a DEM) and `dg_stereo.sh` (orthoimages per scene);
    - the EVHR toolkit container (`evhr_4.0.x.sif`, `evhrToaCLV.py`), which makes
      orthorectified TOA reflectance and is used in `nasa-nccs-hpda/above-shrubs`
      (`notebooks/workflow_vhr_chm_change_candidates.ipynb`). It works from the NGA archive on
      ADAPT, so it may need adapting to CMR downloads; the bare `mapproject` call does not.
  - `wv_correct` (WV-1/2 pan artifacts) matters for stereo but probably not for photo-
    interpretation. Test it in the pilot.
  - **Where it runs: MAAP DPS** (decided). Add ASP to the algorithm environment (conda
    `stereo-pipeline` from the nasa-ames-stereo-pipeline channel). The job downloads the L1B
    scene from CMR/CSDA, cuts and orthorectifies the chips, and writes them to the MAAP bucket.
- **Residual geolocation error** after ortho comes from RPC bias (a few metres for WV/GE) and DEM
  error, made larger by off-nadir viewing. QC for it:
  - Measure each chip's shift against Sentinel-2/Landsat and record it.
  - Keep an off-nadir limit (≤ 25-30°), which also limits crown lean and occlusion.
  - The earlier "relief × tan(off-nadir)" filter isn't needed after ortho, so hilly terrain is
    no longer under-sampled.
- Pan-sharpen: pan 0.3-0.6 m plus MSI.
- Cut each chip to the box plus a 60 m margin for context.
- Write each chip as a COG (cloud-optimized GeoTIFF), with a true-colour and a NIR false-colour
  rendering; NIR helps tell crown from shadow.
- Each chip record holds the scene ID, collection and catalog, sensor, acquisition time, sun and
  view angles, GSD, the DEM and ASP version used, and the measured shift against a reference (Sentinel-2 or Landsat) for geolocation QC.
- In the app, reviewers can flag "box looks misplaced" (for example, a lake edge offset from the
  30 m pixel outlines). Analysis reports results for all chips and for chips with a small measured
  shift only.
- Chips go in a MAAP bucket, not in git, because of licence and size.

### 2.4 Reviewer app (steps 3 and 6)

What it needs to do:
- Show one box at a time: the chip, the 3 × 3 pixel outlines and the point grid.
- Take one keypress per point; arrow keys move between points.
- Let the reviewer flag the box: cloud, snow, haze, misregistration, too dark, phenology.
- Record the reviewer's confidence and the time spent.
- Assign boxes so each one gets at least 2 reviewers (3 for a subset), mixed with "gold" boxes:
  - lidar overlap boxes, and boxes labelled by you;
  - these give training and a running reviewer score.
- Include a short training module with worked examples: shrub vs tree, shadow, sparse larch.

Build options, for discussion:
- **Static page + hosted DB:** Leaflet/OpenLayers, chips served by TiTiler on MAAP, with Supabase,
  Firestore or similar.
- **Claude artifact with shared storage:** quick to pilot, knows who is viewing.
- **Existing platforms:** Collect Earth Online, which does plot/point photo-interpretation already;
  check whether it can use our chips.

Machine reviewer: a crown/CHM model from VHR (for example `vhr-cnn-chm`) labels the same points, as
an extra rater and to flag disagreements.

### 2.5 Storage and open release (steps 4 and 5)

| Table | Key fields |
|---|---|
| `boxes` (GeoJSON/GeoParquet, in repo) | box_id, geometry (LAEA), centre pixel col/row, stratum, inclusion probability, chip_ids |
| `points` (in repo) | point_id, box_id, row, col, pixel (centre/ring) |
| `chips` (in repo; imagery in bucket) | chip_id, box_id, scene_id, catalog, collection, sensor, datetime, sun_elev/az, off_nadir, sat_az, gsd, level, dem, shift_m, href |
| `reviews` (DB; snapshots exported to repo) | review_id, box_id, chip_id, reviewer_id, app_version, started/finished, box flags, confidence |
| `labels` (DB; snapshots exported to repo) | review_id, point_id, label |
| `reviewers` (DB, private) | reviewer_id, affiliation, training score (public exports use pseudonymous IDs) |

Release versioned snapshots, for example on Zenodo, with point labels and derived TCC, and the image
IDs but not the chips.

## 3. Analysis

- **Per box:** reference TCC per pixel and for the 3 × 3 box = tree points / (all points − can't
  tell), with its spread among reviewers.
- **Per product:** these error measures, design-weighted by stratum and region:
  - bias, MAE and RMSE of TCC;
  - agreement on the TTE zones (sparse/open/closed);
  - agreement on the full classes, which needs abruptness, so only the 3 × 3 box can stand in.
- **Error vs acquisition geometry:** sun elevation, off-nadir and time gap. This is the QC that the
  image metadata is there for.
- **Lidar boxes:** compare VHR interpretation with lidar to quantify interpreter bias, for example
  over-calling shrubs.

## 4. Phases

1. **Footprint analysis (2.1):** CMR search over the domain, with the summary and coverage map.
2. **Pilot:**
   - ~60 boxes in 3 regions with lidar (AK G-LiHT/LVIS, a Nordic ALS site, and one Siberian site
     without lidar);
   - 3 internal reviewers;
   - measure time per box, inter-rater agreement, and agreement with lidar;
   - then fix the protocol, box size and labels.
3. **Calibration (1),** in parallel, on the lidar sites.
4. **Full sample and reviewer campaign,** then the analysis and release.

## Open questions

- Earlier work to build on:
  - the 433 QuickBird validation points (`users/paulmontesano/arc/vcf_validation_points_433_with_zone`, 5 m buffers);
  - the Eurasia plots;
  - the LVIS/GLiHT sampling in `gee/mod_forest_structure.js` (`do_tcc_sampling`).

  Which of these can be reused or re-checked?
- Who are the reviewers? This depends on the licence (section 0.4).

## Decided

- 2026-12-03: TCC means crown cover of trees taller than 2 m (nominal).
- 2026-12-03: imagery is L1B from Earthdata CMR, orthorectified chip by chip with ASP
  `mapproject` on a DEM (section 2.3). There is no full-scene ortho processing.
- 2026-12-03: chips are made on MAAP DPS, with ASP in the algorithm environment.
- 2026-12-03: the validation box is 90 m × 90 m (3 × 3 pixels), snapped to the TTE map grid.
- 2026-12-03: the VHR reference is for validation only and is never used to calibrate.
  Calibration uses lidar alone.
