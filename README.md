# 🏰 UAV Photogrammetry and 3D Reconstruction of Trakai Island Castle

### Digital Photogrammetry | Heritage Documentation | 3D Modelling | Geospatial Analysis

**Prepared by:** Swastika Mukherjee  
**Academic Programme:** M.Sc. Geoinformatics  
**Institution:** Adamas University  
**Photogrammetry Software:** Agisoft Metashape  
**Study Area:** Trakai Island Castle, Trakai, Lithuania  
**Dataset Provider:** Esri – Sample Drone Datasets  
**Camera Sensor:** DJI Zenmuse P1  

---

## 1. Project Overview

This project explores UAV-based photogrammetry and three-dimensional reconstruction of Trakai Island Castle, a historic 14th-century fortress located in Trakai, Lithuania.

The project uses aerial imagery obtained from the official Esri Sample Drone Datasets collection. The dataset contains 360 images captured through a crosshatch flight pattern using a DJI Zenmuse P1 sensor.

The primary objective is to process overlapping aerial photographs using Agisoft Metashape and investigate the generation of detailed three-dimensional geospatial products.

The workflow covers image alignment, camera orientation, sparse and dense point cloud reconstruction, 3D mesh generation, texture mapping and elevation modelling. It also incorporates GCP marking and adjustment considerations for improving georeferencing when surveyed ground-control information is available.

The project demonstrates the potential of UAV photogrammetry for digital heritage documentation, architectural visualization and detailed 3D spatial representation.

### Project Preview – Trakai Island Castle

<p align="center">
  <img src="outputs/3d_Model.jpg" width="950" alt="3D Reconstruction of Trakai Island Castle">
</p>

---

## 2. Study Area

**Trakai Island Castle** is situated in Trakai, Lithuania. It is a historic fortress dating back to the 14th century and is located on an island surrounded by lakes.

Its historic architecture and distinctive island setting make it an interesting subject for UAV-based 3D reconstruction and digital heritage documentation.

The project investigates how aerial photographs can be transformed into detailed three-dimensional representations of historic structures.

---

## 3. Dataset Description

The aerial imagery was obtained from the official Esri ArcGIS Reality Sample Drone Datasets collection.

The selected dataset represents a crosshatch UAV flight over Trakai Island Castle.

### Dataset Specifications

| Parameter | Dataset Information |
|---|---|
| Dataset Name | Trakai Island Castle |
| Location | Trakai, Lithuania |
| Historical Period | 14th Century |
| Flight Pattern | Crosshatch |
| Camera Sensor | DJI Zenmuse P1 |
| Image Count | 360 |
| Total Dataset Size | 4.61 GB |
| Data Type | UAV Aerial Imagery |
| Dataset Provider | Esri |
| Suggested 3D Products | 3D Mesh, 3D Point Cloud, Gaussian Splats |

