# Snapmaker SOLIDWORKS CAM Post-Processor (3-Axis CNC)

A tested **SOLIDWORKS CAM / CAMWorks** 3-axis milling post-processor built for **Snapmaker** machines running Marlin-based CNC firmware.

* **Tested Software:** SOLIDWORKS 2025 (SOLIDWORKS CAM Standard & Professional)
* **Tested Hardware:** Snapmaker 2.0 A350 with the 200W CNC Module
* **Compatible Machines:** Snapmaker 2.0 (A150, A250, A350) & Snapmaker Artisan (50W & 200W CNC Modules)

---

## Installation Instructions

1. Download **`Snapmaker_A350.ctl`** and **`Snapmaker_A350.lng`** from this repository.
2. Copy both files into your SOLIDWORKS CAM mill post-processor folder (enable *Hidden items* in Windows File Explorer to see `ProgramData`):
   ```text
   C:\ProgramData\SOLIDWORKS\SOLIDWORKS CAM 2025\Posts\Mill
   ```
   *(Adjust the year folder if using an earlier or newer version of SOLIDWORKS).*
3. Open your part in SOLIDWORKS and switch to the **SOLIDWORKS CAM Feature Tree**.
4. Double-click **Machine** > go to the **Post Processor** tab.
5. Select **`Snapmaker_A350`** (or click **Browse...** to select `Snapmaker_A350.ctl`), click **Select**, and click **OK**.

---

## Safe Setup Checklist Before Cutting

* **Spindle Speed:** Keep `M3 P100` in the header (100% power = 12,000 RPM on the 50W module; 18,000 RPM on the 200W module).
* **Recommended Feeds & Speeds (Basswood, 4 mm Flat End Mill, 200W CNC):**
  * **XY Feedrate:** `600` – `900 mm/min`
  * **Z Plunge Rate:** `200 mm/min`
  * **Depth of Cut (`Cut Amt`):** `0.5` – `1.0 mm` per pass
* **Air-Cut First:** Set your Work Origin (`X0, Y0, Z0`), raise Z by `15–20 mm`, re-set Work Origin, and run a test pass in mid-air before touching off on your stock.

---

## Customizing the Source File
The raw source files (**`Snapmaker_A350.src`** and **`Snapmaker_A350.lib`**) are included in this repository. You can edit and re-compile them using the free **CAMWorks Universal Post Generator (UPG-2)**.
