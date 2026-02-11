# How to Use FHR Predictor

Complete clinical guide for healthcare professionals.

---

## Step-by-Step Guide

### 1. Launch the Application

- **Windows:** Double-click `FHR_Predictor_Windows.exe`
- **macOS:** Double-click `FHR Predictor.app` (after initial setup)

Wait 5-10 seconds for your browser to open automatically.

---

### 2. Enter Patient Data

The application will open in your browser. You'll see a form with the following fields:

#### Required Clinical Parameters

| Parameter | Unit | Notes |
|-----------|------|-------|
| **Hemoglobin** | g/dL | Baseline value |
| **LDH** | U/L | Lactate dehydrogenase |
| **Albumin** | g/dL | Serum albumin |
| **Platelet Count** | ×10³/mm³ | Baseline platelet count |
| **Age** | years | Patient age at diagnosis |
| **Performance Status** | 0-4 | ECOG Performance Status |
| **Cytogenetic Risk** | FISH | Based on FISH analysis |
| **ISS Stage** | I/II/III | International Staging System |
| **Renal Insufficiency** | Yes/No | At onset of disease |

#### Data Entry Guidelines

- **Do NOT enter:** Patient names, IDs, or any identifiable information
- **Use baseline values:** Data at time of diagnosis
- **Double-check entries:** Ensure accuracy before prediction
- **Missing data:** All fields are required for accurate prediction

---

### 3. Generate Prediction

Click the **"Predict"** button to calculate FHR probability.

---

### 4. Interpret Results

The application will display:

- **FHR Probability:** Numerical probability (0-1 or 0-100%)
- **Risk Category:** Low/Intermediate/High (based on thresholds)
- **Confidence Interval:** (if applicable)

#### Clinical Interpretation

**For detailed interpretation guidelines, see our publication.**

General guidance:
- Use results as **one component** of clinical assessment
- Integrate with other clinical factors
- Consider patient-specific circumstances
- Follow established treatment guidelines

---

### 5. Close the Application

When finished:
1. **Close the browser tab** or window
2. The app continues running in background (this is normal)
3. **To completely quit:**
   - **Windows:** Close the console window
   - **macOS:** Use Activity Monitor → Quit "FHR_Predictor"

Or simply leave it running - it uses minimal resources.

---

## Privacy and Data Handling

### What happens to patient data?

- **Processed locally** on your device
- **Never transmitted** over the internet
- **Never stored** on disk
- **Deleted** when you close the browser

### GDPR/HIPAA Compliance

The application itself is compliant:
- No data transmission
- No data storage
- No tracking or analytics

**Your responsibility:**
- Don't enter identifiable information
- Follow your institution's data policies
- Document clinical use appropriately

---

## Clinical Validation

For complete validation data, performance metrics, and clinical guidelines, please refer to our publication:

> [Citation will be added upon publication]

**Key metrics:**
- Training cohort: [Details in publication]
- Validation cohort: [Details in publication]
- AUC-ROC: [See publication]
- Sensitivity/Specificity: [See publication]

---

## Limitations

- **Single patient processing** - No batch mode
- **Requires all parameters** - Missing data not supported
- **Baseline assessment only** - Not for disease progression
- **Decision support tool** - Not diagnostic

---

## Questions?

See [FAQ](FAQ.md) or contact: l.mannucci@staff.univpm.it
