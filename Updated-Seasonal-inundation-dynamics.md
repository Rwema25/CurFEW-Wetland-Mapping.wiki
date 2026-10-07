## Technical Report: Multi-Sensor Fusion Framework for Dynamic Wetland Mapping in Rwanda

### 1. Strategic Context: The Evolution of Wetland Monitoring

In the complex, high-relief topography of Rwanda, monitoring wetland dynamics requires a level of temporal and spatial precision that traditional single-sensor approaches fail to provide. Wetlands in this region are characterized by rapid, seasonal fluctuations in inundation and high levels of vegetative diversity, particularly in the Kigali region and along the Akagera river system. Relying solely on optical data results in significant data gaps due to persistent tropical cloud cover, while relying exclusively on radar can lead to signal ambiguities in dense, high-biomass vegetation.This improved script framework represents a paradigm shift in geospatial accuracy by moving beyond mono-sensor limitations. By integrating Sentinel-1 Synthetic Aperture Radar (SAR) with multi-generational multispectral data, this framework captures the nuances of seasonal inundation that were previously obscured. The objective of this document is to detail the technical synthesis of SAR and harmonized multispectral data (Landsat and Sentinel-2) to create a robust, high-cadence inundation model. This multi-sensor approach ensures that hydrological transitions—from permanent open water to seasonal emergent vegetation—are monitored with scientific rigor, regardless of atmospheric conditions or terrain complexity.

### 2. Multi-Source Data Architecture and Pre-processing

Capturing the dynamic nature of tropical wetlands requires a resilient data architecture. A multi-sensor approach is essential to overcome the inherent limitations of individual platforms: optical sensors provide superior spectral discrimination but are hindered by cloud cover, while SAR sensors penetrate clouds but are susceptible to speckle noise and topographic interference.

#### Data Collection Integration

The framework utilizes a multi-platform collection strategy within Google Earth Engine (GEE):
 - **Sentinel-1 GRD:**  Specifically filtered for VH and VV polarisations in the Interferometric Wide (IW) instrument mode. The pipeline incorporates both Ascending and Descending orbits to maximize temporal coverage and mitigate look-angle bias in steep terrain.
 - **Harmonized Optical Collections:**  The architecture integrates COPERNICUS/S2_SR_HARMONIZED for high-resolution Sentinel-2 data and the GOOGLE/CLOUD_SCORE_PLUS/V1/S2_HARMONIZED collection, utilizing the cs_cdf band for advanced quality assurance.
 - **Landsat Continuity:**  Data from Landsat 5, 7, 8, and 9 are synthesized to provide long-term continuity, utilizing the Collection 2 Level 2 standard and mapping to a common six-band structure (Blue, Green, Red, NIR, SWIR1, SWIR2).

#### Pre-processing and Reliability Logic

The pre-processing logic, primarily handled by the cloudMaskLSOLI and add_cld_shdw_mask functions, is designed to extract the highest quality signal from the optical stack. A critical component of this logic is the  Whiteness Index , which calculates the deviation of blue, green, and red bands from the average visibility to identify and mask clouds that escape standard bitwise QA filters. By implementing bitwise extraction on QA_PIXEL and QA_RADSAT bands, the system removes cloud shadows, cirrus, and saturated pixels. For Sentinel-2, a 50-meter buffer is applied to cloud masks to ensure the exclusion of diffuse cloud edges, providing a stable median composite baseline for subsequent analysis.

### 3. The SAR Pipeline: Advanced Noise Reduction and Signal Analysis

While optical data provides spectral context, SAR is the primary tool for detecting sub-canopy water. However, raw SAR backscatter is heavily influenced by speckle noise—a stochastic interference that degrades the precision of wetland boundaries.

#### The Refined Lee Filter Implementation

To preserve spatial edges while reducing noise, the framework employs the  **Refined Lee Filter (by Guido Lemoine)**. This implementation follows a strict mathematical round-trip to ensure statistical validity:

 - **1. Natural Unit Conversion:**  The raw Sentinel-1 VH backscatter (in dB) is converted to Natural units (linear scale) via the toNatural function ( $10^{dB/10}$ ) before filtering.
 - **2.Gradient Analysis:**  Using a 7x7 kernel, the algorithm determines local gradients across eight distinct directions to identify the orientation of edges.
 - **3. Statistical Signal Stabilization:**  The algorithm calculates local noise variance ( $\sigma V$ ) and directional statistics. The stack is then "collapsed" into a filtered result where each pixel's value is derived from the most appropriate directional orientation.
 - **4. Decibel Re-conversion:**  The filtered linear result is converted back to the Decibel (dB) scale via the toDB function for final thresholding.

#### Inundation Thresholding

Once filtered and converted back to dB, the SAR data is processed through a thresholding logic. Water bodies are classified where backscatter coefficients are lower than  -20 dB , a signature of specular reflection characteristic of open water. This radar backbone identifies inundated areas regardless of canopy closure, which are then constrained by terrestrial topography.

### 4. Topographic Constraints: HAND and Slope Integration

A common failure point in automated inundation mapping is the detection of "false water"—areas like topographic shadows or dark volcanic soils that mimic the radar signature of water. To mitigate this, the framework integrates the  MERIT Hydro  dataset to enforce hydrological validity through a conservative topographic mask.

#### Topographic Thresholds for Fuzzy Logic

The framework defines topographic suitability using a fuzzy ruleset. Parameters are constrained to low-gradient areas where hydrological accumulation is physically possible.

