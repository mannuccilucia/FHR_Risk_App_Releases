# Troubleshooting Guide

Common issues and solutions for FHR Predictor.

---

## Windows Issues

### "Windows protected your PC" (SmartScreen)

**Problem:** Windows Defender SmartScreen blocks the app.

**Solution:**
1. Click **"More info"**
2. Click **"Run anyway"**

**Why?** The app doesn't have Microsoft's code signing certificate (costs $$$). This is normal for free software.

---

### Antivirus Flags the App

**Problem:** Your antivirus software flags or quarantines the .exe file.

**Solution:**
1. Add the file to antivirus exceptions/whitelist
2. The app is safe - it's a Python application packaged with PyInstaller

**Why?** Many antivirus programs are overly cautious with PyInstaller executables.

---

### Browser Doesn't Open

**Problem:** App starts but browser doesn't open automatically.

**Solution:**
1. Open your browser manually
2. Go to: `http://localhost:8501`

**Why?** Default browser settings or security software may prevent auto-launch.

---

### "Port 8501 is already in use"

**Problem:** Error message about port being occupied.

**Solution:**
1. Close any other instances of FHR Predictor
2. Or: The app will automatically try ports 8502-8510
3. Check browser tabs for existing sessions

---

## macOS Issues

### "Cannot verify... malware... update software"

**Problem:** First launch shows this error.

**Solution:** This is **NORMAL**! You need to:
1. Right-click → Open (first time)
2. Right-click → Open (second time)
3. Click "Open" in dialog

See [Installation Guide](../README.md#macos) for details.

**Why?** Apps without Apple's certificate require double confirmation.

---

### "The 'update software' message is confusing!"

**Clarification:**
- Does NOT mean your Mac is too old
- Does NOT mean you need to update macOS
- Does NOT mean the app is broken

It means:
- The app is not signed by Apple
- You need to confirm twice to open it

---

### Still Blocked After Two Attempts

**Problem:** macOS still won't open the app.

**Solution:** Open Terminal and run:
```bash
xattr -cr /Applications/FHR\ Predictor.app
```

(Adjust path if you put the app elsewhere)

Then try right-click → Open again.

---

### "Damaged and can't be opened"

**Problem:** macOS says the app is damaged.

**Solution:** Same as above - run the `xattr` command in Terminal.

**Why?** macOS quarantine attributes sometimes get corrupted during download/unzip.

---

### Wrong Processor Version

**Problem:** Downloaded Intel version but have Apple Silicon (or vice versa).

**Solution:**
1. Check your Mac: Apple menu → About This Mac
2. Download correct version:
   - Intel → `FHR_Predictor_macOS_X86.zip`
   - Apple Silicon (M1/M2/M3) → `FHR_Predictor_macOS_ARM64.zip`

**Symptom:** App crashes immediately or shows cryptic errors.

---

## General Issues

### Browser Shows "This site can't be reached"

**Problem:** Browser can't connect to localhost:8501.

**Solution:**
1. Check that the app is actually running (look for console/terminal window)
2. Try `http://127.0.0.1:8501` instead
3. Disable VPN or proxy temporarily
4. Check firewall settings

---

### App Crashes on Launch

**Problem:** App starts then immediately closes.

**Solution:**
1. Check log files:
   - **Windows:** `C:\Users\YourName\.fhr_predictor\`
   - **macOS:** `~/.fhr_predictor/`
2. [Report the issue](https://github.com/mannuccilucia/FHR-Predictor/issues) with log contents

---

### Prediction Results Look Wrong

**Problem:** Results seem incorrect or unexpected.

**Solution:**
1. Double-check all input values
2. Verify units (g/dL, U/L, etc.)
3. Ensure Performance Status is 0-4 (not 1-5)
4. Check that ISS Stage is correctly entered

**Note:** The model is trained on specific data ranges. Extreme values may produce unexpected results.

---

### Can't Find the Application After Download

**Problem:** Downloaded file disappeared.

**Solution:**
1. Check your **Downloads** folder
2. macOS may auto-unzip → look for `FHR Predictor.app`
3. Windows → look for `.exe` file (may be in quarantine)

---

### App Won't Quit

**Problem:** Closing browser doesn't stop the app.

**Solution:**

**Windows:**
1. Find the console window (black terminal)
2. Close it or press Ctrl+C

**macOS:**
1. Open Activity Monitor (Applications → Utilities)
2. Search for "FHR"
3. Select and click "Quit"

**This is normal behavior** - the app runs as a background server.

---

## Performance Issues

### App is Slow

**Problem:** Predictions take a long time.

**Possible causes:**
1. Very old computer
2. Limited RAM (<4 GB)
3. Many other applications running

**Solution:**
1. Close other applications
2. Restart computer
3. Ensure minimum 4 GB RAM available

---

### High CPU/Memory Usage

**Problem:** App uses lots of resources.

**Note:** Initial startup uses more resources. After loading, it should stabilize.

**If persistent:**
1. Quit and restart the app
2. Check for multiple instances running

---

## Network/Firewall Issues

### Firewall Blocks the App

**Problem:** Corporate firewall or security software blocks localhost connections.

**Solution:**
1. Add exception for `localhost:8501`
2. Or: Whitelist the application executable
3. Contact IT department if on corporate network

---

## Still Having Problems?

1. Check the [FAQ](FAQ.md)
2. Search [existing issues](https://github.com/mannuccilucia/FHR-Predictor/issues)
3. Create a [new issue](https://github.com/mannuccilucia/FHR-Predictor/issues/new) with:
   - Operating system and version
   - Steps to reproduce
   - Error messages or screenshots
   - Log files (if available)

Or email: l.mannucci@staff.univpm.it
