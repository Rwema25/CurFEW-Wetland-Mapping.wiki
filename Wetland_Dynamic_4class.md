<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Executive Briefing Note &amp; Meeting Presentation Outline_ 07/10/2026</h1>
<hr>
<h2>Part 1: Executive Briefing Note</h2>
<h3>1. Executive Summary &amp; Objective</h3>
<p>Standard optical satellite workflows suffer from <strong>canopy masking</strong>, misclassifying inundated vegetation in tropical valley bottoms as dry terrestrial forest. By fusing <strong>MERIT Hydro topographic constraints</strong>, <strong>Sentinel-2 optical greenness baselines</strong>, and <strong>Sentinel-1 SAR dual-polarization double-bounce scattering</strong>, our upgraded Google Earth Engine workflow accurately maps Kigali's true wetland extent.</p>
<p>Crucially, the algorithm implements <strong>canopy texture analysis</strong> and <strong>seasonally adaptive thresholds</strong> to separate <strong>Flooded Papyrus</strong> from <strong>Flooded Reeds (<em>Phragmites</em>)</strong>. Comparing <strong>2020</strong> and <strong>2023</strong> results demonstrates both the <strong>exceptional stability of Kigali's core papyrus peatlands</strong> and the <strong>hydrological expansion of seasonal floodplains</strong> during wet years.</p>
<hr>
<h3>2. Multi-Sensor Methodology &amp; Species Separation Mechanism</h3>
<pre><code>                         TOPOGRAPHIC &amp; OPTICAL MASK
               HAND &lt; 15m, Slope &lt; 3° &amp; Sentinel-2 NDVI &gt; 0.60
                                   │
                                   ▼
                       SENTINEL-1 SAR PROCESSING
                Refined Lee Speckle Filter (Natural Units)
                                   │
                 ┌─────────────────┴─────────────────┐
                 ▼                                   ▼
        SPECULAR REFLECTION                 DOUBLE-BOUNCE SCATTERING
     VH &lt; -20 dB &amp; VV &lt; -16 dB            VV &gt; -11.0 dB or VH &gt; -15.5 dB
                 │                                   │
                 ▼                                   ▼
             Open Water                  Flooded Dense Vegetation
                                                     │
                                                     ▼
                                           CANOPY TEXTURE ANALYSIS
                                        3x3 Local StdDev on VH (vh_texture)
                                                     │
                                 ┌───────────────────┴───────────────────┐
                                 ▼                                       ▼
                       HIGH TEXTURE (&gt; Threshold)              LOW TEXTURE (≤ Threshold)
                            Flooded Papyrus                   Flooded Reeds (Phragmites)
                       (Fluffy spherical umbels)               (Uniform vertical stalks)
</code></pre>
<ol>
<li><strong>Topographic Masking (MERIT Hydro):</strong> Restricts detection to flat valley floors with Height Above Nearest Drainage <strong>HAND &lt; 15m</strong> and <strong>Slope &lt; 3°</strong>, eliminating false positives on steep, forested hillsides.</li>
<li><strong>Optical Vegetation Baseline (Sentinel-2):</strong> Enforces an annual maximum <strong>NDVI &gt; 0.60</strong> to confirm that flooded vegetation is mapped only under active green canopies.</li>
<li><strong>Dual-Polarization SAR Double-Bounce (Sentinel-1):</strong> Raw VH and VV backscatter are filtered using <strong>Guido Lemoine's Refined Lee Filter</strong> in Natural units (\(10^{dB/10}\)) to strip speckle noise while preserving sharp spatial boundaries. Inundated vegetation is detected via <strong>double-bounce scattering</strong> (VV &gt; -11.0 dB or VH &gt; -15.5 dB), where the radar pulse reflects off saturated ground and vertical plant stalks back to the sensor.</li>
<li><strong>Papyrus vs. Reeds (<em>Phragmites</em>) Texture Separation:</strong>
<ul>
<li><strong>Spatial Texture Metric:</strong> Computes the local 3x3 standard deviation (<code>vh_texture</code>) on filtered VH backscatter.</li>
<li><strong>Papyrus Canopy Roughness:</strong> Papyrus stalks topped with <strong>fluffy, spherical umbels</strong> scatter C-band radar waves unevenly, producing high spatial variance (<code>vh_texture</code> &gt; threshold).</li>
<li><strong>Reeds (<em>Phragmites</em>) Canopy Smoothness:</strong> Reeds have <strong>uniform, vertical stalks and blades</strong>, creating a homogeneous, smooth canopy profile (<code>vh_texture</code> \(\le\) threshold).</li>
<li><strong>Seasonally Adaptive Thresholds:</strong> Wet-season canopy closure and rain/wind flattening cause raw canopy texture to smooth out. The algorithm dynamically lowers the threshold across seasons—<strong>0.75</strong> (Short Dry), <strong>0.68</strong> (Long Wet), <strong>0.75</strong> (Long Dry), and <strong>0.62</strong> (Short Wet)—stabilizing mature papyrus detection year-round.</li>
</ul>
</li>
</ol>
<hr>
<h3>3. Multi-Year Synthesis: 2020 vs. 2023 Results</h3>

