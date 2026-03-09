# Nutri AI - Hybrid Food Recognition & Nutrition Tracker

Nutri AI is a high-performance backend system designed to identify food items from images and provide accurate nutritional data (calories, protein, carbs, fat). It uses a hybrid approach combining a local CNN model for speed and a Gemini AI fallback for complex or unknown dishes.

## 🚀 How It Works: The Hybrid Architecture

The system prioritizes accuracy and cost-efficiency through three layers of analysis:

1.  **Local CNN Analysis**: When an image is uploaded, it is first passed through a MobileNetV2-based Convolutional Neural Network. This model is trained to recognize standard food categories instantly without calling any external APIs.
2.  **Predefined Database Lookup**: 
    *   If the CNN identifies a food with **high confidence (>= 60%)**, the system checks a local `nutrition_db.json` and a massive `nutrition.csv` (8,000+ items) to pull verified nutritional facts.
3.  **Gemini AI Fallback**:
    *   If the CNN is unsure or the food is not in the local database, the system triggers the **Gemini AI Vision** fallback. 
    *   Gemini analyzes the image for multiple items (e.g., a full meal plate), estimates portions, and returns a detailed JSON breakdown.

---

## 🛠️ Setup Instructions

### 1. Requirements
*   Python 3.10+
*   Google Gemini API Key

### 2. Installation
Navigate to the `backend` directory and install dependencies:
```bash
cd backend
pip install -r requirements.txt
```

### 3. API Key Configuration (CRITICAL)
For the AI fallback to work, you **must** provide a valid Google AI API Key.
1.  In the `backend` folder, find or create a file named `.env`.
2.  Add your key exactly as shown below:
    ```env
    GEMINI_API_KEY=YOUR_ACTUAL_API_KEY_HERE
    ```
> [!IMPORTANT]
> **Security Note:** Never commit your `.env` file to GitHub. I have already added `.env` to `.gitignore` to protect your secrets. If you believe your key was exposed, rotate it immediately at [Google AI Studio](https://aistudio.google.com/).

---

## 🏃 How to Run

### Start the Backend
From the `backend` directory:
```bash
python main.py
```
*   The server will start on `http://127.0.0.1:8000`.
*   It is configured to work with **VS Code Dev Tunnels** on port 8000.

### Test the System
I have provided a `tester.html` file in the root directory. 
1.  Open `tester.html` in any web browser.
2.  Upload a food image (e.g., pizza, salad, or a milkshake).
3.  The UI will show whether the data came from the **Local CNN** or **Gemini AI**.

---

## 📊 API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/analyze` | Upload an image file (key name: `image`) to get nutritional JSON. |
| `GET` | `/` | Health check to verify server status. |

---

## 📂 Project Structure
*   `/backend/main.py`: The FastAPI server & hybrid logic.
*   `/backend/model/cnn_model.py`: Local TensorFlow model implementation.
*   `/nutrition.csv`: Massive dataset for local lookups.
*   `tester.html`: Simple frontend for diagnostic testing.