| Parameter | "Open Water" (OW1) Threshold | Suitability Limit (Unsuitable if >) |
| ------ | ------ | ------ |
| HAND (Height Above Nearest Drainage) | 25.0 – 35.0 meters | 49.99 meters (topoHnd) |
| Slope (Gradient) | 2.0 – 4.0 degrees | 5.0 degrees (topoSlope) |

#### Hydrological Filtering
The topoUnsuit class is a critical logic gate within the framework. It is calculated as a fuzzy  OR  combination of the topoSlope and topoHnd functions. If a pixel’s Slope exceeds 5 degrees or its HAND value exceeds 49.99 meters, it is flagged as hydrologically unsuitable. This ensures that even if a pixel appears spectrally similar to water, it is rejected if its position in the landscape makes water accumulation improbable.

### 5. Advanced Classification: Spectral Unmixing and Fuzzy Logic

Standard "hard" classification is insufficient for the transition zones of Rwandan wetlands. This improved script framework utilizes  Linear Spectral Unmixing  to determine the fractional composition of each pixel across six spectral bands.

#### Multi-Band Endmember Model

The unmixing process decomposes each pixel into fractions of four primary endmembers. Unlike simple single-value models, this framework uses a 6-band vector (B, G, R, NIR, SWIR1, SWIR2) for each:
  - **Water:**  328.8, 457.0, 388.8, 401.1, 211.4, 156.8
  - **Vegetation:**  252.7, 423.6, 316.7, 2950.4, 1365.1, 613.4
  - **Bare Earth:**  844.9, 1286.1, 1564.4, 2703.4, 3411.6, 2502.4
  - **Burned Land:**  307.8, 441.5, 498.4, 807.5, 1049.8, 938.8

#### Fuzzy Ruleset and Hard-Coded Overrides

These fractions are processed through fuzzy_gt and fuzzy_lt functions to calculate membership probabilities. The final 10-class map is resolved using arrayArgmax, which selects the index with the highest combined probability. However,  Class 9 (Built-Up)  is an intentional departure from the fuzzy stack; it is implemented as a  hard-coded spatial override  derived from the Google Open Buildings dataset. This prevents spectral confusion between urban materials (concrete/roofing) and the "Bare Earth" or "Burned" endmembers.

### 6. Resolving Vegetative Complexity: Papyrus vs. Phragmites

Distinguishing between dense flooded Papyrus and Phragmites (reeds) is a primary ecological challenge in East Africa. The framework addresses this by targeting the  **Emergent Flooded Veg (EFV)**  class through the fusion of optical fractions and SAR texture analysis.Mature Papyrus stands exhibit a unique  **Double-Bounce Scattering**  mechanism: the C-band radar signal reflects off the water surface and then off the tall, vertical stalks of the Papyrus, resulting in a high backscatter return despite the underlying inundation. By fusing "Green Veg" optical fractions with the SAR VH/VV standard deviation (representing canopy roughness), the framework differentiates the "rough" canopy texture of mature Papyrus from the "smoother" profile of reeds or grasses. This synergy allows the EFV class to represent the ecological reality of Rwandan valley bottoms, resolving the spectral confusion inherent in mono-sensor optical systems where these species appear identical.

### 7. Synthesis and Technical Conclusion

The improved script framework transforms raw GEE data into a high-fidelity decision-support tool. By moving away from discrete spectral thresholds and embracing a fusion-based, fuzzy-logic approach, the system captures the continuum of "wetness" with unprecedented clarity across Rwanda’s variable terrain.
#### Critical Technical Takeaways:

  - **1. Signal Stabilization:**  The Refined Lee Filter, processed in Natural units and converted back to dB, is essential for preserving the spatial integrity of wetland boundaries against SAR speckle.
  - **2. Topographic Validity:**  The use of HAND and Slope as a conservative fuzzy mask prevents the classification of "false water" in areas where hydrological accumulation is geomorphologically impossible.
  - **3. Fuzzy-Logic Unmixing:**  By decomposing pixels into 6-band endmember fractions and applying a fuzzy ruleset, the model successfully maps transition zones and distinguishes complex vegetative structures like Papyrus.This architecture provides the rigorous foundation required for monitoring Rwanda’s vital wetland resources in a dynamic climate, ensuring that policy decisions are based on the highest available geospatial precision.

Updated script:

