 The current code can directly derive "seasonal inundation dynamics". The script contains the exact processing pipeline required to map surface water and inundation in Kigali. It has the following main components for a seasonal analysis:

**Study Area Masking:** It is configured to isolate and extract data specifically for any province in Rwanda (e.g. Umujyi wa Kigali).

**Advanced Radar Filtering:** It includes a robust Refined Lee speckle filter. SAR (Sentinel-1) imagery is highly prone to "speckle" (noise), and this filtering block is critical to clean the images before calculating seasonal water changes.

**Water & Flood Classification Thresholds:** The code utilizes backscatter intensity thresholds (comparing pre-filtered images against `-20 dB`) to differentiate between dry land, flooded areas, and permanent water bodies. This thresholding logic is the core mechanism used to identify seasonal water expansion.

**Statistical Area Calculation:** It features the geometry-based area calculation (`reduceRegion` with `ee.Reducer.sum()`) to measure the exact extent of inundation in hectares. This can be used to track how many hectares of Kigali are flooded month-by-month.

A seasonal dynamics tool was built by:

1. **Expand the Date Filters:** Define date ranges that cover entire seasons (e.g., Kigali's rainy seasons vs. dry seasons).

2. **Apply Image Collections Mapping:** Instead of manually selecting a single "before" and "after" image, we write a function to map the `dB` thresholding and speckle-filtering steps over an entire year of Sentinel-1 imagery.

3. **Calculate Water Frequency:** Count how often a specific pixel is classified as water across a seasonal image collection to map permanent water versus seasonal wetlands (where water only appears during rainy months).


The Google Earth Engine (GEE) script is designed to loop through seasonal date ranges for Kigali.

**How the Modified Script Works:**

1. **Seasonal Climatology Setup:** It defines the four main seasons of Kigali (using 2020 as an example year):
   - **Short Dry Season:** January to February
   - **Long Wet Season:** March to May
   - **Long Dry Season:** June to August
   - **Short Wet Season:** September to December

2. **Temporal Aggregation (`.median()`):** Instead of taking single daily image collections (which can be heavily impacted by random temporal noise or passing storms), the loop uses `.median()` over each seasonal collection. This establishes a clean, representative backscatter baseline for that season.

3. **Automated Iteration:** It loops through each defined season, clips the imagery to Kigali (`Umujyi wa Kigali`), runs the conversion and speckle filtering pipeline, isolates surface water using your `-20 dB` threshold, and outputs the final area in hectares to the console.

4. **Distinct Map Layers:** Each season is loaded onto the map using a distinct color (ranging from Light Blue to Dark Blue), keeping them unchecked by default so you can toggle and compare them cleanly.

```python
// =========================================================================
// Kigali Seasonal Inundation Dynamics - Google Earth Engine Script
// Adapted from: Flood Inundation Mapping of Kigali via Sentinel-1 SAR Code
// =========================================================================

// 1. Define Kigali Study Area
var dt = table.filter(ee.Filter.eq('NAME_1', 'Umujyi wa Kigali'));

// 2. Load and Filter Sentinel-1 GRD Collection
var collection = ee.ImageCollection('COPERNICUS/S1_GRD')
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VH'))
  .filter(ee.Filter.eq('instrumentMode', 'IW'))
  .filter(ee.Filter.or(ee.Filter.eq('orbitProperties_pass', 'DESCENDING'), ee.Filter.eq('orbitProperties_pass', 'ASCENDING')));

// 3. Define Seasonal Date Ranges for Kigali (Example Year: 2020)
var seasons = [
  {name: '1_Short_Dry_Season_2020', start: '2020-01-01', end: '2020-02-29'},
  {name: '2_Long_Wet_Season_2020', start: '2020-03-01', end: '2020-05-31'},
  {name: '3_Long_Dry_Season_2020', start: '2020-06-01', end: '2020-08-31'},
  {name: '4_Short_Wet_Season_2020', start: '2020-09-01', end: '2020-12-31'}
];

// Center Map on Kigali
Map.centerObject(dt);

// 4. Loop Through Each Season to Analyze Inundation Dynamics
seasons.forEach(function(season) {
  // Filter collection by date and study area bounds
  var seasonal_col = collection.filter(ee.Filter.date(season.start, season.end)).filterBounds(dt);

  // Select VH band, calculate median baseline to filter out temporal noise, and clip to study area
  var seasonal_img = seasonal_col.select('VH').median().clip(dt);

  // Apply Speckle Filtering & Conversion using helper functions
  var seasonal_filtered = ee.Image(toDB(RefinedLee(toNatural(seasonal_img))));

  // Classify water bodies (threshold VH backscatter < -20 dB)
  var water = [seasonal_filtered.lt](http://seasonal_filtered.lt/)(-20);
  var water_mask = water.updateMask(water.eq(1));

  // Define custom seasonal palette colors for visualization
  var colors = {
    '1_Short_Dry_Season_2020': 'LightBlue',
    '2_Long_Wet_Season_2020': 'Blue',
    '3_Long_Dry_Season_2020': 'Cyan',
    '4_Short_Wet_Season_2020': 'DarkBlue'
  };
  var col = colors[[season.name](http://season.name/)] || 'Blue';

  // Add Seasonal Layer to map (hidden by default so layers don't overlap all at once)
  Map.addLayer(water_mask, {palette: [col]}, [season.name](http://season.name/) + '_Water_Body', false);

  // Calculate Seasonal Surface Water Area (Ha)
  var stats = water_mask.multiply(ee.Image.pixelArea()).reduceRegion({
    reducer: ee.Reducer.sum(),
    geometry: dt,
    scale: 10,
    maxPixels: 1e13,
    tileScale: 16
  });

  // Print results to the console
  var water_area = ee.Number(stats.get('sum')).divide(10000).round();
  print([season.name](http://season.name/) + ' - Surface Water Area (Ha):', water_area);
});

// #########################################################################
// Helper Functions (Conversion & Speckle Filtering)
// NOTE: Make sure to keep your full 'RefinedLee' function definition intact
// from your original script below.
// #########################################################################

function toNatural(img) {
  return ee.Image(10.0).pow(img.select(0).divide(10.0));
}

function toDB(img) {
  return ee.Image(img).log10().multiply(10.0);
}

// by Guido Lemoine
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

  // And find the maximum gradient amongst gradient bands
  var max_gradient = gradients.reduce(ee.Reducer.max());

  // Create a mask for band pixels that are the maximum gradient
  var gradmask = gradients.eq(max_gradient);

  // duplicate gradmask bands: each gradient represents 2 directions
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

  // "collapse" the stack into a singe band image (due to masking, each pixel has just one value (1-8) in it's directional band, and is otherwise masked)
  directions = directions.reduce(ee.Reducer.sum());  

  //var pal = ['ffffff','ff0000','ffff00', '00ff00', '00ffff', '0000ff', 'ff00ff', '000000'];
  //Map.addLayer(directions.reduce(ee.Reducer.sum()), {min:1, max:8, palette: pal}, 'Directions', false);

  var sample_stats = sample_var.divide(sample_mean.multiply(sample_mean));

  // Calculate localNoiseVariance
  var sigmaV = sample_stats.toArray().arraySort().arraySlice(0,0,5).arrayReduce(ee.Reducer.mean(), [0]);

  // Set up the 7*7 kernels for directional statistics
  var rect_weights = ee.List.repeat(ee.List.repeat(0,7),3).cat(ee.List.repeat(ee.List.repeat(1,7),4));

  var diag_weights = ee.List([[1,0,0,0,0,0,0], [1,1,0,0,0,0,0], [1,1,1,0,0,0,0],
    [1,1,1,1,0,0,0], [1,1,1,1,1,0,0], [1,1,1,1,1,1,0], [1,1,1,1,1,1,1]]);

  var rect_kernel = ee.Kernel.fixed(7,7, rect_weights, 3, 3, false);
  var diag_kernel = ee.Kernel.fixed(7,7, diag_weights, 3, 3, false);

  // Create stacks for mean and variance using the original kernels. Mask with relevant direction.
  var dir_mean = img.reduceNeighborhood(ee.Reducer.mean(), rect_kernel).updateMask(directions.eq(1));
  var dir_var = img.reduceNeighborhood(ee.Reducer.variance(), rect_kernel).updateMask(directions.eq(1));

  dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), diag_kernel).updateMask(directions.eq(2)));
  dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), diag_kernel).updateMask(directions.eq(2)));

  // and add the bands for rotated kernels
  for (var i=1; i<4; i++) {
    dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), rect_kernel.rotate(i)).updateMask(directions.eq(2*i+1)));
    dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), rect_kernel.rotate(i)).updateMask(directions.eq(2*i+1)));
    dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), diag_kernel.rotate(i)).updateMask(directions.eq(2*i+2)));
    dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), diag_kernel.rotate(i)).updateMask(directions.eq(2*i+2)));
  }

  // "collapse" the stack into a single band image (due to masking, each pixel has just one value in it's directional band, and is otherwise masked)
  dir_mean = dir_mean.reduce(ee.Reducer.sum());
  dir_var = dir_var.reduce(ee.Reducer.sum());

  // A finally generate the filtered value
  var varX = dir_var.subtract(dir_mean.multiply(dir_mean).multiply(sigmaV)).divide(sigmaV.add(1.0));

  var b = varX.divide(dir_var);

  var result = dir_mean.add(b.multiply(img.subtract(dir_mean)));
  return(result.arrayFlatten([['sum']]));
}
```

## `"Always Wet" vs. "Seasonally Flooded"` zones as distinct colors on my map

To automatically separate and map `"Always Wet" (permanent)` and `"Seasonally Flooded"` water dynamics in Kigali, we use a highly robust geospatial technique called `Water Frequency Mapping`.

**How the GEE Logic Works (Frequency Summation)**

Instead of just overlaying separate seasonal layers, the script converts each season's water classification into a binary raster:

- **1** if a pixel is classified as water (backscatter \(< -20\text{ dB}\))
- **0** if a pixel is dry land

By summing these four binary seasonal layers together, every pixel in Kigali receives a value from **0** to **4** representing its annual water frequency:

  - 1. **Always Wet (Permanent Water) = Value of 4:** Pixels classified as water in all four seasons. This captures stable river systems like the Nyabarongo River and permanent wetlands.
  - 2. **Seasonally Flooded = Value of 1, 2, or 3:** Pixels that are classified as water in some seasons but dry in others. This isolates the dynamic agricultural floodplains and flood-prone valley systems.
  - 3. **Always Dry = Value of 0:** Land that never experiences surface water.

```python
// =========================================================================
// Kigali Seasonal Inundation Dynamics - Version 3 (FIXED)
// Maps "Always Wet" (Permanent) vs "Seasonally Flooded" zones in Kigali
// Resolves: Dictionary does not contain key: 'sum' error
// =========================================================================

// 1. Define Kigali Study Area
var dt = table.filter(ee.Filter.eq('NAME_1', 'Umujyi wa Kigali'));

// 2. Load and Filter Sentinel-1 GRD Collection
var collection = ee.ImageCollection('COPERNICUS/S1_GRD')
  .filter(ee.Filter.listContains('transmitterReceiverPolarisation', 'VH'))
  .filter(ee.Filter.eq('instrumentMode', 'IW'))
  .filter(ee.Filter.or(ee.Filter.eq('orbitProperties_pass', 'DESCENDING'), ee.Filter.eq('orbitProperties_pass', 'ASCENDING')));

// 3. Define Seasonal Date Ranges for Kigali (Year: 2020)
var seasons = [
  {name: '1_Short_Dry_Season_2020', start: '2020-01-01', end: '2020-02-29'},
  {name: '2_Long_Wet_Season_2020', start: '2020-03-01', end: '2020-05-31'},
  {name: '3_Long_Dry_Season_2020', start: '2020-06-01', end: '2020-08-31'},
  {name: '4_Short_Wet_Season_2020', start: '2020-09-01', end: '2020-12-31'}
];

// Center Map on Kigali
Map.centerObject(dt);

// Initialize a blank image to accumulate water frequency (how many seasons a pixel is wet)
// FIXED: We explicitly rename this band to 'sum' to match your original script's band tracking structure
var water_frequency = ee.Image.constant(0).rename('sum').clip(dt);

// 4. Loop Through Each Season to Analyze Inundation
seasons.forEach(function(season) {
  // Filter collection by date and study area bounds
  var seasonal_col = collection.filter(ee.Filter.date(season.start, season.end)).filterBounds(dt);
  
  // Select VH band, calculate median baseline, and clip to study area
  var seasonal_img = seasonal_col.select('VH').median().clip(dt);
  
  // Apply Speckle Filtering & Conversion using helper functions
  var seasonal_filtered = ee.Image(toDB(RefinedLee(toNatural(seasonal_img))));
  
  // Classify water bodies (threshold VH backscatter < -20 dB)
  var water = [seasonal_filtered.lt](http://seasonal_filtered.lt/)(-20);
  
  // Accumulate the binary water layers across seasons
  water_frequency = water_frequency.add(water);
  
  // Also add the raw seasonal layers to the map (hidden by default)
  var water_mask = water.updateMask(water.eq(1));
  Map.addLayer(water_mask, {palette: ['LightBlue']}, [season.name](http://season.name/) + '_Water_Raw', false);
});

// 5. Intersect Seasonal Layers to Classify Water Dynamics
// Since we have 4 seasons, water_frequency has values 0 to 4:
// - 4: Classified as water in ALL 4 seasons (Always Wet / Permanent Water)
// - 1, 2, or 3: Classified as water in SOME but not all seasons (Seasonally Flooded)
var always_wet = water_frequency.eq(4);
var seasonally_flooded = water_frequency.gte(1).and([water_frequency.lt](http://water_frequency.lt/)(4));

// Apply masks to isolate the pixels
// FIXED: We append .rename('sum') here to guarantee that reduceRegion outputs the 'sum' key
var always_wet_mask = always_wet.updateMask(always_wet.eq(1)).rename('sum');
var seasonal_mask = seasonally_flooded.updateMask(seasonally_flooded.eq(1)).rename('sum');

// 6. Visualize the Classified Dynamics
// Map "Always Wet" as Deep Blue and "Seasonally Flooded" as Amber/Orange
Map.addLayer(always_wet_mask, {palette: ['#00008B']}, 'Always Wet (Permanent Water)', true);
Map.addLayer(seasonal_mask, {palette: ['#FF8C00']}, 'Seasonally Flooded', true);

// 7. Calculate and Print Areas (Ha)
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

print('--- Kigali Inundation Dynamics Analysis ---');
print('Always Wet (Permanent Water) Area (Ha):', always_wet_area);
print('Seasonally Flooded Area (Ha):', seasonal_area);

// 8. Create a Legend on the Map for Professional Polish
var legend = ui.Panel({
  style: {
    position: 'bottom-left',
    padding: '8px 15px'
  }
});

var legendTitle = ui.Label({
  value: 'Water Dynamics Legend',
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

legend.add(makeRow('#00008B', 'Always Wet (Permanent Water)'));
legend.add(makeRow('#FF8C00', 'Seasonally Flooded'));

Map.add(legend);

// 9. Create a Title on the Map
var title = ui.Panel({
  style: {
    position: 'top-center',
    padding: '8px 15px'
  }
});

var mapTitle = ui.Label({
  value: 'Kigali Seasonal Inundation & Permanent Water Dynamics (2020)',
  style: {
    fontWeight: 'bold',
    fontSize: '16px',
    margin: '0 0 4px 0',
    padding: '0'
  }
});
title.add(mapTitle);
Map.add(title);

// #########################################################################
// Helper Functions (Conversion & Speckle Filtering)
// #########################################################################

function toNatural(img) { 
  return ee.Image(10.0).pow(img.select(0).divide(10.0)); 
}

function toDB(img) { 
  return ee.Image(img).log10().multiply(10.0); 
}

//Apllying a Refined Lee Speckle filter as coded in the SNAP 3.0 S1TBX:

//https://github.com/senbox-org/s1tbx/blob/master/s1tbx-op-sar-processing/src/main/java/org/esa/s1tbx/sar/gpf/filtering/SpeckleFilters/RefinedLee.java
//Adapted by Guido Lemoine


// by Guido Lemoine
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

  // And find the maximum gradient amongst gradient bands
  var max_gradient = gradients.reduce(ee.Reducer.max());

  // Create a mask for band pixels that are the maximum gradient
  var gradmask = gradients.eq(max_gradient);

  // duplicate gradmask bands: each gradient represents 2 directions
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

  // "collapse" the stack into a singe band image (due to masking, each pixel has just one value (1-8) in it's directional band, and is otherwise masked)
  directions = directions.reduce(ee.Reducer.sum());  

  //var pal = ['ffffff','ff0000','ffff00', '00ff00', '00ffff', '0000ff', 'ff00ff', '000000'];
  //Map.addLayer(directions.reduce(ee.Reducer.sum()), {min:1, max:8, palette: pal}, 'Directions', false);

  var sample_stats = sample_var.divide(sample_mean.multiply(sample_mean));

  // Calculate localNoiseVariance
  var sigmaV = sample_stats.toArray().arraySort().arraySlice(0,0,5).arrayReduce(ee.Reducer.mean(), [0]);

  // Set up the 7*7 kernels for directional statistics
  var rect_weights = ee.List.repeat(ee.List.repeat(0,7),3).cat(ee.List.repeat(ee.List.repeat(1,7),4));

  var diag_weights = ee.List([[1,0,0,0,0,0,0], [1,1,0,0,0,0,0], [1,1,1,0,0,0,0], 
    [1,1,1,1,0,0,0], [1,1,1,1,1,0,0], [1,1,1,1,1,1,0], [1,1,1,1,1,1,1]]);

  var rect_kernel = ee.Kernel.fixed(7,7, rect_weights, 3, 3, false);
  var diag_kernel = ee.Kernel.fixed(7,7, diag_weights, 3, 3, false);

  // Create stacks for mean and variance using the original kernels. Mask with relevant direction.
  var dir_mean = img.reduceNeighborhood(ee.Reducer.mean(), rect_kernel).updateMask(directions.eq(1));
  var dir_var = img.reduceNeighborhood(ee.Reducer.variance(), rect_kernel).updateMask(directions.eq(1));

  dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), diag_kernel).updateMask(directions.eq(2)));
  dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), diag_kernel).updateMask(directions.eq(2)));

  // and add the bands for rotated kernels
  for (var i=1; i<4; i++) {
    dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), rect_kernel.rotate(i)).updateMask(directions.eq(2*i+1)));
    dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), rect_kernel.rotate(i)).updateMask(directions.eq(2*i+1)));
    dir_mean = dir_mean.addBands(img.reduceNeighborhood(ee.Reducer.mean(), diag_kernel.rotate(i)).updateMask(directions.eq(2*i+2)));
    dir_var = dir_var.addBands(img.reduceNeighborhood(ee.Reducer.variance(), diag_kernel.rotate(i)).updateMask(directions.eq(2*i+2)));
  }

  // "collapse" the stack into a single band image (due to masking, each pixel has just one value in it's directional band, and is otherwise masked)
  dir_mean = dir_mean.reduce(ee.Reducer.sum());
  dir_var = dir_var.reduce(ee.Reducer.sum());

  // A finally generate the filtered value
  var varX = dir_var.subtract(dir_mean.multiply(dir_mean).multiply(sigmaV)).divide(sigmaV.add(1.0));

  var b = varX.divide(dir_var);

  var result = dir_mean.add(b.multiply(img.subtract(dir_mean)));
  return(result.arrayFlatten([['sum']]));
}

```