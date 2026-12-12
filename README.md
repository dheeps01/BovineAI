# 🐄 BovineAI – Smart Cattle Breed Identification & Lumpy Skin Disease Detection

**BovineAI** is an AI-powered livestock monitoring solution that combines cattle breed identification and Lumpy Skin Disease (LSD) detection in a single mobile application. Using deep learning and image processing, it helps farmers identify cattle breeds and screen for visible signs of skin disease through smartphone images.

The system aims to support better livestock management, improve disease awareness, and help farmers make informed decisions without requiring additional hardware.

## ✨ Key Features

- **Cattle Breed Identification:** Identifies 12 different cattle and buffalo breeds using deep learning.
- **Lumpy Skin Disease Detection:** Classifies uploaded images into Lumpy Skin Disease or Normal Skin.
- **Top-3 Predictions:** Provides the three most likely breed predictions with confidence scores.
- **Breed Information:** Displays animal type and breed origin (Native or Foreign).
- **Mobile Integration:** Connects AI predictions to a Flutter-based Android application.
- **Cloud-based Backend:** Provides image prediction through a FastAPI REST API.

## 🧠 AI/ML Architecture

BovineAI uses two independently trained EfficientNet-B2 models:

**1. Breed Classification Model**
- Identifies 12 cattle and buffalo breeds.
- Uses EfficientNet-B2 with transfer learning.
- Outputs the predicted breed along with confidence scores.
- Provides the top three breed predictions.

**2. Lumpy Skin Disease Detection Model**
- Performs binary image classification.
- Detects Lumpy Skin Disease and distinguishes it from normal skin.
- Uses a confidence-based classification threshold.

**Model Configuration**
- Architecture: EfficientNet-B2
- Input Image Size: 224 × 224
- Dropout: 0.3 (breed model)
- Framework: PyTorch
- Image Preprocessing: Albumentations and OpenCV

## 📊 Model Performance

| Task | Performance |
|---|---:|
| Cattle Breed Classification | 90.95% Accuracy |
| LSD Detection | 86.7% Recall |

*Metrics represent the reported evaluation results of the trained models.*

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| AI/ML | Python, PyTorch, EfficientNet-B2 |
| Image Processing | OpenCV, Albumentations, NumPy |
| Backend | FastAPI, Uvicorn |
| Mobile Application | Flutter |
| Authentication | Firebase |
| Local Storage | SQLite |
| Deployment | Docker, Hugging Face Spaces |

## ⚙️ System Workflow

1. Farmer captures or uploads a cattle image through the mobile application.
2. The image is sent to the FastAPI backend.
3. The backend preprocesses the image and resizes it to 224 × 224.
4. The breed classification model predicts the cattle breed.
5. The LSD detection model analyzes the image for visible disease indicators.
6. The backend returns the predictions and confidence scores.
7. Results are displayed in the mobile application.

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Checks API status and available classes |
| POST | `/predict` | Accepts an image and returns breed and LSD predictions |

### Prediction API

**Endpoint:** `/predict`

**Request:** Multipart form-data containing an image file with the key `file`.

**Response example:**

```json
{
  "animal_type": "Cow",
  "origin": "Native",
  "breed": "Gir",
  "breed_conf": 95.42,
  "top3_breeds": [
    {
      "breed": "Gir",
      "confidence": 95.42
    },
    {
      "breed": "Sahiwal",
      "confidence": 3.21
    },
    {
      "breed": "Kankrej",
      "confidence": 1.37
    }
  ],
  "lsd_result": "Normal Skin",
  "lsd_conf": 97.65,
  "lsd_detected": false
}
```

*The values above are illustrative.*

## 🚀 Backend Setup

### 1. Clone the Repository

```bash
git clone https://github.com/dheeps01/BovineAI.git
cd BovineAI
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Verify Model Files

Ensure the following trained model files are available:

```text
models/
├── breed_best.pth
└── lsd_best.pth
```

### 5. Run the Backend

```bash
uvicorn main:app --host 0.0.0.0 --port 7860
```

The API will be available at:

```text
http://localhost:7860
```

Interactive API documentation:

```text
http://localhost:7860/docs
```

## 📁 Project Structure

```text
BovineAI/
│
├── models/
│   ├── breed_best.pth
│   └── lsd_best.pth
│
├── main.py
├── requirements.txt
├── Dockerfile
└── README.md
```

## 🌱 Future Enhancements

- Expand the number of supported cattle breeds.
- Improve disease detection with larger and more diverse datasets.
- Introduce multilingual support for farmers.
- Extend livestock health monitoring capabilities.
- Improve prediction performance and reliability.

## ⚠️ Disclaimer

BovineAI is an AI-based screening and identification tool. Its predictions are intended to assist farmers and should not be considered a substitute for professional veterinary diagnosis. Suspected disease cases should be evaluated by a qualified veterinarian.

## 👩‍💻 Project

**BovineAI – Smart Cattle Breed Identification & LSD Detection**

Developed as an AI-powered solution combining computer vision, deep learning, backend development, and mobile application integration to support smarter livestock management.
