# AI Fake Receipt Detector (Receipt Forensics AI)

A premium multi-layered forensic analysis system designed to detect manipulated, altered, or fake digital financial transaction receipts. By combining image processing techniques (like Error Level Analysis, Noise variation, DCT transform, and ORB feature cloning) with OCR text analysis (using Tesseract OCR for semantic checking, font size uniformity, recipient validation, and real-time timestamp comparison), this tool provides a high-confidence verdict on screenshot authenticity.

---

## 🚀 Features

### 1. Multi-Layered Image Forensics
- **Error Level Analysis (ELA)**: Resaves the image at a specific quality level and measures differences. Modified areas compression levels will stand out against untouched parts.
- **Noise Analysis**: Measures local variation of Laplacian filters to discover artificial anomalies or inconsistencies.
- **Edge Forensics (Sobel)**: Evaluates edge patterns to detect if pixels have been smoothed or modified.
- **Color Distribution Consistency**: Compares average pixel color balances between different sections of the receipt.
- **Feature Clone Detection**: Uses ORB (Oriented FAST and Rotated BRIEF) feature matching to check if elements of the image have been copy-pasted/cloned from another area in the same file.
- **DCT Forgery (Discrete Cosine Transform)**: Inspects high-to-low frequency coefficients ratios to identify anomalous manipulations.

### 2. Intelligent OCR & Semantic Analysis (Tesseract OCR)
- **Text Uniformity (Font Consistency)**: Computes the standard deviation of character heights. Large variations in text height can indicate patched/spliced text overlay.
- **Amount Region Sharpness**: Crops the receipt region where amounts are normally displayed and measures sharpness (using Laplacian variance) to catch blurred/spliced digits.
- **Recipient Verification**: Validates the transaction recipient against a designated target name (default: `Abdullah Kamran`). Receipts showing other recipients are automatically flagged as suspicious or fake.
- **Timestamp Check & Latency Warning**: Parses transaction timestamps from OCR (matching standard Pakistani payment apps like EasyPaisa, JazzCash, etc.) and compares them to the current Pakistan Standard Time (PKT, UTC+5). Transactions older than 3 minutes, or receipts with missing timestamps, are flagged.

### 3. Sleek Interactive Web Dashboard
- Modern, dark-themed, glassmorphic UI with floating glowing blobs.
- Interactive drag-and-drop file upload.
- Live progress feedback steps during the multi-layer scanning.
- Gauge indicators and detailed weighted score breakdown charts.
- Individual module cards highlighting RAW scores (`Clean` vs `Suspicious`).

---

## 🛠️ Tech Stack
- **Backend**: Python 3.8+, Flask
- **Frontend**: HTML5, Vanilla CSS, Vanilla JavaScript (Modern ES6)
- **Computer Vision & Image Processing**: OpenCV (`opencv-python`), Pillow (`PIL`), Scikit-Image (`skimage`), Scipy (`scipy.signal.convolve2d`)
- **OCR Engine**: Tesseract OCR (`pytesseract`)

---

## 📋 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/Mahadkhan221/ai-fake-receipt-detector.git
cd ai-fake-receipt-detector
```

### 2. Set Up a Virtual Environment (Recommended)
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Python Dependencies
```bash
pip install -r requirements.txt
```
*(Note: If a `requirements.txt` file is not generated, you can install the packages directly)*:
```bash
pip install flask opencv-python pillow scikit-image scipy pytesseract numpy
```

### 4. Install Tesseract OCR
This project relies on the Tesseract OCR engine.
- **Windows**: Download and install the Tesseract installer (e.g., from UB Mannheim).
- **macOS**: Install via Homebrew: `brew install tesseract`
- **Linux**: Install via apt: `sudo apt-get install tesseract-ocr`

#### Configure Tesseract Path (Windows Only)
In `mainn.py`, update the path to point to your `tesseract.exe` location:
```python
# In mainn.py:
pytesseract.pytesseract.tesseract_cmd = r"C:\Program Files\Tesseract-OCR\tesseract.exe"
```

---

## 💻 How to Run

1. Activate your virtual environment.
2. Run the main server script:
   ```bash
   python mainn.py
   ```
3. The server will launch at `http://127.0.0.1:5000`.
4. It will automatically open your default browser.
5. In the terminal, it will output local accuracy validation metrics against the sample dataset in the `dataset` directory before starting the server.

---

## 📊 Dataset Structure
The application includes a `dataset` directory containing sample real and fake screenshots for initial validation:
```text
dataset/
├── real/
│   ├── N1.jpeg
│   └── N2.jpeg
└── fake/
    ├── C2.jpeg
    ├── C3.jpeg
    ├── F1.jpeg
    └── F3.jpeg
```
On startup, the system evaluates all images inside `dataset/real` and `dataset/fake` to report its overall prediction accuracy.

---

## ⚙️ Configuration & Weights
You can adjust configuration thresholds and forensic weights directly in `mainn.py`:
```python
CONFIG = {
    "RESIZE": 512,
    "WEIGHTS": {
        "ela": 0.05,
        "noise": 0.05,
        "edge": 0.05,
        "color": 0.10,
        "clone": 0.15,
        "forgery": 0.15,
        "text": 0.10,
        "amount": 0.10,
        "semantic": 0.25,
    },
    "THRESHOLD_REAL": 0.65,
    "THRESHOLD_FAKE": 0.40,
    "SCREENSHOT_BIAS": 0.02,
}
```

---

## 📝 License
This project is for educational and forensic demonstration purposes.