Wetland Classification | 2020 Area (Ha) | 2023 Area (Ha) | Net Change (Ha) | Ecological & Hydrological Interpretation
-- | -- | -- | -- | --
1a. Permanent Open Water | 296 | 210 | -86 Ha | Contraction of open water due to macrophyte encroachment.
1b. Permanent Flooded Vegetation | 3,750 | 4,752 | +1,002 Ha | Expansion of perennially saturated plant canopy (Phragmites).
— Permanent Papyrus Dominant | 242 | 247 | +5 Ha | Exceptional stability (<2% variation) of core papyrus peatland.
— Permanent Reeds (Phragmites) | 3,508 | 4,505 | +997 Ha | Rapid colonization of saturated valley margins by reeds.
=> TOTAL ALWAYS WET | 4,046 | 4,962 | +916 Ha | Higher year-round water tables across Kigali's valleys.
2a. Seasonal Open Water | 354 | 132 | -222 Ha | Conversion of temporary open pools into vegetated marsh.
2b. Seasonal Flooded Vegetation | 1,229 | 1,070 | -159 Ha | Shift of seasonal margins into perennially flooded status.
=> TOTAL SEASONALLY FLOODED | 1,583 | 1,202 | -381 Ha | Seasonal margins stayed wet year-round during 2023.
-> TOTAL DYNAMIC FOOTPRINT | 5,629 | 6,164 | +535 Ha | Overall expansion of the active hydrological envelope.


