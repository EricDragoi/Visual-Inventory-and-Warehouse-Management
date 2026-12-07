# VILS · VCS · WMS — Visual Inventory & Warehouse Management System

### 📄 Full Technical Report
👉 **[View the Complete System Development Report (PDF, 14 pages)](./VILS_VCS_WMS_Report_2026.pdf)**

---

> **Note on Source Code Availability (Proprietary / Confidentiality Notice)**  
> This repository serves as an architectural and functional showcase of the **VILS–VCS–WMS** platform, developed for the warehouse operations of **Toyota Material Handling Romania (TMHRO)**.  
>  
> **Why is the source code not included?**  
> - **Proprietary & Commercial IP:** The codebase is part of an active industrial deployment and is protected by confidentiality and intellectual property agreements.  
> - **Operational Security:** Publishing internal API endpoints, camera calibration parameters, PTZ preset configurations, and warehouse infrastructure details would pose security risks to live client operations.  
> - **Data Privacy:** Production datasets, live camera feeds, and internal equipment records cannot be shared publicly.  
>  
> *All architectural diagrams, workflows, and demonstration results are documented in the attached PDF report using approved demonstration captures.*

---

## Overview

In large-scale logistics environments, mobile equipment (forklifts, electric pallet trucks, reach trucks) is constantly relocated, creating a persistent gap between an asset's physical position and its recorded database location.

**VILS–VCS–WMS** bridges this gap by combining **Computer Vision**, **PTZ camera control**, and **automated verification workflows** into a three-tier platform that detects, tracks, identifies, and localizes warehouse equipment in real time.

---

## System Architecture

The platform is decoupled into three interconnected systems:

| System | Role | Core Responsibilities |
| :--- | :--- | :--- |
| **VILS** *(Visual Inventory & Localization System)* | **Observe** | Processes camera feeds, controls PTZ cameras, detects and tracks equipment, estimates ground-contact localization, and decodes visual identifiers (QR / ArUco). |
| **VCS** *(Verification & Communication System)* | **Verify & Route** | Validates VILS observations against historical context, filters uncertain states, coordinates operator requests, and pushes confirmed updates to the WMS. |
| **WMS** *(Warehouse Management System)* | **Use** | Stores equipment records and movement history, displays live locations to operators, and triggers on-demand visual `Check` requests. |

![High-Level Architecture](docs/architecture.png)

---

## Demonstrated Capabilities

The full report documents two end-to-end operational workflows running across VILS, VCS, and WMS:

* **On-Demand Visual Equipment Check:** Operators trigger a `Check` directly from the WMS interface; VILS locates the target via PTZ cameras, confirms identity (`identity_confirmed`), and returns an annotated image with the bounding box.
* **Automatic Location Update:** When VILS detects an identified unit (e.g., `sim-10`, ArUco Marker `9`) in a new warehouse zone (`C1L2` → `C1L3`), VCS validates the observation and automatically updates the WMS record and movement history.

![Equipment Check Demo](docs/equipment_check.png)

*For the complete VILS processing pipeline, before/after WMS records, and development roadmap (multi-camera coordination, OCR fallback, temporal verification), see the **[Full Technical Report (PDF)](./VILS_VCS_WMS_Report_2026.pdf)**.*

---

## Author

**Eric Drăgoi**  
*System Architecture, Computer Vision (VILS), Verification Layer (VCS) & WMS Integration*
