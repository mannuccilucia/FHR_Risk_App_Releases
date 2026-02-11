# Technical Details

For developers, researchers, and advanced users.

---

## Architecture

### Overview

FHR Predictor is a standalone Python application packaged as a native executable for Windows and macOS.

**Components:**
- **Frontend:** Streamlit web interface
- **Backend:** Python + Scikit-learn
- **Model:** Logistic Regression
- **Packaging:** PyInstaller

---

## Technology Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| **Language** | Python | 3.9+ |
| **ML Framework** | Scikit-learn | 1.4+ |
| **Web Framework** | Streamlit | 1.31+ |
| **Data Processing** | Pandas, NumPy | Latest |
| **Packaging** | PyInstaller | 6.3+ |

---

## Model Details

### Algorithm

**Logistic Regression** with:
- L2 regularization
- Calibration via Platt scaling
- Cross-validation during training

### Features

9 clinical and laboratory parameters:
1. Hemoglobin (continuous)
2. LDH (continuous)
3. Albumin (continuous)
4. Platelet count (continuous)
5. Age (continuous)
6. Performance Status (ordinal: 0-4)
7. Cytogenetic Risk (categorical: FISH classification)
8. ISS Stage (ordinal: I/II/III)
9. Renal Insufficiency (binary: Y/N)

### Training

**Details in publication:**
- Training cohort size
- Validation methodology
- Cross-validation strategy
- Feature selection process
- Hyperparameter tuning

---

## Application Flow
```
User Launch
    ↓
PyInstaller Bootloader
    ↓
Python Runtime (embedded)
    ↓
Streamlit Server (localhost:8501)
    ↓
Browser Auto-Launch
    ↓
User Interface
    ↓
Model Prediction
    ↓
Results Display
```

---

## File Structure (Compiled App)

### Windows (.exe)
```
FHR_Predictor_Windows.exe (self-extracting)
    └── Temporary extraction to:
        %TEMP%\_MEIxxxxxx\
            ├── app_red_online.py
            ├── models/
            │   └── model_fhr.pkl
            ├── streamlit/
            └── [Python runtime + dependencies]
```

### macOS (.app)
```
FHR Predictor.app/
    └── Contents/
        ├── MacOS/
        │   └── FHR_Predictor (executable)
        ├── Resources/
        │   ├── app_red_online.py
        │   ├── models/
        │   │   └── model_fhr.pkl
        │   ├── streamlit/
        │   └── [dependencies]
        └── Info.plist
```

---

## Build Process

### Requirements

- Python 3.9+
- PyInstaller 6.3+

### Windows Build
```bash
# From development environment
pyinstaller FHR_Predictor_Windows.spec
```

### macOS Build
```bash
# Intel
pyinstaller FHR_Predictor_macOS_X86.spec

# Apple Silicon
pyinstaller FHR_Predictor_macOS_ARM.spec

# Universal Binary (both)
pyinstaller FHR_Predictor_macOS.spec --target-arch universal2
```

---

## Security Considerations

### Code Signing

**Current status:**
- Windows: Not signed (requires Microsoft certificate)
- macOS: Ad-hoc signed only (no Apple Developer certificate)

**Implications:**
- Users must bypass OS security warnings
- Standard practice for free/open-source software

**Future:** May add official code signing if budget allows.

### Data Privacy

**By design:**
- No network connections
- No data persistence
- No telemetry/analytics
- Computation 100% local

**Verification:**
- Network traffic can be monitored
- Source code available upon request for audit

---

## Performance

### System Requirements

**Minimum:**
- CPU: Dual-core 2.0 GHz
- RAM: 4 GB
- Disk: 500 MB free space

**Recommended:**
- CPU: Quad-core 2.5 GHz+
- RAM: 8 GB
- SSD storage

### Startup Time

- Cold start: 5-10 seconds
- Warm start: 3-5 seconds
- Prediction: <1 second

---

## Limitations

### Technical

- Single-threaded
- One patient at a time
- No batch processing
- No API endpoint

### Clinical

- Requires all 9 parameters
- No imputation for missing data
- Designed for baseline assessment only

---

## Source Code Availability

**Status:** Not publicly available.

**Rationale:**
- Trained models are proprietary (CC BY-NC)
- Associated with ongoing research
- Available for academic collaboration

**Access:**
- Contact: l.mannucci@staff.univpm.it
- Considered for: Research collaborations, validation studies, custom implementations

---

## Model Updates

### Versioning

Format: `vMAJOR.MINOR.PATCH`
- **MAJOR:** Model retraining or architecture change
- **MINOR:** New features or improvements
- **PATCH:** Bug fixes

### Update Mechanism

- Manual download required
- No auto-update functionality
- Users notified via GitHub Releases

---

## Dependencies

Full list (installed automatically in compiled app):
```
streamlit==1.31.0
scikit-learn==1.4.0
pandas==2.2.0
numpy==1.26.3
matplotlib==3.8.2
plotly==5.18.0
joblib==1.3.2
```

---

## Customization

### For Institutions

Want to customize for your institution?

**Possible modifications:**
- Branding (logo, colors)
- Additional features
- Integration with existing systems
- Custom deployment

**Contact:** l.mannucci@staff.univpm.it

---

## Citation

If you reference technical aspects of FHR Predictor in publications:

**Software:**
```bibtex
@software{fhr_predictor_2025,
  author = {Mannucci, Lucia},
  title = {FHR Predictor},
  year = {2025},
  publisher = {GitHub},
  url = {https://github.com/mannuccilucia/FHR-Predictor}
}
```

**Model and Methodology:**
```bibtex
[Publication citation - to be added]
```

---

## Contact

**For technical inquiries:**
- Email: l.mannucci@staff.univpm.it
- GitHub: [Issues](https://github.com/mannuccilucia/FHR-Predictor/issues)

**For research collaboration:**
- Università Politecnica delle Marche
- Hematology Department
