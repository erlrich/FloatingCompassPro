<div align="center">

# 🧭 Floating Compass Pro `v1.0.3`

### *Professional On-Screen Azimuth & Directional Planning Tool for QGIS*

[![QGIS Version](https://img.shields.io/badge/QGIS-3.40%2B-2A363B?style=for-the-badge&logo=qgis&logoColor=white)](https://qgis.org)
[![Plugin Version](https://img.shields.io/badge/Version-1.0.3-00F2FE?style=for-the-badge)](https://github.com/erlrich/FloatingCompassPro/releases)
[![Author](https://img.shields.io/badge/Author-Achmad%20Amrulloh-1C2541?style=for-the-badge)](https://linkedin.com/in/achmad-amrulloh)
[![Category](https://img.shields.io/badge/Category-Analysis-4FACFE?style=for-the-badge)](#)

<p align="center">
  <b>Designed for RF Planning, Radio Network Optimization, and GIS Professionals.</b><br>
  Compare <i>Actual vs Proposed</i> configurations in real time with precision multi-arm rotation and live HUD readouts.
</p>

</div>

---

## 📖 Overview

**Floating Compass Pro** is a powerful standalone floating overlay tool for QGIS designed for precise direction, azimuth, and sector analysis. Built from real-world Radio Network Planning & Optimization (RNPO) experience, it eliminates manual angle guesswork and speeds up spatial workflows.

Whether you are configuring cell site azimuths, checking Inter-Sector Gaps (ISG), or analyzing antenna beam profiles, Floating Compass Pro provides an intuitive, high-precision visual engine directly over your QGIS canvas.

---

## 📸 Screenshots

<div align="center">

### Floating Compass on Canvas
<img src="docs/images/protractor_on_canvas.png" alt="Floating Compass on Canvas" width="600">
<br>
<sub><i>Floating Compass overlay on QGIS canvas with dual-arm mode</i></sub>

<br><br>

### Multi-Arm Mode
<img src="docs/images/multi_arm_mode.png" alt="Multi-Arm Mode" width="600">
<br>
<sub><i>Multi-Arm Mode with 6 independent arms</i></sub>

<br><br>

### HUD with Live ISG
<img src="docs/images/hud_on_canvas.png" alt="HUD with Live ISG" width="600">
<br>
<sub><i>HUD with Live Inter-Sector Gap (ISG) readout</i></sub>

<br><br>

### Ruler Mode & Markers
<img src="docs/images/ruler_mode_active.png" alt="Ruler Mode" width="600">
<br>
<sub><i>Ruler Mode with distance measurement and markers</i></sub>

</div>

---

## 🎬 Video Demonstrations

<div align="center">

### Ruler Mode Demo
<video width="600" controls>
  <source src="videos/ruler_mode_demo.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
<br>
<sub><i>Ruler Mode — Press L to activate, measure distance & place markers</i></sub>

<br><br>

### Arm Rotation & Multi-Arm Demo
<video width="600" controls>
  <source src="videos/arm_rotation_example.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
<br>
<sub><i>Independent arm rotation in Multi-Arm Mode</i></sub>

<br><br>

### Moving the Compass
<video width="600" controls>
  <source src="videos/center_movement_animation.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
<br>
<sub><i>Drag the center to move Floating Compass anywhere on canvas</i></sub>

</div>

---

## 🆚 Floating Compass Free vs Pro

| Feature | Free | Pro |
|:---|:---:|:---:|
| Basic 2-Arm Mode | ✅ | ✅ |
| Survey Mode (3-Arm) | ✅ | ✅ |
| Multi-Arm Mode (2-6 arms) | ❌ | ✅ |
| Actual vs Proposed Group System | ❌ | ✅ |
| Beam Profiles (Ericsson, Huawei, Generic) | ❌ | ✅ |
| HUD with Live ISG (Inter Sector Gap) | ❌ | ✅ |
| ISG per Group (Actual/Proposed) | ❌ | ✅ |
| Ruler Mode & Markers | ❌ | ✅ |
| Distance & Azimuth Measurement | ❌ | ✅ |
| Customizable Arm Labels | ❌ | ✅ |
| Label Placement (Radial, Tangential, Smart Avoid) | ❌ | ✅ |
| Label Background (Rectangle, Rounded, Pill) | ❌ | ✅ |
| Azimuth Labels | ❌ | ✅ |
| Export/Import Settings | ❌ | ✅ |
| Ring Show/Hide Toggle | ❌ | ✅ |
| SVG Support for South Brand | ❌ | ✅ |
| Priority Support | ❌ | ✅ |
| Lifetime Updates | ❌ | ✅ |

**👉 [Upgrade to Pro — Get Your License](https://forms.gle/dcfAnR8xEEPm5qF39)**

---

## ✨ Core Features

- 🧭 **Independent Multi-Arm Rotation:** Support for 2 to 6 independent arms for full sector control.
- 🎯 **Snap-to-Angle Precision:** Built-in 5° snap intervals keep every sector angle accurate.
- 🔄 **Live Actual vs. Proposed Groups:** Distinguish configurations instantly by custom colors, line styles, and visual arc highlights.
- 📊 **Real-Time HUD with ISG Readout:** Instant Inter-Sector Gap (ISG) calculations directly on the canvas HUD.
- 📡 **Vendor Beam Profiles:** Built-in support for Ericsson, Huawei, and generic antenna beam patterns.
- 📏 **Ruler Mode & Canvas Markers:** Measure distance and azimuth directly on the workspace.
- 🎨 **Full Visual Customization:** Adjustable opacity, SVG support, text effects, font sizing, and dark/light mode compatibility.
- 🔐 **Integrated License Management:** Device-specific licensing system supporting individual users and enterprise tiers.

---

## 🚀 What's New in Floating Compass Pro

Floating Compass Pro is built on the foundation of the Free version, with **advanced features** designed for professionals:

- 🔄 **Multi-Arm Mode** — Up to 6 independent arms with full rotation control
- 📊 **Actual vs Proposed Group System** — Compare configurations side-by-side with custom colors and styles
- 📡 **Vendor Beam Profiles** — Ericsson (AIR6449, AIR6488) and Huawei (AAU5613) profiles
- 📋 **HUD with Live ISG** — Real-time Inter Sector Gap calculation
- 📏 **Ruler Mode & Markers** — Measure distance and azimuth directly on canvas
- 🎨 **Full Customization** — Colors, fonts, label placement, background shapes, and more
- 🔐 **Priority Support** — Faster response times and feature requests
- 💎 **Lifetime Updates** — All future updates included

---

## 🛠️ Technical Specifications

| Parameter | Specification |
| :--- | :--- |
| **Minimum QGIS Version** | QGIS 3.40+ |
| **Category** | Analysis / GIS / RF Optimization |
| **Tags** | `Compass`, `Azimuth`, `RF Planning`, `RF Optimization`, `HUD`, `Beam Profile` |
| **Repository** | [erlrich/FloatingCompassPro](https://github.com/erlrich/FloatingCompassPro) |
| **Issue Tracker** | [Report an Issue](https://github.com/erlrich/FloatingCompassPro/issues) |

---

## 🚀 Installation Guide

### Option 1: Via Official / Custom Repository
1. Open **QGIS** (`v3.40` or higher).
2. Go to **Plugins** → **Manage and Install Plugins...**
3. Search for **Floating Compass Pro**.
4. Click **Install Plugin**.

### Option 2: Manual Installation (.zip)
1. Download the latest `FloatingCompassPro-v1.0.3.zip` from the [Releases](https://github.com/erlrich/FloatingCompassPro/releases) page.
2. In QGIS, navigate to **Plugins** → **Manage and Install Plugins...** → **Install from ZIP**.
3. Select the downloaded `.zip` file and click **Install Plugin**.

---

## 💳 Licensing & Support Tiers

Floating Compass Pro operates under a device-based license system. Every tier unlocks the **full feature set** of the plugin, with tiers reflecting your level of support and feature prioritization:

| Tier | Price (USD / IDR) | Benefits |
| :--- | :---: | :--- |
| **🥉 Bronze** | **$15** / Rp 200,000 | Basic License + Feature Updates |
| **🥈 Silver** | **$30** / Rp 400,000 | Priority Support + 20% Future Discount |
| **🥇 Gold** | **$50** / Rp 650,000 | Lifetime Discount + Priority Feature Requests |
| **💎 Platinum** | **$75** / Rp 1,000,000 | Supporter Badge + 1-on-1 Direct Consultation |
| **👥 Team (5 Seats)** | **$60** / Rp 800,000 | 5 Licenses with Silver Support (Save 20%) |

👉 **Need a license?** Contact [achmad.amrulloh@gmail.com](mailto:achmad.amrulloh@gmail.com) or submit a request via Google Form.

---

## 📝 Changelog

### `v1.0.3` (Latest)
- ✨ Added ruler/marker system with distance measurement
- 🔄 HUD sync with group system (colors and names)
- ⭕ Ring show/hide toggle in context menu
- 📍 Marker icon options (6 icons: Red Pin, Building, Flag, Home, People, Push Pin)
- 🏷️ Marker label drag to reposition
- 📊 ISG per group (Actual/Proposed) in HUD
- ⌨️ HUD shortcut (H) to toggle HUD visibility
- ⌨️ Ctrl+Alt+F shortcut for quick plugin activation/deactivation
- 🎨 Floating toolbar for quick access
- 🖱️ Various UI improvements

### `v1.0.2`
- ✨ Added License Management System
- 📡 Integrated Vendor Beam Profiles (Ericsson, Huawei, Generic)
- 🎨 Added Group System, SVG Support, and Text Visual Effects
- 🎛️ Added Context Menu and HUD Real-Time Readout
- 🔄 Implemented Multi-Arm Mode (2 to 6 arms)

---

## 👨‍💻 Author & Contact

Developed with ❤️ by **Achmad Amrulloh**

- **Email:** [achmad.amrulloh@gmail.com](mailto:achmad.amrulloh@gmail.com)
- **LinkedIn:** [linkedin.com/in/achmad-amrulloh](https://linkedin.com/in/achmad-amrulloh)
- **GitHub:** [@erlrich](https://github.com/erlrich)

---

<div align="center">
  <sub>© 2026 Dinzo Floating Compass Pro. All rights reserved.</sub>
</div>