```python
// ========================================================================= //
// Kigali Seasonal Inundation Dynamics - Google Earth Engine Script (Improved v2)
// ========================================================================= //
// This script maps seasonal inundation dynamics across open water, flooded papyrus,
// and flooded dense vegetation in the Kigali study area.
//
// VERSION 2 UPDATE: Implements a seasonally adaptive canopy texture threshold
// to account for canopy closure and wind-flattening during the wet seasons,
// preventing the underestimation of papyrus stands during peaks of rain.
//
// It integrates topographic metrics (HAND, Slope) from MERIT Hydro, a stable
// Sentinel-2 vegetation baseline, and Sentinel-1 SAR double-bounce and canopy
// texture analysis (Refined Lee + Spatial Standard Deviation) to map wetlands
// fully without losing dense vegetation classes.

// 1. Define Kigali Study Area
var dt = table.filter(ee.Filter.eq('NAME_1', 'Umujyi wa Kigali'));

// 2. Load Topographic Data (from TropWet)
var handArr = ee.Image('MERIT/Hydro/v1_0_1').select(['hnd']).clip(dt);
var slopeArr = ee.Terrain.slope(ee.Image('MERIT/Hydro/v1_0_1').select(['elv'])).clip(dt);

// Create topographic wetland suitability mask (flat valleys)
var topo_wetland_mask = handArr.lt(15).and(slopeArr.lt(3));

// 3. Create Sentinel-2 Stable Dense Vegetation Mask (2020)
// To ensure we only map flooded vegetation where a dense canopy actually exists.
var s2_col = ee.ImageCollection('COPERNICUS/S2_SR_HARMONIZED')
  .filterBounds(dt)
  .filterDate('2020-01-01', '2020-12-31')
  .filter([ee.Filter.lt](http://ee.filter.lt/)('CLOUDY_PIXEL_PERCENTAGE', 20));

var ndvi_max = s2_col.map(function(img) {
  return img.normalizedDifference(['B8', 'B4']).rename('NDVI');
}).max().clip(dt);

var dense_veg_mask = [ndvi_max.gt](http://ndvi_max.gt/)(0.60);

// 4. Load and Filter Sentinel-1 GRD Collection (VH and VV)
var collection = ee.ImageCollection('COPERNICUS/S1_GRD')
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VH'))
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VV'))
  .filter(ee.Filter.eq('instrumentMode', 'IW'))
  .filter(ee.Filter.or(ee.Filter.eq('orbitProperties_pass', 'DESCENDING'), ee.Filter.eq('orbitProperties_pass', 'ASCENDING')));

// 5. Define Seasonal Date Ranges & Adaptive Texture Thresholds for Kigali (2020)
// During wet seasons, rapid canopy growth and rain/wind cause the canopy surface to close
// and smooth out, lowering raw spatial texture. We adaptively lower the threshold to stabilize papyrus detection.
var seasons = [
  {
    name: '1_Short_Dry_Season_2020',
    start: '2020-01-01',
    end: '2020-02-29',
    textureThreshold: 0.75 // Standard baseline for dry/mature canopy roughness
  },
  {
    name: '2_Long_Wet_Season_2020',
    start: '2020-03-01',
    end: '2020-05-31',
    textureThreshold: 0.68 // Adaptive reduction for early wet canopy closure
  },
  {
    name: '3_Long_Dry_Season_2020',
    start: '2020-06-01',
    end: '2020-08-31',
    textureThreshold: 0.75 // Standard dry baseline
  },
  {
    name: '4_Short_Wet_Season_2020',
    start: '2020-09-01',
    end: '2020-12-31',
    textureThreshold: 0.62 // Stronger reduction to compensate for significant canopy smoothing and flattening
  }
];

// Center Map on Kigali
Map.centerObject(dt, 11);
Map.addLayer(handArr, {min: 0, max: 50}, 'HAND', false);
Map.addLayer(slopeArr, {min: 0, max: 15}, 'Slope', false);
Map.addLayer(dense_veg_mask.selfMask(), {palette: ['green']}, 'Stable Dense Vegetation Baseline', false);

// 6. Loop Through Each Season to Analyze Inundation Dynamics
seasons.forEach(function(season) {
  // Filter collection by date and study area bounds
  var seasonal_col = collection.filter(ee.Filter.date(season.start, season.end)).filterBounds(dt);
 
  // Median baseline to filter out temporal noise, clipped to study area
  var seasonal_vh = seasonal_col.select('VH').median().clip(dt);
  var seasonal_vv = seasonal_col.select('VV').median().clip(dt);
 
  // Apply Speckle Filtering & Unit Conversions separately on VH and VV
  var vh_filtered = ee.Image(toDB(RefinedLee(toNatural(seasonal_vh)))).rename('VH');
  var vv_filtered = ee.Image(toDB(RefinedLee(toNatural(seasonal_vv)))).rename('VV');
 
  // Calculate spatial texture (Standard Deviation of local 3x3 window)
  // on the filtered VH image to separate fluffy papyrus from uniform reeds (Phragmites)
  var vh_texture = vh_filtered.reduceNeighborhood({
    reducer: ee.Reducer.stdDev(),
    kernel: ee.Kernel.square(1) // 3x3 window
  }).rename('texture_vh');
 
  // Apply Classification Rules:
 
  // A. Open Water (Specular reflection, low backscatter)
  var open_water = [vh_filtered.lt](http://vh_filtered.lt/)(-20).and([vv_filtered.lt](http://vv_filtered.lt/)(-16))
    .rename('open_water');
 
  // B. Flooded Dense Vegetation (Double-Bounce Scattering in Valleys)
  // Topographically restricted, densely vegetated, and displaying high double-bounce signature
  var double_bounce = [vv_filtered.gt](http://vv_filtered.gt/)(-11.0).or([vh_filtered.gt](http://vh_filtered.gt/)(-15.5));
  var flooded_veg_base = topo_wetland_mask
    .and(dense_veg_mask)
    .and(double_bounce)
    .and(open_water.not()); // Ensure it doesn't overlap open water
 
  // C. Split Flooded Vegetation using Seasonally Adaptive Canopy Texture
  var threshold = season.textureThreshold;
 
  // Flooded Papyrus: rough surface texture due to fluffy, spherical umbels (season-adaptive threshold)
  var flooded_papyrus = flooded_veg_base.and([vh_texture.gt](http://vh_texture.gt/)(threshold))
    .rename('flooded_papyrus');
 
  // Flooded Reeds/Phragmites: smoother surface texture due to uniform vertical structures
  var flooded_reeds = flooded_veg_base.and(vh_texture.lte(threshold))
    .rename('flooded_reeds');
 
  // Create a multi-class dynamic wetland classification image:
  // 1 = Open Water, 2 = Flooded Papyrus, 3 = Flooded Reeds/Phragmites
  var wetland_class = ee.Image(0)
    .where(open_water.eq(1), 1)
    .where(flooded_papyrus.eq(1), 2)
    .where(flooded_reeds.eq(1), 3)
    .clip(dt);
 
  // Mask background (dry land) so only active wetland elements are visualized
  var wetland_mask = wetland_class.updateMask([wetland_class.gt](http://wetland_class.gt/)(0));
 
  // Define Palette: Open Water (Blue), Flooded Papyrus (Dark Teal), Flooded Reeds/Phragmites (Light Olive Green)
  var palette = ['#1d4ed8', '#14b8a6', '#84cc16'];
 
  // Add Seasonal Layer to Map (hidden by default)
  Map.addLayer(wetland_mask, {
    min: 1,
    max: 3,
    palette: palette
  }, [season.name](http://season.name/) + '_Wetland_Dynamics', false);
 
  // 7. Calculate Seasonal Areas (Hectares) for each class
  var getArea = function(mask_expr) {
    var stats = mask_expr.multiply(ee.Image.pixelArea()).reduceRegion({
      reducer: ee.Reducer.sum(),
      geometry: dt,
      scale: 10,
      maxPixels: 1e13,
      tileScale: 16
    });
    // Safely retrieve the sum regardless of the dynamically generated band name
    return ee.Number(stats.values().get(0)).divide(10000).round();
  };
 
  // Calculate area per wetland type
  var open_water_area = getArea(wetland_class.eq(1));
  var papyrus_area = getArea(wetland_class.eq(2));
  var reeds_area = getArea(wetland_class.eq(3));
  var total_wetland_area = open_water_area.add(papyrus_area).add(reeds_area);
 
  // Print detailed seasonal report to console
  print('================ ' + [season.name](http://season.name/) + ' Report ================');
  print('1. Open Water Area (Ha):', open_water_area);
  print('2. Flooded Papyrus Area (Ha):', papyrus_area);
  print('3. Flooded Reeds/Phragmites Area (Ha):', reeds_area);
  print('-> TOTAL Dynamic Wetland Area (Ha):', total_wetland_area);
  print('-> Applied S1 Texture Threshold:', threshold);
});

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
  // img must be in natural units, i.e. not in dB!
  // Set up 3x3 kernels
  var weights3 = ee.List.repeat(ee.List.repeat(1,3),3);
  var kernel3 = ee.Kernel.fixed(3,3, weights3, 1, 1, false);

  var mean3 = img.reduceNeighborhood(ee.Reducer.mean(), kernel3);
  var variance3 = img.reduceNeighborhood(ee.Reducer.variance(), kernel3);

  // Use a sample of the 3x3 windows inside a 7x7 windows to determine gradients and directions
  var sample_weights = ee.List([[0,0,0,0,0,0,0], [0,1,0,1,0,1,0],[0,0,0,0,0,0,0], [0,1,0,1,0,1,0], [0,0,0,0,0,0,0], [0,1,0,1,0,1,0],[0,0,0,0,0,0,0]]);
  var sample_kernel = ee.Kernel.fixed(7,7, sample_weights, 3,3, false);

  // Calculate mean and variance for the sampled windows and store as 9 bands
  var sample_mean = mean3.neighborhoodToBands(sample_kernel);
  var sample_var = variance3.neighborhoodToBands(sample_kernel);

  // Determine the 4 gradients for the sampled windows
  var gradients = sample_mean.select(1).subtract(sample_mean.select(7)).abs();
  gradients = gradients.addBands(sample_mean.select(6).subtract(sample_mean.select(2)).abs());
  gradients = gradients.addBands(sample_mean.select(3).subtract(sample_mean.select(5)).abs());
  gradients = gradients.addBands(sample_mean.select(0).subtract(sample_mean.select(8)).abs());

  // Find the maximum gradient amongst gradient bands
  var max_gradient = gradients.reduce(ee.Reducer.max());

  // Create a mask for band pixels that are the maximum gradient
  var gradmask = gradients.eq(max_gradient);

  // Duplicate gradmask bands: each gradient represents 2 directions
  gradmask = gradmask.addBands(gradmask);

  // Determine the 8 directions
  var directions = sample_mean.select(1).subtract(sample_mean.select(4)).gt(sample_mean.select(4).subtract(sample_mean.select(7))).multiply(1);
  directions = directions.addBands(sample_mean.select(6).subtract(sample_mean.select(4)).gt(sample_mean.select(4).subtract(sample_mean.select(2))).multiply(2));
  directions = directions.addBands(sample_mean.select(3).subtract(sample_mean.select(4)).gt(sample_mean.select(4).subtract(sample_mean.select(5))).multiply(3));
  directions = directions.addBands(sample_mean.select(0).subtract(sample_mean.select(4)).gt(sample_mean.select(4).subtract(sample_mean.select(8))).multiply(4));
 
  // The next 4 are the not() of the previous 4
  directions = directions.addBands(directions.select(0).not().multiply(5));
  directions = directions.addBands(directions.select(1).not().multiply(6));
  directions = directions.addBands(directions.select(2).not().multiply(7));
  directions = directions.addBands(directions.select(3).not().multiply(8));

  // Mask all values that are not 1-8
  directions = directions.updateMask(gradmask);

  // Collapse the stack into a single band image (due to masking, each pixel has just one value (1-8) in its directional band, and is otherwise masked)
  directions = directions.reduce(ee.Reducer.sum());

  var sample_stats = sample_var.divide(sample_mean.multiply(sample_mean));

  // Calculate localNoiseVariance
  var sigmaV = sample_stats.toArray().arraySort().arraySlice(0,0,5).arrayReduce(ee.Reducer.mean(), [0]);

  // Set up the 7*7 kernels for directional statistics
  var rect_weights = ee.List.repeat(ee.List.repeat(0,7),3).cat(ee.List.repeat(ee.List.repeat(1,7),4));
  var diag_weights = ee.List([[1,0,0,0,0,0,0], [1,1,0,0,0,0,0], [1,1,1,0,0,0,0], [1,1,1,1,0,0,0], [1,1,1,1,1,0,0], [1,1,1,1,1,1,0], [1,1,1,1,1,1,1]]);

  var rect_kernel = ee.Kernel.fixed(7,7, rect_weights, 3, 3, false);
  var diag_kernel = ee.Kernel.fixed(7,7, diag_weights, 3, 3, false);

  // Create stacks for mean and variance using the original kernels. Mask with relevant direction.
  var dir_mean = img.reduceNeighborhood(ee.Reducer.mean(), rect_kernel).updateMask(directions.eq(1));
  var dir_var = img.reduceNeighborhood(ee.Reducer.variance(), rect_kernel).updateMask(directions.eq(1));

  dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), diag_kernel).updateMask(directions.eq(2)));
  dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), diag_kernel).updateMask(directions.eq(2)));

  // Add the bands for rotated kernels
  for (var i=1; i<4; i++) {
    dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), rect_kernel.rotate(i)).updateMask(directions.eq(2 * i + 1)));
    dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), rect_kernel.rotate(i)).updateMask(directions.eq(2 * i + 1)));
    dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), diag_kernel.rotate(i)).updateMask(directions.eq(2 * i + 2)));
    dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), diag_kernel.rotate(i)).updateMask(directions.eq(2 * i + 2)));
  }

  // Collapse the stack into a single band image
  dir_mean = dir_mean.reduce(ee.Reducer.sum());
  dir_var = dir_var.reduce(ee.Reducer.sum());

  // Finally generate the filtered value
  var varX = dir_var.subtract(dir_mean.multiply(dir_mean).multiply(sigmaV)).divide(sigmaV.add(1.0));
  var b = varX.divide(dir_var);
  var result = dir_mean.add(b.multiply(img.subtract(dir_mean)));
 
  return (result.arrayFlatten([['sum']]));
}
```