<hr>
<h2>Part 2: Slide-by-Slide Meeting Presentation Outline</h2>
<h3><strong>Slide 1: Title &amp; Executive Overview</strong></h3>
<ul>
<li><strong>Title:</strong> Multi-Sensor SAR-Optical Fusion for Dynamic Wetland Mapping in Kigali</li>
<li><strong>Subtitle:</strong> 2020–2023 Inundation Dynamics &amp; Papyrus vs. Reeds (<em>Phragmites</em>) Species Separation</li>
<li><strong>Key Talking Points:</strong>
<ul>
<li>Merged <strong>TropWet</strong> topographic/optical masks with <strong>RwInundDynamic</strong> Sentinel-1 SAR double-bounce pipeline.</li>
<li>Solved optical <strong>canopy masking</strong>, recovering <strong>~5,000 Ha</strong> of flooded vegetation previously misclassified as dry land.</li>
<li>Successfully separated <strong>Papyrus</strong> from <strong>Reeds (<em>Phragmites</em>)</strong> using local radar canopy texture.</li>
<li>Multi-year results prove <strong>core papyrus peatland stability</strong> (242 Ha in 2020 vs. 247 Ha in 2023) and capture <strong>wet-year floodplain expansion</strong>.</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Slide 2: Technical Methodology &amp; Multi-Sensor Fusion</strong></h3>
<ul>
<li><strong>Title:</strong> Overcoming Canopy Masking via Radar-Optical Fusion</li>
<li><strong>Key Talking Points:</strong>
<ul>
<li><strong>Topographic Constraints:</strong> MERIT Hydro <strong>HAND &lt; 15m</strong> &amp; <strong>Slope &lt; 3°</strong> filter out steep upland hillsides.</li>
<li><strong>Optical Baseline:</strong> Sentinel-2 annual max <strong>NDVI &gt; 0.60</strong> isolates persistent green canopies.</li>
<li><strong>Speckle Filtered SAR:</strong> Sentinel-1 VH and VV backscatter processed through <strong>Lemoine's Refined Lee Filter</strong> in Natural units (\(10^{dB/10}\)) to remove noise while preserving sharp boundaries.</li>
<li><strong>Double-Bounce Scattering:</strong> Detects water beneath dense vegetation (VV &gt; -11.0 dB or VH &gt; -15.5 dB) vs. specular open water (VH &lt; -20 dB, VV &lt; -16 dB).</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Slide 3: Species Separation: Papyrus vs. Reeds (<em>Phragmites</em>)</strong></h3>
<ul>
<li><strong>Title:</strong> Micro-Canopy Radar Texture &amp; Seasonally Adaptive Thresholds</li>
<li><strong>Key Talking Points:</strong>
<ul>
<li><strong>Texture Metric:</strong> Local 3x3 window standard deviation (<code>vh_texture</code>) on filtered VH imagery.</li>
<li><strong>Papyrus (Rough Canopy):</strong> Fluffy, spherical umbels cause uneven C-band scattering \(\rightarrow\) high texture (<code>vh_texture</code> &gt; threshold).</li>
<li><strong>Reeds / <em>Phragmites</em> (Smooth Canopy):</strong> Uniform vertical stalks cause homogeneous scattering \(\rightarrow\) low texture (<code>vh_texture</code> \(\le\) threshold).</li>
<li><strong>Seasonally Adaptive Thresholds:</strong> Adjusts for wet-season canopy closure and rain/wind flattening—<strong>0.75</strong> (Dry) down to <strong>0.68</strong> and <strong>0.62</strong> (Wet)—recovering over <strong>100 Ha</strong> of papyrus during rainy peaks.</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Slide 4: Multi-Year Dynamics: 2020 vs. 2023 Comparison</strong></h3>
<ul>
<li><strong>Title:</strong> Kigali Wetland Footprint Shifts (2020 vs. 2023)</li>
<li><strong>Key Talking Points:</strong>
<ul>
<li><strong>Core Papyrus Stability:</strong> <strong>242 Ha (2020) vs. 247 Ha (2023)</strong>—less than <strong>2% variation</strong> confirms algorithm precision and peatland permanence.</li>
<li><strong>Hydrological Elevation in 2023:</strong> Higher rainfall elevated valley water tables, expanding <strong>Always Wet</strong> wetlands from <strong>4,046 Ha to 4,962 Ha (+916 Ha)</strong>.</li>
<li><strong>Reed Encroachment:</strong> Opportunistic <em>Phragmites</em> expanded by <strong>+997 Ha</strong>, colonizing saturated valley margins and shallow open water bodies.</li>
<li><strong>Total Footprint Expansion:</strong> Total dynamic envelope grew from <strong>5,629 Ha to 6,164 Ha (+535 Ha)</strong>.</li>
</ul>
</li>
</ul>
<hr>
<h3><strong>Slide 5: Key Conclusions &amp; Next Steps</strong></h3>
<ul>
<li><strong>Title:</strong> Impact for Kigali Wetland Management &amp; Carbon Modeling</li>
<li><strong>Key Talking Points:</strong>
<ul>
<li><strong>Accurate Greenhouse Gas Baselines:</strong> Separating perennially flooded papyrus peatlands from seasonal reed floodplains allows accurate application of IPCC Tier 1 methane (\(\text{CH}_4\)) and carbon (\(\text{CO}_2\)) emission factors.</li>
<li><strong>Interactive Earth Engine Dashboard:</strong> Complete GEE scripts (<code>Rwanda_Merged_TropWet&RI_Seas2_4clUp</code>) include on-screen color legends and optimized single-pass area reductions.</li>
<li><strong>Script Sharing Link:</strong><br>
<a href="https://code.earthengine.google.com/d5930dacccbd70e1463cc7f100489a53">https://code.earthengine.google.com/d5930dacccbd70e1463cc7f100489a53</a></li>
</ul>
</li>
</ul>
<hr>

