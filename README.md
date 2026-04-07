# 🦅 Hawk-Eye Forensic
### AI-Powered Web Forensic Face Reconstruction System

A forensic intelligence platform for law enforcement, combining AI-driven face sketch generation, NLP witness-description processing, and face recognition — all in a sleek web interface.

---

## 🚀 Features

| Feature | Description |
|---|---|
| 🎨 **Sketch Builder** | Interactive canvas tool to build composite facial sketches from element libraries |
| 🧠 **NLP Description** | Describe a suspect in natural language — the AI maps it to facial components |
| 🔍 **Face Recognition** | Upload a sketch or photo to match against the criminal database (DeepFace) |
| 🗂️ **Admin Panel** | Secure 2FA-protected admin dashboard to manage persons and the image database |

---

## 📁 Project Structure

```
Web Forensic/
├── app.py                  # Main Flask application & all API routes
├── requirements.txt        # Python dependencies
├── run.bat                 # Quick-start script (Windows)
│
├── backend/
│   ├── config_manager.py   # Element configuration management
│   ├── face_recognizer.py  # DeepFace integration for face matching
│   ├── nlp_core.py         # Offline NLP processor (spaCy-based)
│   ├── nlp_processor.py    # Feature-to-component ID mapping
│   └── nlp_assets_config.json
│
├── templates/              # Jinja2 HTML templates
│   ├── index.html          # Landing page
│   ├── sketch_tool.html    # Sketch builder UI
│   ├── recognize.html      # Face recognition portal
│   ├── nlp_description.html# NLP witness input page
│   └── admin.html / admin_login.html
│
├── static/                 # 3D models (FBX), fonts, JS bundles
├── assets/                 # Face element PNG assets (sketch + NLP)
├── data/
│   ├── images/             # Criminal face database
│   ├── uploads/            # Temporary upload storage
│   ├── sketches/           # Saved forensic sketches
│   └── persons.json        # Person metadata store
│
├── routes/                 # Modular route blueprints (if used)
└── tests/                  # Test suite
```

---

## ⚙️ Setup & Run

### Prerequisites
- **Python 3.10 – 3.12** (recommended; Python 3.14 has limited package support)
- `pip`

### 1. Clone / Download the project

```bash
git clone <repo-url>
cd "Web Forensic"
```

### 2. Create a virtual environment

```bash
python -m venv venv
.\venv\Scripts\activate        # Windows
# source venv/bin/activate     # Linux/Mac
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

> **Note:** `deepface` and `spacy` require Python ≤ 3.12 for full functionality. On Python 3.14, the face recognition and NLP features gracefully degrade (the rest of the app works normally).

### 4. Run the server

```bash
python app.py
```

Or use the provided batch file (Windows):

```bash
run.bat
```

The server starts at:
- **Local:** http://127.0.0.1:5000
- **Network:** http://\<your-local-ip\>:5000

---

## 🔐 Admin Access

Navigate to `/admin/login` and log in with your registered admin email and password. A one-time OTP is sent to your email for 2FA verification.

**Default admin emails** (configured in `app.py`):
- `shrikantchavan0003@gmail.com`
- `veeresh1826@gmail.com`
- `naveengudennavar92@gmail.com`
- `abvpatil2003@gmail.com`

---

## 🧩 Key Technologies

- **Flask** — Web framework & REST API
- **DeepFace** — Face recognition (Facenet512 / ArcFace)
- **spaCy** — NLP for natural language suspect descriptions
- **Three.js** — 3D model rendering on the landing page
- **OpenCV / Pillow** — Image processing
- **Google Generative AI** — Optional AI chat integration

---

## 📝 Notes

- Face recognition requires **DeepFace + TensorFlow** to be installed. Without it, the `/api/recognize` endpoint will return empty results.
- NLP witness descriptions require the **`en_core_web_sm`** spaCy model:
  ```bash
  python -m spacy download en_core_web_sm
  ```
- Criminal database images are stored in `data/images/`. Add images via the Admin Panel.


---

*© 2026 Hawk-Eye Forensic. All rights reserved.*
