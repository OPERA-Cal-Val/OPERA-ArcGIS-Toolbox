# OPERA ArcGIS Pro Toolbox

<p align="center">
  <a href="https://github.com/OPERA-Cal-Val/OPERA-ArcGIS-Toolbox/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue?style=for-the-badge" alt="License: Apache 2.0"></a>
  <a href="https://github.com/OPERA-Cal-Val/OPERA-ArcGIS-Toolbox/releases/latest"><img src="https://img.shields.io/github/v/release/OPERA-Cal-Val/OPERA-ArcGIS-Toolbox?style=for-the-badge" alt="Latest release"></a>
  <a href="https://pro.arcgis.com"><img src="https://img.shields.io/badge/ArcGIS%20Pro-2C7AC3?style=for-the-badge&logo=arcgis&logoColor=white" alt="ArcGIS Pro"></a>
</p>

## Overview

The OPERA ArcGIS Pro Toolbox lets you download and analyze OPERA surface water (DSWx), surface disturbance (DIST) and radar backscatter (RTC) products directly in ArcGIS Pro. It contains six geoprocessing tools:

| Tool | What it does |
|---|---|
| **OPERA Granule Download** | Downloads DSWx-HLS, DSWx-S1, DIST-ALERT-HLS, DIST-ANN-HLS and RTC-S1 granules from PO.DAAC, LP DAAC and ASF DAAC. |
| **OPERA Granule Filter** | Filters downloaded granules, or granules in the Contents pane, by date range and area of interest. |
| **OPERA Granule Mosaic** | Composites and mosaics DSWx-HLS, DSWx-S1, DIST-ALERT-HLS and DIST-ANN-HLS granules using your class priorities. |
| **OPERA Zonal Statistics** | Calculates pixel count, area and percent area for each class within an area of interest. |
| **OPERA Time Series** | Tracks how the pixel count, area or percent area of each class changes over time within an area of interest. |
| **OPERA Likelihood Analysis** | Calculates, per pixel, how often a selected class occurs across a stack of DSWx-HLS or DSWx-S1 granules. |

📄 For full details on each tool, see the **[Toolbox Documentation (PDF)](Documentation_OPERAArcGISProToolbox_V2_1.pdf)** ([direct download](https://github.com/OPERA-Cal-Val/OPERA-ArcGIS-Toolbox/raw/main/Documentation_OPERAArcGISProToolbox_V2_1.pdf)).

🎥 [Video tutorials](https://www.youtube.com/playlist?list=PLKWlaxzCh8uLAtuqFMQtjbZxqhKI_9fPR) are also available. *These were made for version 1 of the toolbox, which did not include the DIST-ALERT, RTC, Time Series or Likelihood Analysis features.*

### Requirements

- **ArcGIS Pro** with the **Spatial Analyst** extension (needed for the Granule Mosaic, Zonal Statistics, Time Series and Likelihood Analysis tools).
- A free **[NASA Earthdata account](https://urs.earthdata.nasa.gov/)** to download OPERA granules.

## Installation

### Step 1: Download the latest release

On this page, click **Releases** in the right sidebar (or go to the [latest release](https://github.com/OPERA-Cal-Val/OPERA-ArcGIS-Toolbox/releases/latest)). Under **Assets**, click `OPERA_ArcGIS_toolbox_V2_1.zip`.

<p align="center"><img src="images/step1_release.png" width="700" alt="Release page with the toolbox ZIP highlighted under Assets"></p>

### Step 2: Unblock the ZIP file (Windows)

Move the ZIP to a permanent folder, such as `Documents\ArcGIS`. Right-click it, choose **Properties**, check **Unblock**, and click **OK**. This prevents security errors when the tools run.

<p align="center"><img src="images/step2_unblock.png" width="420" alt="File Properties dialog with the Unblock checkbox highlighted"></p>

### Step 3: Extract the ZIP file

Right-click the ZIP and choose **Extract All**. The extracted folder contains the toolbox and its documentation.

<p align="center"><img src="images/step3_extract.png" width="700" alt="Extract All menu option and the extracted folder contents"></p>

### Step 4: Add the toolbox in ArcGIS Pro

Open an ArcGIS Pro project. In the **Catalog** pane, right-click **Toolboxes** and choose **Add Toolbox**. Browse to the extracted folder and select `OPERA_toolbox_V2p1.atbx`.

> [!TIP]
> To make the toolbox available in every project, right-click it in the Catalog pane and choose **Add To Favorites**.

<p align="center"><img src="images/step4_add_toolbox.png" width="600" alt="Catalog pane with Add Toolbox highlighted"></p>

### Step 5: Open a tool

Expand the toolbox in the Catalog pane to see the six tools. Double-click a tool to open it in the **Geoprocessing** pane.

<p align="center"><img src="images/step5_tools.png" width="420" alt="The six OPERA tools listed inside the toolbox"></p>

<p align="center"><img src="images/step5_granule_download.png" width="420" alt="OPERA Granule Download tool open in the Geoprocessing pane"></p>

## Previous versions

Older versions of the toolbox are available on the [Releases page](https://github.com/OPERA-Cal-Val/OPERA-ArcGIS-Toolbox/releases). Installation instructions for v2.0 are [here](https://github.com/OPERA-Cal-Val/OPERA-ArcGIS-Toolbox/blob/v2.0/README.md).