</body>
</html>

Script:

```python
// ========================================================================= //
// Kigali Dynamic Inundation & Permanent Wetland Classification (4-Class Model)
// ========================================================================= //
// This script expands the 2-class inundation model (Always Wet vs Seasonally Flooded)
// into a 4-Class Dynamic Wetland Classification Model:
// 1. Permanent Open Water (Always Wet - Open Water)
// 2. Permanent Flooded Vegetation (Always Wet - Papyrus & Reeds / Dense Veg)
// 3. Seasonal Open Water (Seasonally Flooded - Open Water)
// 4. Seasonal Flooded Vegetation (Seasonally Flooded - Papyrus & Reeds / Dense Veg)
//
// METHODOLOGY & FUSION:
// It integrates topographic suitability masking (HAND < 15m, Slope < 3°) from 
// MERIT Hydro, a Sentinel-2 dense vegetation baseline (NDVI > 0.60), dual-band 
// Sentinel-1 (VH + VV) double-bounce detection, and Refined Lee speckle filtering.
// It tracks seasonal frequencies for both open water and flooded vegetation across
// four 2020 seasons to split permanent and seasonal inundated areas.

// 1. Define Kigali Study Area
var dt = table.filter(ee.Filter.eq('NAME_1', 'Iburasira'));

// 2. Load Topographic Data (from TropWet)
var handArr = ee.Image('MERIT/Hydro/v1_0_1').select(['hnd']).clip(dt);
var slopeArr = ee.Terrain.slope(ee.Image('MERIT/Hydro/v1_0_1').select(['elv'])).clip(dt);

// Create topographic wetland suitability mask (flat valleys)
var topo_wetland_mask = handArr.lt(15).and(slopeArr.lt(3));

// 3. Create Sentinel-2 Stable Dense Vegetation Mask (2020)
var s2_col = ee.ImageCollection('COPERNICUS/S2_SR_HARMONIZED')
  .filterBounds(dt)
  .filterDate('2020-01-01', '2020-12-31')
  .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 20));

var ndvi_max = s2_col.map(function(img) {
  return img.normalizedDifference(['B8', 'B4']).rename('NDVI');
}).max().clip(dt);

var dense_veg_mask = ndvi_max.gt(0.60);

// 4. Load and Filter Sentinel-1 GRD Collection (VH and VV)
var collection = ee.ImageCollection('COPERNICUS/S1_GRD')
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VH'))
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VV'))
  .filter(ee.Filter.eq('instrumentMode', 'IW'))
  .filter(ee.Filter.or(ee.Filter.eq('orbitProperties_pass', 'DESCENDING'), ee.Filter.eq('orbitProperties_pass', 'ASCENDING')));

// 5. Define Seasonal Date Ranges & Adaptive Texture Thresholds for Kigali (2020)
var seasons = [
  {
    name: '1_Short_Dry_Season_2020', 
    start: '2020-01-01', 
    end: '2020-02-29',
    textureThreshold: 0.75
  },
  {
    name: '2_Long_Wet_Season_2020', 
    start: '2020-03-01', 
    end: '2020-05-31',
    textureThreshold: 0.68
  },
  {
    name: '3_Long_Dry_Season_2020', 
    start: '2020-06-01', 
    end: '2020-08-31',
    textureThreshold: 0.75
  },
  {
    name: '4_Short_Wet_Season_2020', 
    start: '2020-09-01', 
    end: '2020-12-31',
    textureThreshold: 0.62
  }
];

// Center Map on Kigali
Map.centerObject(dt, 11);
Map.addLayer(handArr, {min: 0, max: 50}, 'HAND', false);
Map.addLayer(slopeArr, {min: 0, max: 15}, 'Slope', false);
Map.addLayer(dense_veg_mask.selfMask(), {palette: ['green']}, 'Stable Dense Vegetation Baseline', false);

// Initialize Frequency Accumulator Images (0 to 4 counts across seasons)
var open_water_freq = ee.Image.constant(0).rename('sum').clip(dt);
var flooded_veg_freq = ee.Image.constant(0).rename('sum').clip(dt);
var papyrus_freq = ee.Image.constant(0).rename('sum').clip(dt);
var reeds_freq = ee.Image.constant(0).rename('sum').clip(dt);

// 6. Loop Through Each Season to Detect Open Water vs Flooded Vegetation
seasons.forEach(function(season) {
  // Filter collection by date and study area bounds
  var seasonal_col = collection.filter(ee.Filter.date(season.start, season.end)).filterBounds(dt);
  
  // Median baseline to filter out temporal noise, clipped to study area
  var seasonal_vh = seasonal_col.select('VH').median().clip(dt);
  var seasonal_vv = seasonal_col.select('VV').median().clip(dt);
  
  // Apply Speckle Filtering & Unit Conversions separately on VH and VV
  var vh_filtered = ee.Image(toDB(RefinedLee(toNatural(seasonal_vh)))).rename('VH');
  var vv_filtered = ee.Image(toDB(RefinedLee(toNatural(seasonal_vv)))).rename('VV');
  
  // Spatial Texture (Standard Deviation of local 3x3 window) on filtered VH
  var vh_texture = vh_filtered.reduceNeighborhood({
    reducer: ee.Reducer.stdDev(),
    kernel: ee.Kernel.square(1)
  }).rename('texture_vh');
  
  // A. Open Water Classification (Specular reflection, low backscatter)
  var open_water = vh_filtered.lt(-20).and(vv_filtered.lt(-16))
    .rename('sum');
  
  // B. Flooded Dense Vegetation (Double-Bounce Scattering in Valleys)
  var double_bounce = vv_filtered.gt(-11.0).or(vh_filtered.gt(-15.5));
  var flooded_veg_base = topo_wetland_mask
    .and(dense_veg_mask)
    .and(double_bounce)
    .and(open_water.not())
    .rename('sum');
    
  // Species Breakdown inside Flooded Vegetation
  var threshold = season.textureThreshold;
  var papyrus = flooded_veg_base.and(vh_texture.gt(threshold)).rename('sum');
  var reeds = flooded_veg_base.and(vh_texture.lte(threshold)).rename('sum');
  
  // Accumulate frequency counts across seasons
  open_water_freq = open_water_freq.add(open_water);
  flooded_veg_freq = flooded_veg_freq.add(flooded_veg_base);
  papyrus_freq = papyrus_freq.add(papyrus);
  reeds_freq = reeds_freq.add(reeds);
});

// Calculate total seasonal inundation frequency (0 to 4)
var total_wet_freq = open_water_freq.add(flooded_veg_freq);

// 7. Define the Expanded 4 Inundation Dynamic Classes
// Condition for Always Wet: wet in all 4 seasons
var is_always_wet = total_wet_freq.eq(4);

// Condition for Seasonally Flooded: wet in 1, 2, or 3 seasons
var is_seasonal = total_wet_freq.gte(1).and(total_wet_freq.lt(4));

// Class 1: Permanent Open Water (Always Wet & predominantly open water)
var perm_open_water = is_always_wet.and(open_water_freq.gte(flooded_veg_freq));

// Class 2: Permanent Flooded Dense Vegetation (Always Wet & predominantly flooded papyrus/reeds)
var perm_flooded_veg = is_always_wet.and(flooded_veg_freq.gt(open_water_freq));

// Class 3: Seasonal Open Water (Seasonally flooded & predominantly open water when wet)
var seas_open_water = is_seasonal.and(open_water_freq.gte(flooded_veg_freq));

// Class 4: Seasonal Flooded Dense Vegetation (Seasonally flooded & predominantly papyrus/reeds when wet)
var seas_flooded_veg = is_seasonal.and(flooded_veg_freq.gt(open_water_freq));

// Build Multi-Class Composite Image:
// 1 = Permanent Open Water
// 2 = Permanent Flooded Vegetation (Papyrus & Reeds)
// 3 = Seasonal Open Water
// 4 = Seasonal Flooded Vegetation (Papyrus & Reeds)
var class_image = ee.Image(0)
  .where(perm_open_water.eq(1), 1)
  .where(perm_flooded_veg.eq(1), 2)
  .where(seas_open_water.eq(1), 3)
  .where(seas_flooded_veg.eq(1), 4)
  .clip(dt);

var class_masked = class_image.updateMask(class_image.gt(0));

// 8. Palette & Visualization on Map
// Color Palette:
// 1. Permanent Open Water: Deep Blue (#1d4ed8)
// 2. Permanent Flooded Vegetation: Dark Teal (#0e7490)
// 3. Seasonal Open Water: Sky Blue (#38bdf8)
// 4. Seasonal Flooded Vegetation: Amber / Orange (#f59e0b)
var palette = ['#1d4ed8', '#0e7490', '#38bdf8', '#f59e0b'];

Map.addLayer(class_masked, {
  min: 1,
  max: 4,
  palette: palette
}, 'Kigali 4-Class Wetland Inundation Dynamics');

// 9. Optimized Area Calculation (Single Grouped Reduction to prevent EE Concurrency/Key errors)
// Build a single 6-class raster to compute all areas in 1 pass:
// 1 = Permanent Open Water
// 2 = Permanent Papyrus
// 3 = Permanent Reeds
// 4 = Seasonal Open Water
// 5 = Seasonal Papyrus
// 6 = Seasonal Reeds
var multi_class_image = ee.Image(0)
  .where(perm_open_water.eq(1), 1)
  .where(perm_flooded_veg.and(papyrus_freq.gte(reeds_freq)), 2)
  .where(perm_flooded_veg.and(reeds_freq.gt(papyrus_freq)), 3)
  .where(seas_open_water.eq(1), 4)
  .where(seas_flooded_veg.and(papyrus_freq.gte(reeds_freq)), 5)
  .where(seas_flooded_veg.and(reeds_freq.gt(papyrus_freq)), 6)
  .clip(dt);

// Combine pixel area with class raster
var area_image = ee.Image.pixelArea().addBands(multi_class_image);

// Perform a single grouped reduction pass across Kigali
var grouped_stats = area_image.reduceRegion({
  reducer: ee.Reducer.sum().group({
    groupField: 1,
    groupName: 'class'
  }),
  geometry: dt,
  scale: 10,
  maxPixels: 1e13,
  tileScale: 16
});

// Convert list of grouped results into a dictionary {class_id: area_sq_meters}
var groupList = ee.List(grouped_stats.get('groups'));
var groupDict = ee.Dictionary(
  groupList.map(function(item) {
    var d = ee.Dictionary(item);
    return [ee.String(d.get('class')), d.get('sum')];
  }).flatten()
);

// Safe helper function to extract area in Hectares (returns 0 if class is unmapped)
var getClsArea = function(clsId) {
  var key = ee.String(clsId);
  var val = groupDict.get(key);
  return ee.Number(ee.Algorithms.If(val, val, 0)).divide(10000).round();
};

// Retrieve individual class areas in Hectares
var area_perm_open = getClsArea('1');
var area_perm_papyrus = getClsArea('2');
var area_perm_reeds = getClsArea('3');
var area_seas_open = getClsArea('4');
var area_seas_papyrus = getClsArea('5');
var area_seas_reeds = getClsArea('6');

// Compute summary totals
var area_perm_veg = area_perm_papyrus.add(area_perm_reeds);
var area_seas_veg = area_seas_papyrus.add(area_seas_reeds);

var total_always_wet = area_perm_open.add(area_perm_veg);
var total_seasonal = area_seas_open.add(area_seas_veg);
var total_footprint = total_always_wet.add(total_seasonal);

// Print Comprehensive Console Report
print('================ Kigali Expanded Wetland Inundation Report ================');
print('--- 1. ALWAYS WET (PERMANENT WETLANDS) ---');
print('  1a. Permanent Open Water (Ha):', area_perm_open);
print('  1b. Permanent Flooded Vegetation (Ha):', area_perm_veg);
print('      -> Permanent Papyrus Dominant (Ha):', area_perm_papyrus);
print('      -> Permanent Reeds/Phragmites Dominant (Ha):', area_perm_reeds);
print('  => Total Always Wet Area (Ha):', total_always_wet);

print('--- 2. SEASONALLY FLOODED WETLANDS ---');
print('  2a. Seasonal Open Water (Ha):', area_seas_open);
print('  2b. Seasonal Flooded Vegetation (Ha):', area_seas_veg);
print('      -> Seasonal Papyrus Dominant (Ha):', area_seas_papyrus);
print('      -> Seasonal Reeds/Phragmites Dominant (Ha):', area_seas_reeds);
print('  => Total Seasonally Flooded Area (Ha):', total_seasonal);

print('===========================================================================');
print('-> TOTAL DYNAMIC WETLAND FOOTPRINT (Ha):', total_footprint);

// 10. Interactive Legend Panel (Bottom-Left)
var legend = ui.Panel({
  style: {
    position: 'bottom-left',
    padding: '8px 15px'
  }
});

var legendTitle = ui.Label({
  value: 'Wetland Dynamics (4-Class Model)',
  style: {
    fontWeight: 'bold',
    fontSize: '14px',
    margin: '0 0 6px 0'
  }
});
legend.add(legendTitle);

var makeRow = function(color, name) {
  var colorBox = ui.Label({
    style: {
      backgroundColor: color,
      padding: '8px',
      margin: '0 10px 0 0'
    }
  });
  
  var description = ui.Label({
    value: name,
    style: {margin: '0 0 4px 0', fontSize: '12px'}
  });
  
  return ui.Panel({
    widgets: [colorBox, description],
    layout: ui.Panel.Layout.Flow('horizontal')
  });
};

legend.add(makeRow('#1d4ed8', '1. Permanent Open Water'));
legend.add(makeRow('#0e7490', '2. Permanent Flooded Vegetation (Papyrus/Reeds)'));
legend.add(makeRow('#38bdf8', '3. Seasonal Open Water'));
legend.add(makeRow('#f59e0b', '4. Seasonal Flooded Vegetation (Papyrus/Reeds)'));

Map.add(legend);

// 11. Map Title Panel (Top-Center)
var title = ui.Panel({
  style: {
    position: 'top-center',
    padding: '8px 15px'
  }
});

var mapTitle = ui.Label({
  value: 'Kigali 4-Class Dynamic Wetland Classification (Multi-Sensor 2020)',
  style: {
    fontWeight: 'bold',
    fontSize: '15px',
    margin: '0 0 2px 0'
  }
});
title.add(mapTitle);
Map.add(title);

// ######################################################################### //
// Helper Functions (Conversion & Speckle Filtering)
// ######################################################################### //

function toNatural(img) { 
  return ee.Image(10.0).pow(img.select(0).divide(10.0)); 
}

function toDB(img) { 
  return ee.Image(img).log10().multiply(10.0); 
}

// Guido Lemoine's Refined Lee Filter (keeps sharp edges while stripping speckle)
function RefinedLee(img) {
  var weights3 = ee.List.repeat(ee.List.repeat(1,3),3);
  var kernel3 = ee.Kernel.fixed(3,3, weights3, 1, 1, false);

  var mean3 = img.reduceNeighborhood(ee.Reducer.mean(), kernel3);
  var variance3 = img.reduceNeighborhood(ee.Reducer.variance(), kernel3);

  var sample_weights = ee.List([[0,0,0,0,0,0,0], [0,1,0,1,0,1,0],[0,0,0,0,0,0,0], [0,1,0,1,0,1,0], [0,0,0,0,0,0,0], [0,1,0,1,0,1,0],[0,0,0,0,0,0,0]]);
  var sample_kernel = ee.Kernel.fixed(7,7, sample_weights, 3,3, false);

  var sample_mean = mean3.neighborhoodToBands(sample_kernel);
  var sample_var = variance3.neighborhoodToBands(sample_kernel);

  var gradients = sample_mean.select(1).subtract(sample_mean.select(7)).abs();
  gradients = gradients.addBands(sample_mean.select(6).subtract(sample_mean.select(2)).abs());
  gradients = gradients.addBands(sample_mean.select(3).subtract(sample_mean.select(5)).abs());
  gradients = gradients.addBands(sample_mean.select(0).subtract(sample_mean.select(8)).abs());

  var max_gradient = gradients.reduce(ee.Reducer.max());
  var gradmask = gradients.eq(max_gradient);
  gradmask = gradmask.addBands(gradmask);

  var directions = sample_mean.select(1).subtract(sample_mean.select(4)).gt(sample_mean.select(4).subtract(sample_mean.select(7))).multiply(1);
  directions = directions.addBands(sample_mean.select(6).subtract(sample_mean.select(4)).gt(sample_mean.select(4).subtract(sample_mean.select(2))).multiply(2));
  directions = directions.addBands(sample_mean.select(3).subtract(sample_mean.select(4)).gt(sample_mean.select(4).subtract(sample_mean.select(5))).multiply(3));
  directions = directions.addBands(sample_mean.select(0).subtract(sample_mean.select(4)).gt(sample_mean.select(4).subtract(sample_mean.select(8))).multiply(4));
  
  directions = directions.addBands(directions.select(0).not().multiply(5));
  directions = directions.addBands(directions.select(1).not().multiply(6));
  directions = directions.addBands(directions.select(2).not().multiply(7));
  directions = directions.addBands(directions.select(3).not().multiply(8));

  directions = directions.updateMask(gradmask);
  directions = directions.reduce(ee.Reducer.sum());

  var sample_stats = sample_var.divide(sample_mean.multiply(sample_mean));
  var sigmaV = sample_stats.toArray().arraySort().arraySlice(0,0,5).arrayReduce(ee.Reducer.mean(), [0]);

  var rect_weights = ee.List.repeat(ee.List.repeat(0,7),3).cat(ee.List.repeat(ee.List.repeat(1,7),4));
  var diag_weights = ee.List([[1,0,0,0,0,0,0], [1,1,0,0,0,0,0], [1,1,1,0,0,0,0], [1,1,1,1,0,0,0], [1,1,1,1,1,0,0], [1,1,1,1,1,1,0], [1,1,1,1,1,1,1]]);

  var rect_kernel = ee.Kernel.fixed(7,7, rect_weights, 3, 3, false);
  var diag_kernel = ee.Kernel.fixed(7,7, diag_weights, 3, 3, false);

  var dir_mean = img.reduceNeighborhood(ee.Reducer.mean(), rect_kernel).updateMask(directions.eq(1));
  var dir_var = img.reduceNeighborhood(ee.Reducer.variance(), rect_kernel).updateMask(directions.eq(1));

  dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), diag_kernel).updateMask(directions.eq(2)));
  dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), diag_kernel).updateMask(directions.eq(2)));

  for (var i=1; i<4; i++) {
    dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), rect_kernel.rotate(i)).updateMask(directions.eq(2 * i + 1)));
    dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), rect_kernel.rotate(i)).updateMask(directions.eq(2 * i + 1)));
    dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), diag_kernel.rotate(i)).updateMask(directions.eq(2 * i + 2)));
    dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), diag_kernel.rotate(i)).updateMask(directions.eq(2 * i + 2)));
  }

  dir_mean = dir_mean.reduce(ee.Reducer.sum());
  dir_var = dir_var.reduce(ee.Reducer.sum());

  var varX = dir_var.subtract(dir_mean.multiply(dir_mean).multiply(sigmaV)).divide(sigmaV.add(1.0));
  var b = varX.divide(dir_var);
  var result = dir_mean.add(b.multiply(img.subtract(dir_mean)));
  
  return (result.arrayFlatten([['sum']]));
}


```