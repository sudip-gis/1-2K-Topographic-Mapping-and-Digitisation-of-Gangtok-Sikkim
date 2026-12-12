# 1:2K Topographic Mapping and Digitisation of Gangtok, Sikkim

![Gangtok Study Area](Images/Study_Area.png.png)

## 📌 Project Overview

This project focuses on **1:2,000 scale topographic mapping and spatial data digitisation of Gangtok, Sikkim**, under the Naksha project initiative.

The project involved the digitisation of spatial features from high-resolution drone-derived imagery into a structured File Geodatabase (GDB), following the technical guidelines provided by the National Institute of Geo-informatics Science and Technology (NIGST), Hyderabad.

The mapping area was divided into multiple grids for collaborative digitisation. My assigned work focused on **Grid Q22**, covering a portion of the Gangtok urban area.

## 🎯 Project Objectives

- To prepare large-scale topographic spatial datasets using high-resolution drone imagery.
- To identify and digitise geographical features from aerial imagery.
- To organise spatial features into a structured geodatabase.
- To maintain attribute accuracy and spatial data integrity.
- To migrate digitised features from the Version 1 schema to the revised Version 2 schema.

## 📍 Study Area

- **Location:** Gangtok, Sikkim, India
- **Mapping Scale:** 1:2,000
- **Assigned Grid:** Q22
- **Base Data:** High-resolution drone imagery
- **Parent Initiative:** Naksha Project

![Study Area](images/01_study_area.png)

## 🛰️ Data Sources

1. **Drone Imagery:** High-resolution aerial imagery acquired under the Naksha project, used as the primary reference for feature identification and digitisation.
2. **Geodatabase (GDB):** Structured geodatabases supplied by NIGST Hyderabad, containing predefined feature datasets and feature classes.
3. **Digitisation Guidelines:** Technical manual defining feature capture standards, attribute schemas, symbology and topology rules.

![Drone Imagery](images/03_drone_imagery.png)

## ⚙️ Project Workflow

The project followed a systematic workflow, starting with drone imagery acquisition and ending with the completion and validation of digitised spatial datasets.

![Project Workflow](images/02_project_workflow.png)

### 1. Workspace Preparation

- Loaded the project geodatabase into ArcGIS Pro.
- Added drone imagery as the reference layer.
- Configured the editing workspace and appropriate feature classes.
- Set snapping and topology settings according to the digitisation guidelines.

### 2. Spatial Feature Digitisation

Performed heads-up digitisation by tracing visible geographical features from high-resolution drone imagery.

The feature categories included:

- Buildings and built-up areas.
- Roads and transportation networks.
- Drainage and water bodies.
- Vegetation and open land.
- Administrative and boundary features.

![Digitisation Process](images/06_digitisation.png)

### 3. Geodatabase Management

Worked with structured geodatabase feature datasets and feature classes.

Managed spatial features and their associated attributes according to the prescribed schema, attribute domains and coded values.

![Geodatabase Structure](images/04_geodatabase_structure.png)

### 4. Grid-Based Mapping

The Gangtok mapping area was divided into multiple grids to distribute digitisation work among team members.

My assigned grid was **Q22**, covering residential structures, road networks, drainage features and different land-cover classes.

![Grid Q22](images/05_grid_Q22.png)

### 5. Geodatabase Schema Migration (Version 1 to Version 2)

During the project, the geodatabase schema was revised by NIGST Hyderabad.

The updated Version 2 schema introduced modifications to feature class names, attribute fields, domain values and feature dataset organisation.

To accommodate these changes, a Python-based migration approach using ArcPy was adopted.

The migration process involved:

1. Reading existing digitised features from Version 1 feature classes.
2. Mapping old attribute fields and domain values to their corresponding Version 2 equivalents.
3. Transferring the transformed features into the target Version 2 feature classes.
4. Validating migrated features through attribute checks and spatial verification.

![Version 2 Schema](images/07_schema_version2.png)

![ArcPy Migration Code](images/08_arcpy_migration_code.png)

### 6. Topology Validation and Final Digitisation

After migrating to Version 2, digitisation of Grid Q22 was completed using the updated schema.

Topology checks were performed to identify and correct spatial errors, including:

- Gaps
- Overlaps
- Self-intersections

The final spatial datasets were checked for attribute consistency and spatial integrity before submission.

![Migration Workflow](images/09_migration_workflow.png)

![Final Digitisation](images/10_final_digitisation.png)

## 💻 Software and Technologies

| Software / Technology | Purpose |
|---|---|
| ArcGIS Pro | Spatial data digitisation and geodatabase management |
| Python | Data processing and migration scripting |
| ArcPy | Geodatabase feature migration and automation |
| File Geodatabase (GDB) | Structured spatial data storage |

## 🛠️ Key Skills Demonstrated

- Large-scale Topographic Mapping
- Heads-up Digitisation
- Drone Image Interpretation
- Geodatabase Management
- Feature Class Management
- Attribute Data Management
- Topology Validation
- Python and ArcPy
- Spatial Data Quality Control

## 📌 Project Outcome

Successfully completed the digitisation of the assigned Grid Q22 using the revised Version 2 geodatabase schema. The final spatial datasets were subjected to attribute and topology validation before submission.

## 👨‍💻 Project Information

**Project:** 1:2K Topographic Mapping and Digitisation of Gangtok

**Study Area:** Gangtok, Sikkim, India

**Assigned Grid:** Q22

**Mapping Scale:** 1:2,000

**Domain:** Geographic Information System (GIS) and Remote Sensing

---

*This repository documents the project workflow, selected technical illustrations and my contribution to the Gangtok 1:2K mapping project.*
