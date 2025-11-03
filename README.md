<img width="1098" height="776" alt="image" src="https://github.com/user-attachments/assets/0488ef79-8c5a-418c-bb5c-e89c39930985" />

# PDF Compressor
This simple, offline friendly Flask app helps shrink PDF file sizes by downsampling and recompressing embedded images. It is designed to run smoothly even on low-memory machines.

---

## Features
- Simple web UI (Flask + Jinja)
- Real compression for image-heavy PDFs (Pillow)
- Pure Python: no Ghostscript needed
- Works offline, no API keys
- Easy to run in a `venv`
- Ready for CI with GitHub Actions

---

## Requirements
- Python **3.11+** (3.12 also fine)
- pip / venv

Recommended dependency versions are pinned in `requirements.txt`.

---

# Quick Start (Local)

   ## 1. Clone
      ```bash
      git clone https://github.com/<your-username>/pdf-compress.git
      cd pdf-compress
      ```
   
   ## 2. Create and Activate VENV
      ```bash
      python -m venv venv
      ```
   
   ## Windows:
      ```bash
      .\venv\Scripts\activate
      ```
   
   ## macOS/Linux:
      ```bash
      source venv/bin/activate
      ```
   ## 3. Install Dependencies
      ```bash
      pip install -r requirements.txt
      ```
   
   ## 4. Run
      ```bash
      python app.py
      ```

## Open your browser:
## http://127.0.0.1:5000

## How to Use
- Choose a PDF file.
- Set Max image side
- Set JPEG quality
- (Optional) Convert to grayscale.
- Click Compress and download the result.

## Project Structure
```bash
pdf-compress/
├─ app.py                 # Flask server
├─ requirements.txt       # Locked deps for reproducible installs
├─ templates/
│  └─ index.html          # UI (Jinja2 template)
└─ .github/
   └─ workflows/
      └─ ci.yml           # Optional CI
```
