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

macOS blocks apps from "unidentified developers." You must **right-click → Open** the first time. See [**README.md**](https://github.com/mannuccilucia/FHR-Predictor) for details.

### Can I move the app after installing?

Yes! The app is fully portable. Move it anywhere you want.

### How do I update to a new version?

Download the new version and replace the old app file. Your workflow doesn't change.

### How do I uninstall?

Just drag the app to Trash and empty it. No other files are installed (except optional logs in `~/.fhr_predictor/`).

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

### Where are logs stored?

Technical logs (no patient data) are stored in `~/.fhr_predictor/` for troubleshooting. You can delete this folder anytime.

---

## Technical Questions

### What model does it use?

Logistic regression as described in out publication.

**See the Methods section of our articles for:**
- Training cohort details
- Feature selection process
- Model development
- Cross-validation approach

### Why does the app stay running after I close the browser?

This is normal background behavior. The app runs quietly in the background. To completely quit, use Activity Monitor (macOS) or Task Manager (Windows).

### What port does the app use?

Default is 8501. If occupied, it automatically tries 8502-8510.

---

## Troubleshooting

### Browser doesn't open automatically

Manually open your browser and go to `http://localhost:8501`

### "Port already in use" error

Another instance is running. Close it first, or the app will use the next available port.

---

## Clinical Questions

### Should I use this for clinical decisions?

FHR Predictor is a decision support tool, not a replacement for clinical judgment.

### How accurate is the prediction?

**See the Results section of our article for:**
- AUC-ROC performance metrics
- Sensitivity and specificity
- Calibration curves

### What clinical data is needed?

Clinical data required are Hemoglobin (g/dL), LDH (U/L), Albumin (g/dL), Platelet count (x10³/mm³), Age (years), Performance Status (0–4), Cytogenetic Risk (FISH), ISS Stage, Renal Insufficiency at Onset (Y/N).

---

## Feature Requests

### Will there be a web version?

Not currently planned. The offline nature is a key privacy feature.

---

## Still Have Questions?

- 💬 [GitHub Discussions](https://github.com/YOUR-USERNAME/FHR-Predictor/discussions)
- 📧 Email: l.mannucci@staff.univpm.it
- 🐛 [Report Issues](https://github.com/YOUR-USERNAME/FHR-Predictor/issues)

---

**Can't find your answer? Ask in [Discussions](https://github.com/YOUR-USERNAME/FHR-Predictor/discussions)!**
EOF
