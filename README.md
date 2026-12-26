
# 🌾 KrishiMitr (कृषि-मित्र) – AI-Powered Agricultural Guidance Platform

[![Vercel](https://img.shields.io/badge/Vercel-Deployed-success?style=for-the-badge&logo=vercel)](https://krishimitr-three.vercel.app/)
[![Render](https://img.shields.io/badge/Render-Backend-blue?style=for-the-badge&logo=render)](https://krishimitr-backend.onrender.com)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

## 📖 Overview

**KrishiMitr** is an end-to-end AI-powered agricultural guidance platform designed to help farmers make informed decisions using Artificial Intelligence, Machine Learning, Deep Learning, and real-time weather data.

The platform provides crop disease detection, intelligent crop recommendations, rainfall prediction, and a multilingual agricultural assistant through a responsive and user-friendly interface.

Its primary objective is to bridge the gap between modern agricultural technology and Indian farmers.

## 🔗 Project Links

- **Live Application:** [KrishiMitr](https://krishimitr-three.vercel.app/)
- **Backend API:** [FastAPI Backend](https://krishimitr-backend.onrender.com)
- **GitHub Repository:** [Krishi-Mitra](https://github.com/rajsharma-cse/Krishi-Mitra)

---

## 📸 Screenshots

### Landing Page

![Landing Page](images/Screenshot%202026-07-26%20022037.png)

### AI Crop Disease Detection

![Disease Detection](images/Screenshot%202026-07-26%20022047.png)

### Smart Crop Recommendation

![Crop Recommendation](images/Screenshot%202026-07-26%20022057.png)

---

## 🌟 Key Features

### 🔬 AI-Powered Crop Disease Detection

- Upload crop leaf images for disease identification.
- Uses a PyTorch-based Convolutional Neural Network (CNN).
- Utilizes HSV color analysis for image-based feature analysis.
- Identifies various crop diseases, including Yellow Rust, Rice Blast, and Potato Late Blight.
- Provides suggested organic and chemical treatment options.

### 🌱 Smart Crop Recommendation

- Recommends suitable crops based on soil and environmental conditions.
- Analyzes Nitrogen, Phosphorus, and Potassium (NPK) values.
- Considers soil pH, soil type, and agricultural season.
- Uses Scikit-Learn machine learning models.

### 🌧️ Rainfall Prediction

- Predicts rainfall using machine learning.
- Analyzes temperature, humidity, and atmospheric pressure.
- Integrates real-time weather information using Open-Meteo API.
- Helps farmers plan irrigation and agricultural activities.

### 🤖 AI Agricultural Assistant – Krishak

- Provides interactive agricultural guidance.
- Supports queries related to crops, fertilizers, irrigation, and farming practices.
- Supports Hindi and English languages.

### 🌐 Bilingual Interface

- Hindi and English language support.
- Seamless language switching.
- Accessible and farmer-friendly user interface.

### ⚡ Backend Health Monitoring

- Real-time backend connectivity indicator.
- API and machine learning model health monitoring.
- Handles backend cold-start delays.

### 🐳 Docker Support

- Containerized frontend and backend.
- Docker Compose support.
- Simplified development and deployment.

---

## 🏗️ System Architecture

```mermaid
graph TD
    A[Farmer / User] --> B[React Frontend]
    B -->|REST API| C[FastAPI Backend]

    subgraph Machine Learning Pipeline
        C --> D[PyTorch CNN Model]
        C --> E[Crop Recommendation Model]
        C --> F[Rainfall Prediction Model]
    end

    subgraph External Services
        C --> G[Open-Meteo Weather API]
    end

    D -->|Disease Prediction| C
    E -->|Crop Recommendations| C
    F -->|Rainfall Forecast| C
    G -->|Live Weather Data| C

    C -->|JSON Response| B
    B --> H[Results Dashboard]
```

---

## 🧠 Machine Learning Workflow

### Crop Disease Detection

```mermaid
flowchart LR
    A[Image Upload] --> B[Image Preprocessing]
    B --> C[CNN Inference]
    C --> D[Disease Classification]
    D --> E[Treatment Suggestions]
```

### Crop Recommendation

```mermaid
flowchart LR
    A[NPK and Soil Data] --> B[Data Preprocessing]
    B --> C[ML Model]
    C --> D[Crop Prediction]
    D --> E[Recommended Crops]
```

### Rainfall Prediction

```mermaid
flowchart LR
    A[Weather Parameters] --> B[Feature Processing]
    B --> C[Regression Model]
    C --> D[Rainfall Prediction]
    D --> E[Weather Advisory]
```

---

## 💻 Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, Vite 7 |
| Styling | Tailwind CSS v4 |
| Routing | React Router |
| Backend | Python, FastAPI, Uvicorn |
| Deep Learning | PyTorch, Torchvision, CNN |
| Machine Learning | Scikit-Learn |
| Data Processing | Pandas, NumPy |
| External API | Open-Meteo Weather API |
| Containerization | Docker, Docker Compose |
| Frontend Hosting | Vercel |
| Backend Hosting | Render |
| Version Control | Git, GitHub |

---

## 🔌 API Documentation

| Endpoint | Method | Description |
|---|---|---|
| `/health` | GET | Checks backend and model availability |
| `/predict-disease` | POST | Predicts crop disease from an image |
| `/recommend-crop` | POST | Recommends crops based on soil parameters |
| `/predict-rainfall` | POST | Predicts rainfall using weather parameters |
| `/weather` | GET | Retrieves real-time weather information |

### Request Parameters

| Endpoint | Parameters |
|---|---|
| `/predict-disease` | file or sampleId |
| `/recommend-crop` | nitrogen, phosphorus, potassium, ph, season, soilType |
| `/predict-rainfall` | region, season, temperature, humidity, pressure |
| `/weather` | region |

FastAPI provides interactive API documentation at:

```text
http://localhost:8000/docs
```

---

## 📂 Project Directory Structure

```text
Krishi-Mitra/
│
├── backend/
│   ├── app.py
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── recommendation_data.py
│   ├── weather_data.py
│   ├── train_disease_model.py
│   ├── train_market_model.py
│   ├── train_rainfall_model.py
│   │
│   └── models/
│       ├── crop_disease_model.pt
│       ├── market_model.joblib
│       └── rainfall_model.joblib
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── config/
│   │   │   └── api.js
│   │   ├── context/
│   │   └── pages/
│   ├── Dockerfile
│   ├── package.json
│   ├── vite.config.js
│   └── vercel.json
│
├── images/
├── docker-compose.yml
├── docker-compose.prod.yml
├── render.yaml
├── vercel.json
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Ensure the following tools are installed:

- Python 3.11 or above
- Node.js 20.19+ or 22.12+
- npm
- Git
- Docker and Docker Compose (Optional)

### 1. Clone the Repository

```bash
git clone https://github.com/rajsharma-cse/Krishi-Mitra.git
cd Krishi-Mitra
```

### 2. Backend Setup

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

For Linux or macOS:

```bash
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r backend/requirements.txt
```

Start the FastAPI backend:

```bash
python -m backend.app
```

Backend URL:

```text
http://localhost:8000
```

### 3. Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

---

## 🐳 Run Using Docker

Build and run the application using Docker Compose:

```bash
docker compose up --build
```

Stop the containers:

```bash
docker compose down
```

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:8000 |
| API Documentation | http://localhost:8000/docs |

---

## 🔐 Environment Variables

Create a `.env` file in the appropriate directory.

### Frontend

```env
VITE_API_BASE_URL=http://localhost:8000
```

### Backend

```env
ALLOWED_ORIGINS=http://localhost:5173
```

Never commit API keys, passwords, or sensitive environment variables to GitHub.

---

## ☁️ Deployment

### Frontend – Vercel

1. Sign in to Vercel.
2. Import the `rajsharma-cse/Krishi-Mitra` repository.
3. Select the frontend directory.
4. Configure the build command:

```bash
npm run build
```

5. Set the output directory to `dist`.
6. Configure `VITE_API_BASE_URL` with the deployed backend URL.
7. Deploy the application.

### Backend – Render

1. Sign in to Render.
2. Create a new Web Service.
3. Connect the GitHub repository.
4. Configure the build command:

```bash
pip install -r backend/requirements.txt
```

5. Configure the start command:

```bash
python -m backend.app
```

6. Configure `ALLOWED_ORIGINS` with the deployed frontend URL.
7. Deploy the backend.

---

## 🎯 Project Objectives

- Improve agricultural decision-making using AI and ML.
- Enable early detection of crop diseases.
- Recommend suitable crops based on soil conditions.
- Provide weather-based agricultural guidance.
- Make agricultural technology accessible to Indian farmers.
- Reduce the communication gap through bilingual support.

---

## 🔮 Future Enhancements

- Integration with IoT-based soil monitoring sensors.
- Voice-based agricultural assistant.
- Regional language support.
- Real-time market price prediction.
- Satellite-based crop health monitoring.
- Mobile application development.
- Offline agricultural guidance.
- Personalized farming recommendations.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/new-feature
```

3. Commit your changes.

```bash
git commit -m "Added new feature"
```

4. Push your branch.

```bash
git push origin feature/new-feature
```

5. Open a Pull Request.

---

## 👨‍💻 Maintainer

### Raj Sharma

- 🎓 B.Tech – Computer Science & Engineering
- 🏫 United University, Prayagraj, India
- 💻 Java Developer | Backend Developer | AI/ML Enthusiast
- 🔗 GitHub: [rajsharma-cse](https://github.com/rajsharma-cse)

## 🙏 Acknowledgements

- Ayush Kumar Pandey and original project contributors.
- PyTorch and Scikit-Learn communities.
- Open-Meteo for weather data.
- Open-source agricultural datasets and research communities.

---

## 📜 License

This project is available under the [MIT License](LICENSE), subject to the original license terms and copyright notices.

## ⭐ Support

If you find this project useful, consider giving it a star on GitHub!

---

<p align="center">
  🌾 Empowering Farmers Through Artificial Intelligence 🌾
</p>

<p align="center">
  Maintained by Raj Sharma
</p>
