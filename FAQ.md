# Frequently Asked Questions (FAQ)

## General Questions

### What is FHR Predictor?

FHR Predictor is a standalone application that uses machine learning (logistic regression) to predict Functional High-Risk (FHR) status in Multiple Myeloma patients. It's designed for healthcare professionals and runs completely offline. 

**For full methodology and clinical validation, see out pubblication:**
>[cite]

### Is it free?

Yes, FHR Predictor is free and open-source software.

### Do I need internet to use it?

No! After downloading, the app works 100% offline. No internet connection is needed.

### Do I need to install Python?

No! Everything is bundled in the app. Just download and run.

---

## Installation Questions

### Why can't I open the app on macOS?

macOS blocks apps from "unidentified developers." You must **right-click → Open** the first time. See [**README.md**](https://github.com/mannuccilucia/FHR-Predictor/README.md#-installation) for detailed steps.

## Which macOS version should I download?

- **Intel Mac** (2020 and older): Download the **Intel** version
- **Apple Silicon** (M1/M2/M3/M4) : Download the **ARM** version

To check: Apple menu → About This Mac → Look at "Chip" or "Processor"

### Can I move the app after installing?

Yes! The app is fully portable. Move it anywhere you want.

### How do I update to a new version?

Download the new version and replace the old app file. Your workflow doesn't change.

### How do I uninstall?

**Windows:** Delete the EXE file  
**macOS:** Drag the app to Trash

---

## Usage Questions

### Where do I enter patient data?

After launching, the app opens in your browser. Enter data in the web form that appears.

### Is patient data saved?

No. Data is only used for the current prediction and is not stored anywhere.

### Can I process multiple patients?

Currently, one patient at a time.

### Can I export results?

No. Data cannot be exported for privacy compliance.

### Which browsers are supported?

Any modern browser: Safari, Chrome, Firefox, Edge. The app opens in your default browser.

---

## Privacy & Security Questions

### Is patient data transmitted over the internet?

No. Absolutely nothing is sent over the internet. All processing is local.

### Is the app GDPR/HIPAA compliant?

The app itself doesn't transmit data, making it suitable for CDPR/HIPAA environments. However, you're responsible for ensuring your overall workflow complies with regulations.

### Does the app collect analytics or telemetry?

No. No usage data, analytics, or telemetry is collected.

---

## Technical Questions

### What model does it use?

Logistic regression as described in out publication.

**See the Methods section of our articles for:**
- Training cohort details
- Feature selection process
- Model development
- Cross-validation approach

### How accurate is the prediction?

**See the Results section of our article for:**
- AUC-ROC performance metrics
- Sensitivity and specificity
- Calibration curves

### Why does the app stay running after I close the browser?

This is normal background behavior. The app runs quietly in the background. To completely quit, use Activity Monitor (macOS) or Task Manager (Windows).

### What port does the app use?

Default is 8501. If occupied, it automatically tries 8502-8510.

---

## Troubleshooting

### macOS: "Cannot verify... update software"

This is **normal** for the first launch! You need to right-click → Open **TWICE**. See [macOS Installation](../README.md#macos) for step-by-step guide.

The "update software" message is misleading - your Mac is fine!

### Windows: SmartScreen blocks the app

Click "More info" → "Run anyway". This is normal for apps without Microsoft's certificate.

### Browser doesn't open automatically

Manually open your browser and go to `http://localhost:8501`

### "Port already in use" error

Another instance is running. Close it first, or the app will use the next available port.

---

## Clinical Questions

### Should I use this for clinical decisions?

FHR Predictor is a ***decision support tool***, not a replacement for clinical judgment.


### What clinical data is needed?

The model requires 9 parameters:
1. Hemoglobin (g/dL)
2. LDH (U/L)
3. Albumin (g/dL)
4. Platelet count (×10³/mm³)
5. Age (years)
6. Performance Status (ECOG 0-4)
7. Cytogenetic Risk (FISH)
8. ISS Stage (I/II/III)
9. Renal Insufficiency at Onset (Y/N)

**For detailed variable definitions, see our publication.**

### How should I interpret the risk score?

See the Results and Discussion sections of our publication for guidance on risk stratification and clinical decision-making.

---

## Feature Requests

### Will there be a web version?

Not currently planned. The offline nature is a key privacy feature.

---

## Still Have Questions?

- 💬 [GitHub Discussions](https://github.com/mannuccilucia/FHR-Predictor/discussions)
- 📧 Email: l.mannucci@staff.univpm.it
- 🐛 [Report Issues](https://github.com/mannuccilucia/FHR-Predictor/issues)

---

**Can't find your answer? Ask in [Discussions](https://github.com/mannuccilucia/FHR-Predictor/discussions)!**
