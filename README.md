# Dental Periodontal Examination Form

Single-page HTML app with voice controls for periodontal charting using the Chrome Web Speech API.

## Features
- Voice command enable/disable for rows (e.g., plaque, pocket, bleeding)
- Data entry by voice (booleans and numeric values)
- Text-to-speech readback and current column guidance
- Microphone permission guidance and secure-context checks

## Run locally
```
python3 -m http.server 5500 --bind 127.0.0.1
```
Open `http://127.0.0.1:5500/complete_dental_form_fixed_v1.22_milestone.html` in Google Chrome.

If you get a microphone prompt, allow access in Chrome. If no prompt appears, click the lock icon in the address bar → Site settings → Allow Microphone.

## File
- `complete_dental_form_fixed_v1.22_milestone.html`: main application file
