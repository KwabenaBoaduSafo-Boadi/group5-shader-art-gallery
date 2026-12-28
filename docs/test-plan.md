# Shader Art Gallery — Performance Test Plan

**Course:** CSSD315 Computer Graphics  
**Group:** Group 5  
**Test Owner:** Safo-Boadi Kwabena (2425402602)  

---

## 1. Objective
The purpose of this test plan is to measure and fairly compare the real rendering cost of all **10 custom GLSL shaders** applied to the same 3D model in the Shader Art Gallery.

Because browser **VSync** caps display output at **60 FPS**, FPS alone cannot tell lightweight and heavy shaders apart. This test records **frame time in milliseconds per frame (`ms`)** to capture the actual workload per frame (at 60 FPS, the frame budget is `16.67 ms`).

---

## 2. Test Hardware & Software Environment
*Fill in your exact Chrome/Edge version before starting Run 1 (type `chrome://version` or `edge://version` in the address bar).*

| Component | Specification |
| :--- | :--- |
| **Laptop Model** | HP Victus 15 (2025) |
| **GPU** | NVIDIA GeForce RTX 4050 |
| **Power Mode** | Plugged in, Best Performance |
| **Browser & Version** | *(e.g., Google Chrome v1XX.0.XXXX.XX)* |
| **Display Refresh Rate** | 60 Hz / VSync Active |
| **Background Apps** | Closed (only the gallery tab open) |

---

## 3. Test Parameters

### A. Screen Resolutions (3 Sizes)
Each shader will be tested using the gallery's resolution switcher at three fixed viewport sizes:
1. **Low (360p):** `640 × 360`
2. **Medium / HD (720p):** `1280 × 720`
3. **High / Full HD (1080p):** `1920 × 1080`

### B. Warm-Up & Measurement Rules
* **Warm-up period:** Wait **5 seconds** after switching to a shader or resolution before recording. This avoids counting one-time shader compilation or texture-loading stutters.
* **Runs per shader:** **3 separate runs** per shader at each resolution.
* **Recording duration:** Record the stabilized average frame time (`ms`) over **10 seconds** per run.
* **Camera state:** Keep the **exact same camera angle and zoom level** (or same auto-rotation state) across all 10 shaders.

---

## 4. Step-by-Step Test Procedure
1. Close all unnecessary browser tabs and background applications; ensure the laptop is plugged into power.
2. Open the Shader Art Gallery in the recorded browser.
3. Select the target resolution using the resolution switch (`640 × 360`, then `1280 × 720`, then `1920 × 1080`).
4. Select **Shader 1** and wait **5 seconds** (warm-up).
5. Observe and record the frame time (`ms`) for **Run 1**.
6. Wait 2 seconds, then record **Run 2** and **Run 3**.
7. Calculate the average `ms` across the 3 runs.
8. Repeat Steps 4–7 for all **10 shaders**.
9. Save screenshots of the performance overlay for the heaviest and lightest shaders to include in the final report and 2-minute demo video.

---

## 5. Results Template (To Be Filled During Role #3)

| Shader # | Shader Name | Avg `ms` (640×360) | Avg `ms` (1280×720) | Avg `ms` (1920×1080) | Notes |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |
| 6 | | | | | |
| 7 | | | | | |
| 8 | | | | | |
| 9 | | | | | |
| 10 | | | | | |
