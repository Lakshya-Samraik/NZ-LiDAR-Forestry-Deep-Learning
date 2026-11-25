# -NZ-LiDAR-Forestry-Deep-Learning
Automated forestry analytics and canopy extraction pipeline utilizing high-resolution airborne LiDAR data and deep learning point cloud segmentation in ArcGIS Pro

# 📌 Project Overview
This repository details the development and deployment of an end-to-end spatial data engineering and automated deep learning classification pipeline. Utilizing high-resolution airborne LiDAR data sourced from OpenTopography, this project automates the segmentation of complex terrain points from dense forest vegetation canopies. The final pipeline successfully processes 3D point cloud layers, transitions the outputs into high-performance 2D vector layouts, and extracts critical physical environmental metrics to assist in forest asset monitoring, fuel-load hazard assessments, and localized carbon auditing workflows.

---

## 🛠️ Core Toolkit & Technologies
*   **GIS Engine:** Esri ArcGIS Pro 3.x
*   **Compute Architecture:** CUDA-enabled GPU Acceleration
*   **Deep Learning Models:** Esri's Pre-trained Forestry Point Classification Neural Network
*   **Spatial Framework:** NZGD2000 / New Zealand Transverse Mercator 2000 (EPSG:2193)
*   **Data Sourcing:** OpenTopography (Airborne Point Cloud Datasets)

*   ## 💻 Technical Workflow & Implementation

### 1. Data Harvesting & Environment Preparation
*   Harvested raw 3D airborne LiDAR point clouds (`.las` / `.lasd` container layers) along with study boundary Area of Interest (AOI) spatial shapefiles.
*   Configured the regional spatial reference coordinate frame to **NZGD2000 / New Zealand Transverse Mercator 2000** to ensure absolute geometric accuracy across the New Zealand landscape.
*   Optimized the ArcGIS Pro geoprocessing environment by switching system processors to leverage dedicated local **GPU compute clusters** for high-velocity deep learning point extraction.

### 2. Deep Learning 3D Point Classification
*   Executed the **Classify Las Using Deep Learning** architecture framework using Esri's pre-trained deep learning package.
*   The trained neural network segmented millions of unclassified 3D laser returns, explicitly separating **Bare Earth Ground (Class 2)** features from dense **High Vegetation Canopy (Class 5)**.

### 3. Surface Rasterization & Geodatabase Engineering
*   Applied **LAS Point Statistics As Raster** routines at a precise **1-meter cell resolution** to bridge the processing gap between 3D points and 2D surfaces.
*   Generated a high-fidelity **Digital Elevation Model (DEM)** by isolation of ground returns using an `Average` cell assignment, alongside a **Digital Surface Model (DSM)** capturing canopy peaks using a `Maximum` return filter.
*   Constructed a **Canopy Height Model (CHM)** by executing pixel-by-pixel map algebra equations within the **Raster Calculator**:
    \[\text{CHM} = \text{DSM} - \text{DEM}\]

### 4. Vector Transformation & Topological Optimization
*   Converted structural canopy surfaces into standalone 2D feature shapes via the **Raster to Polygon** tool workspace.
*   Executed targeted geodatabase SQL attribute queries (`Shape_Area < 10`) to filter out micro-polygon noise fragments, rogue raster artifacts, and edge processing anomalies. 
*   This structural simplification streamlined spatial geometry layers, permanently optimized layout rendering speeds, and produced clear, publication-grade cartographic boundaries.

---

## 📊 Quantitative Deliverables & Key Metrics
By running summary statistical scripts directly inside the optimized vector geodatabase table layout, the project successfully quantified the following core physical deliverables:

*   **Total Delineated Canopy Coverage:** Exactly **3.70 Square Kilometers** (3,703,763 m²) of dense forest area within the active square AOI.
*   **Maximum Vertical Canopy Height:** Isolated peak tree crown structures reaching an absolute height of **31.78 Meters** above the bare-earth terrain surface.

---