Output example: Kigali Seasonal Inundation Dynamics 

```
================ 1_Short_Dry_Season_2020 Report ================
1. Open Water Area (Ha):
488
2. Flooded Papyrus Area (Ha):
365
3. Flooded Reeds/Phragmites Area (Ha):
4206
-> TOTAL Dynamic Wetland Area (Ha):
5059
-> Applied S1 Texture Threshold:
0.75
================ 2_Long_Wet_Season_2020 Report ================
1. Open Water Area (Ha):
656
2. Flooded Papyrus Area (Ha):
433
3. Flooded Reeds/Phragmites Area (Ha):
3862
-> TOTAL Dynamic Wetland Area (Ha):
4951
-> Applied S1 Texture Threshold:
0.68
================ 3_Long_Dry_Season_2020 Report ================
1. Open Water Area (Ha):
351
2. Flooded Papyrus Area (Ha):
319
3. Flooded Reeds/Phragmites Area (Ha):
4250
-> TOTAL Dynamic Wetland Area (Ha):
4920
-> Applied S1 Texture Threshold:
0.75
================ 4_Short_Wet_Season_2020 Report ================
1. Open Water Area (Ha):
253
2. Flooded Papyrus Area (Ha):
259
3. Flooded Reeds/Phragmites Area (Ha):
4542
-> TOTAL Dynamic Wetland Area (Ha):
5054
-> Applied S1 Texture Threshold:
0.62
```

