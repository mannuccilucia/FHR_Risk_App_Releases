<div align="center">
  <img src="icon.png" width="120" alt="FHR Predictor Logo">
  <h1>FHR Predictor App</h1>
  <h3>Clinical and Laboratory–Based Functional High Risk Estimation Tool</h3>
</div>
<p align="center">
    <i>Developed by the Hematology Department - Università Politecnica delle Marche</i>
</p>

<p align="center">
  <a href="https://github.com/mannuccilucia/FHR-Predictor">
    <img src="https://img.shields.io/badge/Status-Production%20Ready-green" alt="Status">
  </a>
  <a href="#-installationn">
    <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-blue" alt="Platform">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT%20%2B%20CC--BY--NC-lightgrey" alt="License">
  </a>
  <a href="#-privacy--compliance">
    <img src="https://img.shields.io/badge/GDPR-Compliant%20(Offline)-orange" alt="Compliance">
  </a>
</p>
</div>

---

## 🔹 Clinical and Laboratory–Based Early Risk Estimation Tool

This application estimates the probability of **Functional High Risk (FHR)** at baseline in newly diagnosed patients, using a calibrated logistic regression model derived from clinical and laboratory parameters.

It is a **standalone tool** — no external servers required.
All computations are executed locally on your device.
Only the executables are provided. Source code and models remain private.

---

## Download

Go to [**Releases**](https://github.com/mannuccilucia/FHR-Predictor/releases) section (on the right side of this page) and select the version compatible with your Operating System.

| Platform | Download | Requirements |
|----------|----------|--------------|
| **Windows** | `FHR_Predictor_Windows.zip` | Windows 10 or later |
| **macOS (Intel)** | `FHR_Predictor_macOS_X86.zip` | Intel-based Mac, macOS 10.13+ |
| **macOS (Apple Silicon)** | `FHR_Predictor_macOS_ARM64.zip` | M1/M2/M3/M4 Mac, macOS 11.0+ |

**FAQ**: Which macOS version do I need? 
1. Click the Apple menu → **About This Mac**
2. Look at **Chip** or **Processor**:
   - Says **Apple M1/M2/M3/M4** → Download **ARM** version
   - Says **Intel Core i5/i7/i9** → Download **X86** version
  
## Installation

### Windows

1. Download FHR_Predictor_Windows.zip from [Releases](https://github.com/mannuccilucia/FHR-Predictor/releases)

2. **Extract the ZIP file**: Right-click on the downloaded file and select "Extract All...". Choose your Desktop or Documents folder as the destination.

3. **Launch**: Open the extracted folder and double-click the FHR Predictor file (FHR app.cmd). 
   
4. If "Windows Defender" or "SmartScreen" blocks the app, click **"More info"** and then **"Run anyway"**. *This is normal for apps without Microsoft's code signing certificate* 

5. **Wait 5-10 seconds** - your browser will open automatically

6. **Done!** Start using FHR Predictor

### macOS

#### IMPORTANT: First Launch Requires TWO Confirmations
macOS will ask you to confirm **twice** for apps without Apple's certificate. This is **normal** and expected for free/open-source software.

1. Download the appropriate ZIP file from [Releases](https://github.com/mannuccilucia/FHR-Predictor/releases):
   - Intel Mac →  `FHR_Predictor_macOS_X86.zip`
   - Apple Silicon  →  `FHR_Predictor_macOS_ARM.zip`

3. macOS automatically unzips downloaded files. If not: double-click "FHR_Predictor.zip".

4. **FIRST Attempt:**
   - **Right-click** (or Control+Click) on the file `Run_Mac.command` (for Silicon) or `Run_Mac_Intel.command` (for Intel)
   - Select **"Open"**
   - You'll see: *"Apple cannot verify... malware... update software"*
   - **This is normal!** The app won't open yet.
   - Click **"Open""** (or go to *"System Settings > Privacy & Security"* and click **"Open Anyway"**).
   - *The "update software" message is misleading - ignore it!*

5. **Terminal window**: A terminal window will open:
   - *Silicon*: The app starts immediately.
   - *Intel*: The first launch will download necessary libraries (requires internet). Wait 2-3 minutes.

7. **Wait 5-10 seconds** - your browser will open automatically

8. **Done!** Future launches: just double-click normally. **Note**: Do not close the Terminal window while using the app. You can minimize it, but closing it will stop the predictor.

**Troubleshooting for Hospital PCs**:
If the IT system blocks the application:
1. Move the entire folder to your Desktop or Documents folder (avoid running it from the Downloads folder).
2. If Windows SmartScreen appears, click "More info" and then "Run anyway".
If the issue persists, your IT department may need to whitelist the application (the app does not require admin rights and runs entirely locally).


### Linux & Advanced Users 

The source code and requirements are available upon request.

## Notes and Data Privacy

The application runs in the **background**. Please allow a few seconds for the local server to start.
- **100% Offline** - No internet connection required
- **No data transmission** - All computation is local
- **No data storage** - Patient data is never saved
- **No telemetry** - No usage tracking or analytics
- **GDPR/HIPAA friendly** - Suitable for clinical use

***Important:***
- **Identifiable Data:** Do not input names or IDs. Use the tool only for clinical estimation.
- **Clinical Judgment:** This AI tool is for decision support and does not replace professional medical evaluation.

---

## Reference
If you use this tool in your clinical research or practice, please cite it as:

>[Insert citation]

---

## Documentation

For detailed information:
- [**FAQ**](FAQ.md) - Frequently Asked Questions
---

## Support

**Email:** l.mannucci@staff.univpm.it

---

## License

This work is licensed under:
- **Software Code:** [MIT License](LICENSE)
- **Trained Models:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

This dual licens allows:
- Free use of the software in clinical and reseach settings
- Modification and improvements to the code
- Protection of the trained models for non commercial-use.

[Dual License Text](https://github.com/mannuccilucia/FHR-Predictor/blob/main/LICENSE)

© 2025 Lucia Mannucci, Università Politecnica delle Marche