**Official Dataset Source:** [Esri – Sample Drone Datasets](https://www.esri.com/en-us/arcgis/products/arcgis-reality/resources/sample-drone-datasets)

**Related Esri Tutorial:** [Create 3D Products with ArcGIS Drone2Map](https://learn.arcgis.com/en/projects/create-3d-products-with-arcgis-drone2map/)

*Note: The dataset specifications above describe the source imagery. They should not be confused with independently measured processing accuracy or output resolution.*

---

## 4. Project Objectives

- Process high-resolution UAV imagery using Agisoft Metashape.
- Perform image alignment and camera position estimation.
- Generate sparse and dense point clouds.
- Understand GCP marking, coordinate assignment and camera adjustment.
- Reconstruct a detailed 3D mesh of the castle.
- Generate textured three-dimensional models.
- Produce elevation-based geospatial outputs.
- Explore the use of photogrammetry for historic structure documentation.
- Investigate the potential of 3D visualization products such as Gaussian Splats.

---

## 5. Software and Technical Components

| Technology | Application |
|---|---|
| Agisoft Metashape | Photogrammetric image processing |
| DJI Zenmuse P1 | Source camera sensor |
| UAV RGB Imagery | Image-based reconstruction |
| Image Alignment | Camera orientation and feature matching |
| Sparse Point Cloud | Initial 3D reconstruction |
| Dense Point Cloud | Detailed 3D surface representation |
| 3D Mesh | Architectural and surface reconstruction |
| Texture Mapping | Realistic 3D visualization |
| DEM / DSM / DTM | Elevation and terrain modelling |
| GIS | Geospatial analysis and visualization |

---

## 6. Photogrammetric Processing Workflow

The project follows an image-based reconstruction approach, converting overlapping aerial photographs into three-dimensional geospatial information.

### Stage 1 – Image Preparation and Alignment

1. Download and extract the Trakai Island Castle imagery dataset.
2. Import the 360 aerial images into Agisoft Metashape.
3. Review image coverage and image quality.
4. Perform image alignment to identify matching features.
5. Estimate camera positions and orientations.
6. Generate the initial sparse point cloud.

### Stage 2 – GCP Marking and Camera Adjustment

7. Identify suitable Ground Control Points (GCPs), where surveyed control information is available.
8. Mark the corresponding ground locations in multiple overlapping photographs.
9. Assign the surveyed coordinates and appropriate coordinate reference system.
10. Optimize camera alignment using the available GCP information.
11. Examine control-point residuals and assess the quality of the adjustment.

**GCP consideration:** GCP-based adjustment requires surveyed ground-control coordinates. If the dataset is processed without independently surveyed GCPs, this stage should be documented as not performed. Independent checkpoints should be used where available for positional accuracy assessment.

### Stage 3 – Detailed 3D Reconstruction

12. Generate depth maps.
13. Build the dense point cloud.
14. Classify ground and other point categories where appropriate.
15. Construct the 3D mesh.
16. Generate the texture model.

### Stage 4 – Geospatial Product Generation

17. Generate DEM and DSM products where supported by the reconstructed surface.
18. Generate a DTM if suitable ground-point classification is available.
19. Create an orthomosaic.
20. Derive terrain products such as slope, aspect, contour and hillshade where relevant.
21. Review and export the final outputs.

### Methodology Diagram

<p align="center">
  <img src="SCREENSHOTS/02_Photogrammetric_Methodology.png" width="1000" alt="Trakai Island Castle UAV Photogrammetry Workflow">
</p>

---

## 7. Photogrammetric Reconstruction Outputs

### 7.1 Sparse Point Cloud

<p align="center">
  <img src="OUTPUTS/Sprase_Pointcloud.jpg" width="950" alt="Sparse Point Cloud of Trakai Island Castle">
</p>

The sparse point cloud represents the initial three-dimensional reconstruction created from matched features in the aligned photographs.

### 7.2 Dense Point Cloud

<p align="center">
  <img src="OUTPUTS/Dense_Pointcloud.jpg" width="950" alt="Dense Point Cloud of Trakai Island Castle">
</p>

The dense point cloud provides a more detailed representation of the castle and its surrounding surface.

### 7.3 3D Mesh Reconstruction

<p align="center">
  <img src="OUTPUTS/3d_Model.jpg" width="950" alt="3D Mesh Reconstruction of Trakai Island Castle">
</p>

The 3D mesh represents the reconstructed geometry of the structure and its visible surroundings.

### 7.4 Textured 3D Model

The texture model combines reconstructed geometry with image-derived surface information to provide a realistic three-dimensional visualization.

---

## 8. Elevation and Terrain Products

### 8.1 DEM / DSM

<p align="center">
  <img src="OUTPUTS/DEM_DSM.jpg" width="950" alt="Digital Elevation and Surface Model">
</p>

Elevation products represent the height characteristics of the reconstructed surface.

### 8.2 Digital Terrain Model

<p align="center">
  <img src="OUTPUTS/DTMpng.jpg" width="950" alt="Digital Terrain Model">
</p>

The DTM represents the ground surface and requires suitable ground-point classification.

### 8.3 Orthomosaic

<p align="center">
  <img src="OUTPUTS/Ortomosaic.jpg" width="950" alt="Trakai Island Castle UAV Orthomosaic">
</p>

The orthomosaic provides a georeferenced aerial image representation of the study area.

### 8.4 Slope Map

<p align="center">
  <img src="OUTPUTS/slope_map.jpg" width="950" alt="Slope Analysis">
</p>

Slope analysis represents the inclination of the reconstructed terrain.

### 8.5 Aspect Map

<p align="center">
  <img src="OUTPUTS/Aspect.jpg" width="950" alt="Aspect Analysis">
</p>

Aspect analysis identifies the directional orientation of terrain surfaces.

### 8.6 Contour Map

<p align="center">
  <img src="OUTPUTS/Contour_Map.jpg" width="950" alt="Contour Map">
</p>

Contour lines represent equal elevation values and help visualize surface variation.

### 8.7 Hillshade

<p align="center">
  <img src="OUTPUTS/Hillshading.jpg" width="950" alt="Hillshade Visualization">
</p>

Hillshade provides a shaded-relief visualization of the terrain.

---

## 9. Suggested Advanced 3D Products

According to Esri, the Trakai Island Castle dataset is suitable for generating three major 3D products:

| Suggested Product | Purpose |
|---|---|
| 3D Mesh | Detailed reconstruction of architectural structures |
| 3D Point Cloud | Three-dimensional representation of image-derived features |
| Gaussian Splats | Photorealistic 3D scene representation |

These are suggested products from the dataset provider. Their inclusion as completed project outputs should depend on whether they have actually been generated.

---

## 10. Applications

- Digital documentation of historic architecture.
- Cultural heritage preservation and visualization.
- UAV-based surveying and mapping.
- Three-dimensional architectural reconstruction.
- Historical structure inspection.
- Geospatial visualization and spatial measurement.
- 3D modelling for tourism and virtual exploration.
- GIS-based documentation and planning.

---

## 11. Limitations and Quality Considerations

- Reconstruction quality depends on image overlap, sharpness and camera geometry.
- Complex architectural surfaces may create occlusions or incomplete reconstruction.
- GCP adjustment requires surveyed coordinates and reliable image identification.
- Independent checkpoints are recommended for accuracy assessment.
- DTM generation depends on the availability and quality of ground-classified points.
- Elevation products should be checked for coordinate-system consistency.
- Gaussian Splat generation requires a suitable processing workflow and should not be assumed to be an automatic Metashape output.

---

## 12. Repository Structure

```text
Trakai-Island-Castle-Photogrammetry/
│
├── README.md
│
├── DATA/
│   └── Dataset_Information.md
│
├── SCREENSHOTS/
│   ├── 01_Metashape_Project_Overview.png
│   └── 02_Photogrammetric_Methodology.png
│
├── OUTPUTS/
│   ├── 3d_Model.jpg
│   ├── Sprase_Pointcloud.jpg
│   ├── Dense_Pointcloud.jpg
│   ├── Ortomosaic.jpg
│   ├── DEM_DSM.jpg
│   ├── DTMpng.jpg
│   ├── slope_map.jpg
│   ├── Aspect.jpg
│   ├── Contour_Map.jpg
│   └── Hillshading.jpg
│
└── DOCUMENTATION/
    └── Processing_Details.pdf
```

*Update the image paths and filenames if your final repository uses different names. Include only outputs that have actually been generated.*

---

## 13. Dataset Attribution

**Dataset Provider:** Esri – ArcGIS Reality Sample Drone Datasets.

**Selected Dataset:** Trakai Island Castle, Lithuania.

**Original Dataset Page:**  
https://www.esri.com/en-us/arcgis/products/arcgis-reality/resources/sample-drone-datasets

The original drone imagery is credited in Esri's related tutorial to HNIT-BALTIC, Lithuania. Please retain the original dataset provider's attribution and comply with its applicable usage terms.

---

## 14. Author

**Swastika Mukherjee**  
M.Sc. Geoinformatics  
Adamas University

**Technical Interests:** UAV Photogrammetry | GIS | Remote Sensing | Agisoft Metashape | 3D Reconstruction | Digital Heritage | GeoAI

**LinkedIn:** [Swastika Mukherjee](https://www.linkedin.com/in/swastika-mukherjee-27573b367/)

---

*This project demonstrates the application of UAV photogrammetry and three-dimensional geospatial modelling for the digital representation of Trakai Island Castle, Lithuania.*