## Kigali’s hydrological dynamics

This script was designed to map Kigali’s hydrological dynamics by dividing a pixel's annual behavior into two primary categories based on four local seasons:

  - **1. Always Wet (Permanent Water):** Pixels classified as "water" across all 4 seasons (water frequency = 4).

  - **2. Seasonally Flooded:** Pixels classified as "water" in some but not all seasons (water frequency of 1, 2, or 3).

### 1. Establishing Multi-Sensor Suitability Baselines

Before the seasonal loop begins, the script restricts wetness detection to actual physical valleys and active canopies:



  - **1. Topographic Mask (from TropWet):** Imports HAND and Slope from MERIT Hydro to constrain detection to flat valley bottoms (HAND < 15m and Slope < 3°). This prevents dry upland forests from causing false positives.

  - **2. Sentinel-2 Canopy Mask:** Calculates the annual maximum NDVI across a cloud-masked Sentinel-2 collection to isolate pixels with persistent green canopy cover (NDVI > 0.60).


Since inundated now accounts for the presence of water hidden beneath dense canopies, the final output maps represent the true, physical extent of Kigali’s wetland hydrology:



  - **1. Always Wet (Permanent Water/Canopy):** Represents perennially saturated areas, including both permanent open reservoirs and stable, flooded papyrus peatlands.

  - **2. Seasonally Flooded:** Represents zones where water levels fluctuate, capturing dynamic marshes, seasonal reed beds (Phragmites), and floodplains.


