<div align="center">

<img src="Earthquake_Sim.png" alt="Earthquake Simulation Cover" width="460" />

# Earthquake Simulation

**An interactive 3D earthquake awareness, preparedness, and survival simulation built with Unreal Engine 5.4.**

![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-5.4-0E1128?style=for-the-badge&logo=unrealengine&logoColor=white)
![Blueprints](https://img.shields.io/badge/Blueprints-Visual%20Scripting-1E88E5?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%20(DX12)-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Status](https://img.shields.io/badge/Repository-Showcase%20%2F%20Portfolio-2EA44F?style=for-the-badge)

</div>

---

## About the Project

**Earthquake Simulation** is a 3D educational simulation developed in **Unreal Engine 5.4** that teaches players how to prepare for, react during, and respond after an earthquake.

Instead of passive slides or text-only guides, the simulation places the player inside interactive residential and urban environments. Through a structured 3-stage gameplay loop, players identify household hazards, follow mission objectives, react to dynamic earthquake events, and learn life-saving habits through hands-on interaction and integrated educational media.

> **Note:** This repository serves as a **portfolio showcase**. Source files and project assets are kept private.

---

## Gameplay & Core Mechanics

### 1. Three-Stage Progression (`Aşama 1 – 3`)
- **Stage-Based Flow:** Guides the player sequentially through pre-quake preparation, active earthquake response, and post-quake actions.
- **Live HUD & Progress Tracking:** Custom UMG progress bars (`Bar_Progres`, `Bar_Progres_Deprem`) and mission checklists (`Görev`) track player completion in real time.

### 2. Interactive Environment & Hazard Identification
- Players explore an indoor house environment (`Ev`) and an urban city level (`Şehir`), interacting with everyday objects via dedicated Blueprints and event prompts:
  - **Household & Structural Objects:** Wardrobe (`BP_Gardırop`), Refrigerator (`BP_BuzDolobı`), Mirror (`BP_Ayna`), TV (`BP_Tv`), PC (`BP_Pc`), Piano (`BP_Piyano`), Bed (`BP_Yatak`), Bathroom Cabinet (`BP_TuvDolap`), Doors (`BP_Door`, `BP_DışKapı`).
  - **Information & Emergency Points:** Informational notes (`BP_Paper`), Pharmacy / Aid point (`BP_Eczane`), and safe zone triggers (`BP_Alan`, `BP_Alan2`).

### 3. Dynamic Earthquake & Cover System
- **Earthquake Trigger Zones:** Spatial actors (`BP_Deprem`, `DepremZone`) initiate shaking, environmental feedback, and timed survival events.
- **Cover Mechanics:** Dedicated cover event system (`cover_event`) reinforces proper Drop, Cover, and Hold On behavior during active tremors.

### 4. Educational Media & UI Flow
- **Complete Menu System:** Main Menu (`MainMenu`), Pause Menu (`pause`), Tab/Objective overlay (`tab`), and End Screen (`bitişekranı`).
- **In-Game Broadcasts & Video:** Breaking news alerts (`DepremHaberi`), public service announcements (`KamuSpotu`), and an integrated animated educational video (`EğiticiVideo`) powered by Unreal's `ElectraPlayer` and `MediaPlayer`.

---

## Technical Highlights

| Category | Details |
| :--- | :--- |
| **Game Engine** | Unreal Engine 5.4 |
| **Programming / Logic** | Blueprint Visual Scripting & UMG (Unreal Motion Graphics) |
| **Rendering** | DirectX 12 (`SM6` / `SM5`), Dynamic Global Illumination, Mesh Distance Fields |
| **Levels** | `Main` (Hub), `Ev` (Residential Interior), `Şehir` (City Environment) |
| **Plugins Used** | `ElectraPlayer`, `ModelingToolsEditorMode` |

---

## Media & Demo

[![Watch the Demo Video](https://img.youtube.com/vi/bM6d8lmSqo4/hqdefault.jpg)](https://www.youtube.com/watch?v=bM6d8lmSqo4)

**[Watch Gameplay Demo on YouTube](https://www.youtube.com/watch?v=bM6d8lmSqo4)**

---

## Authors

**Ayberk Doğan**  
- GitHub: [@ayberkdgn](https://github.com/ayberkdgn)
- Email: ayberk.03dogan@gmail.com

**Emir Bekar**  
- GitHub: [@emiukob](https://github.com/emiukob)