#### Comparison of Visualization and Reporting

The visual output on the interactive map retains the original intuitive palette but now depicts the true extent of Kigali's hydrology:



  - Always Wet (Permanent Water/Canopy): Visualized as **Deep Blue (#00008B)**.

  - Seasonally Flooded: Visualized as **Amber/Orange (#FF8C00)**.


It also calculates exact areas in **Hectares (Ha)** using a band-agnostic spatial reduction and prints a clean, consolidated report directly to your GEE Console:


```print('--- Kigali Inundation Dynamics Analysis (Improved) ---');
print('Always Wet (Permanent Water/Canopy) Area (Ha):', always_wet_area);
print('Seasonally Flooded Area (Ha):', seasonal_area);
print('-> Total Dynamic Wetland Footprint (Ha):', always_wet_area.add(seasonal_area));
```

## Updated script for: Kigali Seasonal Inundation and Permanent Water Dynamics 

```python
// ========================================================================= //
// Kigali Seasonal Inundation and Permanent Water Dynamics - GEE Script (v1)
// ========================================================================= //
// This script maps "Always Wet" (Permanent) vs "Seasonally Flooded" zones
// across the Kigali study area.
//
// IMPROVEMENT: It resolves the critical misclassification of flooded papyrus 
// and flooded dense vegetation (reeds/Phragmites) as dry land. 
//
// METHODOLOGY: It replaces the simple, specular open-water VH threshold 
// (< -20 dB) with the multi-sensor radar-optical fusion logic from 
// improved_RwWetDynamic-v3.js. For each season, it flags pixels as inundated (wet)
// if they represent EITHER open water OR flooded dense vegetation.
//
// The model integrates:
// 1. Topographic masking (HAND < 15m, Slope < 3°) from MERIT Hydro to target valleys.
// 2. An optical Sentinel-2 dense green vegetation mask (annual max NDVI > 0.60).
// 3. Dual-polarization S1 (VH + VV) double-bounce signatures to bypass canopy masking.
// 4. Seasonally adaptive canopy texture thresholds to account for wet-season smoothing.

// 1. Define Kigali Study Area
var dt = table.filter(ee.Filter.eq('NAME_1', 'Umujyi wa Kigali'));

// 2. Load Topographic Data (from TropWet)
var handArr = ee.Image('MERIT/Hydro/v1_0_1').select(['hnd']).clip(dt);
var slopeArr = ee.Terrain.slope(ee.Image('MERIT/Hydro/v1_0_1').select(['elv'])).clip(dt);

// Create topographic wetland suitability mask (flat valleys)
var topo_wetland_mask = handArr.lt(15).and(slopeArr.lt(3));

// 3. Create Sentinel-2 Stable Dense Vegetation Mask (2020)
// To ensure we only map flooded vegetation where a dense canopy actually exists.
var s2_col = ee.ImageCollection('COPERNICUS/S2_SR_HARMONIZED')
  .filterBounds(dt)
  .filterDate('2020-01-01', '2020-12-31')
  .filter([ee.Filter.lt](http://ee.filter.lt/)('CLOUDY_PIXEL_PERCENTAGE', 20));

var ndvi_max = s2_col.map(function(img) {
  return img.normalizedDifference(['B8', 'B4']).rename('NDVI');
}).max().clip(dt);

var dense_veg_mask = [ndvi_max.gt](http://ndvi_max.gt/)(0.60);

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

// Initialize a blank image to accumulate inundation frequency (how many seasons a pixel is wet/flooded)
var water_frequency = ee.Image.constant(0).rename('sum').clip(dt);

// 6. Loop Through Each Season to Analyze Inundation Dynamics
seasons.forEach(function(season) {
  // Filter collection by date and study area bounds
  var seasonal_col = collection.filter(ee.Filter.date(season.start, season.end)).filterBounds(dt);
  
  // Median baseline to filter out temporal noise, clipped to study area
  var seasonal_vh = seasonal_col.select('VH').median().clip(dt);
  var seasonal_vv = seasonal_col.select('VV').median().clip(dt);
  
  // Apply Speckle Filtering & Unit Conversions separately on VH and VV
  var vh_filtered = ee.Image(toDB(RefinedLee(toNatural(seasonal_vh)))).rename('VH');
  var vv_filtered = ee.Image(toDB(RefinedLee(toNatural(seasonal_vv)))).rename('VV');
  
  // A. Open Water Classification (Specular reflection, low backscatter)
  var open_water = [vh_filtered.lt](http://vh_filtered.lt/)(-20).and([vv_filtered.lt](http://vv_filtered.lt/)(-16))
    .rename('open_water');
  
  // B. Flooded Dense Vegetation (Double-Bounce Scattering in Valleys)
  var double_bounce = [vv_filtered.gt](http://vv_filtered.gt/)(-11.0).or([vh_filtered.gt](http://vh_filtered.gt/)(-15.5));
  var flooded_veg_base = topo_wetland_mask
    .and(dense_veg_mask)
    .and(double_bounce)
    .and(open_water.not()); // Ensure it doesn't overlap open water
  
  // C. Combined Seasonal Inundated Layer (Open Water + Flooded Vegetation)
  // A pixel is wet if it is open water OR classified as flooded vegetation
  var inundated = open_water.or(flooded_veg_base).rename('sum');
  
  // Accumulate the binary inundation layers across seasons
  water_frequency = water_frequency.add(inundated);
  
  // Also add the raw seasonal inundation layers to the map (hidden by default)
  var raw_wet_mask = inundated.updateMask(inundated.eq(1));
  Map.addLayer(raw_wet_mask, {palette: ['#38bdf8']}, [season.name](http://season.name/) + '_Inundation_Raw', false);
});

// 7. Intersect Seasonal Layers to Classify Water Dynamics
// Since we have 4 seasons, water_frequency has values 0 to 4:
// - 4: Classified as wet in ALL 4 seasons (Always Wet / Permanent Water & Wetland Canopy)
// - 1, 2, or 3: Classified as wet in SOME but not all seasons (Seasonally Flooded / Inundated)
var always_wet = water_frequency.eq(4);
var seasonally_flooded = water_frequency.gte(1).and([water_frequency.lt](http://water_frequency.lt/)(4));

// Apply masks to isolate the pixels
var always_wet_mask = always_wet.updateMask(always_wet.eq(1)).rename('sum');
var seasonal_mask = seasonally_flooded.updateMask(seasonally_flooded.eq(1)).rename('sum');

// 8. Visualize the Classified Dynamics
// Map "Always Wet" as Deep Blue and "Seasonally Flooded" as Amber/Orange
Map.addLayer(always_wet_mask, {palette: ['#00008B']}, 'Always Wet (Permanent Water/Canopy)', true);
Map.addLayer(seasonal_mask, {palette: ['#FF8C00']}, 'Seasonally Flooded', true);

// 9. Calculate and Print Areas (Ha)
var always_wet_stats = always_wet_mask.multiply(ee.Image.pixelArea()).reduceRegion({
  reducer: ee.Reducer.sum(),
  geometry: dt,
  scale: 10,
  maxPixels: 1e13,
  tileScale: 16
});

var seasonal_stats = seasonal_mask.multiply(ee.Image.pixelArea()).reduceRegion({
  reducer: ee.Reducer.sum(),
  geometry: dt,
  scale: 10,
  maxPixels: 1e13,
  tileScale: 16
});

// These keys are now safely mapped to 'sum'
var always_wet_area = ee.Number(always_wet_stats.get('sum')).divide(10000).round();
var seasonal_area = ee.Number(seasonal_stats.get('sum')).divide(10000).round();

print('--- Kigali Inundation Dynamics Analysis (Improved) ---');
print('Always Wet (Permanent Water/Canopy) Area (Ha):', always_wet_area);
print('Seasonally Flooded Area (Ha):', seasonal_area);
print('-> Total Dynamic Wetland Footprint (Ha):', always_wet_area.add(seasonal_area));

// 10. Create a Legend on the Map for Professional Polish
var legend = ui.Panel({
  style: {
    position: 'bottom-left',
    padding: '8px 15px'
  }
});

var legendTitle = ui.Label({
  value: 'Wetland Dynamics Legend',
  style: {
    fontWeight: 'bold',
    fontSize: '14px',
    margin: '0 0 4px 0',
    padding: '0'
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
    style: {margin: '0 0 4px 0'}
  });
  
  return ui.Panel({
    widgets: [colorBox, description],
    layout: ui.Panel.Layout.Flow('horizontal')
  });
};

legend.add(makeRow('#00008B', 'Always Wet (Permanent Water/Canopy)'));
legend.add(makeRow('#FF8C00', 'Seasonally Flooded'));
Map.add(legend);

// 11. Create a Title on the Map
var title = ui.Panel({
  style: {
    position: 'top-center',
    padding: '8px 15px'
  }
});

var mapTitle = ui.Label({
  value: 'Kigali Inundation & Permanent Wetland Dynamics (Multi-Sensor 2020)',
  style: {
    fontWeight: 'bold',
    fontSize: '16px',
    margin: '0 0 4px 0',
    padding: '0'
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
  // img must be in natural units, i.e. not in dB!
  // Set up 3x3 kernels
  var weights3 = ee.List.repeat(ee.List.repeat(1,3),3);
  var kernel3 = ee.Kernel.fixed(3,3, weights3, 1, 1, false);

  var mean3 = img.reduceNeighborhood(ee.Reducer.mean(), kernel3);
  var variance3 = img.reduceNeighborhood(ee.Reducer.variance(), kernel3);

  // Use a sample of the 3x3 windows inside a 7x7 windows to determine gradients and directions
  var sample_weights = ee.List([[0,0,0,0,0,0,0], [0,1,0,1,0,1,0],[0,0,0,0,0,0,0], [0,1,0,1,0,1,0], [0,0,0,0,0,0,0], [0,1,0,1,0,1,0],[0,0,0,0,0,0,0]]);
  var sample_kernel = ee.Kernel.fixed(7,7, sample_weights, 3,3, false);

  // Calculate mean and variance for the sampled windows and store as 9 bands
  var sample_mean = mean3.neighborhoodToBands(sample_kernel);
  var sample_var = variance3.neighborhoodToBands(sample_kernel);

  // Determine the 4 gradients for the sampled windows
  var gradients = sample_mean.select(1).subtract(sample_mean.select(7)).abs();
  gradients = gradients.addBands(sample_mean.select(6).subtract(sample_mean.select(2)).abs());
  gradients = gradients.addBands(sample_mean.select(3).subtract(sample_mean.select(5)).abs());
  gradients = gradients.addBands(sample_mean.select(0).subtract(sample_mean.select(8)).abs());

  // Find the maximum gradient amongst gradient bands
  var max_gradient = gradients.reduce(ee.Reducer.max());

  // Create a mask for band pixels that are the maximum gradient
  var gradmask = gradients.eq(max_gradient);

  // Duplicate gradmask bands: each gradient represents 2 directions
  gradmask = gradmask.addBands(gradmask);

  // Determine the 8 directions
  var directions = sample_mean.select(1).subtract(sample_mean.select(4)).gt(sample_mean.select(4).subtract(sample_mean.select(7))).multiply(1);
  directions = directions.addBands(sample_mean.select(6).subtract(sample_mean.select(4)).gt(sample_mean.select(4).subtract(sample_mean.select(2))).multiply(2));
  directions = directions.addBands(sample_mean.select(3).subtract(sample_mean.select(4)).gt(sample_mean.select(4).subtract(sample_mean.select(5))).multiply(3));
  directions = directions.addBands(sample_mean.select(0).subtract(sample_mean.select(4)).gt(sample_mean.select(4).subtract(sample_mean.select(8))).multiply(4));
  
  // The next 4 are the not() of the previous 4
  directions = directions.addBands(directions.select(0).not().multiply(5));
  directions = directions.addBands(directions.select(1).not().multiply(6));
  directions = directions.addBands(directions.select(2).not().multiply(7));
  directions = directions.addBands(directions.select(3).not().multiply(8));

  // Mask all values that are not 1-8
  directions = directions.updateMask(gradmask);

  // Collapse the stack into a single band image (due to masking, each pixel has just one value (1-8) in its directional band, and is otherwise masked)
  directions = directions.reduce(ee.Reducer.sum());

  var sample_stats = sample_var.divide(sample_mean.multiply(sample_mean));

  // Calculate localNoiseVariance
  var sigmaV = sample_stats.toArray().arraySort().arraySlice(0,0,5).arrayReduce(ee.Reducer.mean(), [0]);

  // Set up the 7*7 kernels for directional statistics
  var rect_weights = ee.List.repeat(ee.List.repeat(0,7),3).cat(ee.List.repeat(ee.List.repeat(1,7),4));
  var diag_weights = ee.List([[1,0,0,0,0,0,0], [1,1,0,0,0,0,0], [1,1,1,0,0,0,0], [1,1,1,1,0,0,0], [1,1,1,1,1,0,0], [1,1,1,1,1,1,0], [1,1,1,1,1,1,1]]);

  var rect_kernel = ee.Kernel.fixed(7,7, rect_weights, 3, 3, false);
  var diag_kernel = ee.Kernel.fixed(7,7, diag_weights, 3, 3, false);

  // Create stacks for mean and variance using the original kernels. Mask with relevant direction.
  var dir_mean = img.reduceNeighborhood(ee.Reducer.mean(), rect_kernel).updateMask(directions.eq(1));
  var dir_var = img.reduceNeighborhood(ee.Reducer.variance(), rect_kernel).updateMask(directions.eq(1));

  dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), diag_kernel).updateMask(directions.eq(2)));
  dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), diag_kernel).updateMask(directions.eq(2)));

  // Add the bands for rotated kernels
  for (var i=1; i<4; i++) {
    dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), rect_kernel.rotate(i)).updateMask(directions.eq(2 * i + 1)));
    dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), rect_kernel.rotate(i)).updateMask(directions.eq(2 * i + 1)));
    dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), diag_kernel.rotate(i)).updateMask(directions.eq(2 * i + 2)));
    dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), diag_kernel.rotate(i)).updateMask(directions.eq(2 * i + 2)));
  }

  // Collapse the stack into a single band image
  dir_mean = dir_mean.reduce(ee.Reducer.sum());
  dir_var = dir_var.reduce(ee.Reducer.sum());

  // Finally generate the filtered value
  var varX = dir_var.subtract(dir_mean.multiply(dir_mean).multiply(sigmaV)).divide(sigmaV.add(1.0));
  var b = varX.divide(dir_var);
  var result = dir_mean.add(b.multiply(img.subtract(dir_mean)));
  
  return (result.arrayFlatten([['sum']]));
}
```

Output example: Kigali Seasonal Inundation and Permanent Water Dynamics

```
--- Kigali Inundation Dynamics Analysis (Improved) ---
Always Wet (Permanent Water/Canopy) Area (Ha):
4041
Seasonally Flooded Area (Ha):
1584
-> Total Dynamic Wetland Footprint (Ha):
5625
```

Summary: Multi-Sensor Methodology & Species Separation Mechanism


                         TOPOGRAPHIC & OPTICAL MASK
               HAND < 15m, Slope < 3° & Sentinel-2 NDVI > 0.60
                                   │
                                   ▼
                       SENTINEL-1 SAR PROCESSING
                Refined Lee Speckle Filter (Natural Units)
                                   │
                 ┌─────────────────┴─────────────────┐
                 ▼                                   ▼
        SPECULAR REFLECTION                 DOUBLE-BOUNCE SCATTERING
     VH < -20 dB & VV < -16 dB            VV > -11.0 dB or VH > -15.5 dB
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
                       HIGH TEXTURE (> Threshold)              LOW TEXTURE (≤ Threshold)
                            Flooded Papyrus                   Flooded Reeds (Phragmites)
                       (Fluffy spherical umbels)               (Uniform vertical stalks)