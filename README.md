# Type 2 Diabetes AI Prediction Platform

<div align="center">

![Type 2 Diabetes AI](https://img.shields.io/badge/AI%20Platform-Type%202%20Diabetes%20Prediction-blue?style=for-the-badge)
![Accuracy](https://img.shields.io/badge/Model%20Accuracy-85.42%25-green?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Dataset-BRFSS%20200K%2B-orange?style=for-the-badge)

A state-of-the-art machine learning platform for predicting Type 2 Diabetes progression using the BRFSS dataset.

[🚀 Live Demo](https://type2diabetes-ai.vercel.app/) • [📖 Documentation](./documentation.md) • [🔬 Research](https://type2diabetes-ai.vercel.app/research) • [⚡ API Docs](./backend.md)

</div>

---

## 🎯 Overview

This platform uses the Behavioral Risk Factor Surveillance System (BRFSS) dataset — a nationally representative dataset with over 200,000 responses and 30+ multivariate health indicators — to predict Type 2 Diabetes progression through advanced machine learning techniques.

Academic Research Project conducted under the guidance of the School of Computer Science and Engineering (AI/ML Department), SRM University - AP, India.

### 🎖️ Key Achievements
- 85.42% Test Accuracy with LightGBM  
- 97.77% Specificity (Low False Positive Rate)  
- 57.95% Precision on Diabetes Class  
- Deployed on scalable cloud infrastructure  

---

## 🏗️ System Architecture

```
graph TB
    A[React Frontend] --> B[Flask API Backend]
    B --> C[LightGBM Model]
    C --> D[Preprocessing Pipeline]
    D --> E[Feature Engineering]
    E --> F[BRFSS Dataset]
    
    G[Vercel Deployment] --> A
    H[Railway Deployment] --> B
    I[Model Artifacts] --> C
```

### 🧠 ML Pipeline

1. Data Preprocessing: Polynomial feature expansion (21 → 231 features)  
2. Feature Selection: SelectKBest with ANOVA (231 → 75 features)  
3. Class Balancing: BorderlineSMOTE for balanced training  
4. Model Training: Threshold-optimized LightGBM classifier  
5. Validation: 5-fold stratified cross-validation  

---

## 🚀 Features

### 🔬 Advanced ML Model
- LightGBM Classifier with optimized hyperparameters  
- Polynomial Feature Engineering for higher-order interactions  
- ANOVA-based Feature Selection  
- BorderlineSMOTE resampling for class balance  
- Threshold Tuning for improved precision-recall  

### 💻 Modern Web Interface
- Interactive Risk Assessment Form with 21 health indicators  
- Real-time Predictions with instant output  
- Responsive dashboard across devices  
- Visual Insights through analytic charts  
- Developed using React + TypeScript  

### 🔄 Production Infrastructure
- Backend: Flask API deployed on Railway  
- Frontend: React hosted on Vercel  
- CORS-enabled API, logging, and monitoring support  

---

## 📊 Model Performance

| Metric | Value | Description |
|--------|-------|-------------|
| Accuracy | 85.42% | Overall classification performance |
| Precision | 57.95% | Positive class precision |
| Recall | 17.05% | Diabetes detection sensitivity |
| Specificity | 97.77% | Non-diabetic identification accuracy |
| F1-Score | 26.00% | Combined precision-recall measure |

> Optimized for high specificity, prioritizing minimal false positives for clinical screening conditions.

---

## 🛠️ Tech Stack

### Frontend  
React 18, Vite, TypeScript, Tailwind CSS, shadcn/ui, React Hook Form, Recharts  

### Backend  
Flask, LightGBM, scikit-learn, pandas, Gunicorn  

### DevOps  
Vercel (Frontend), Railway (Backend), Git (Version Control), Environment Variables (Config)

---

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ and npm/yarn  
- Python 3.9+ and pip  
- Git  

### 1. Clone Repository
```
git clone https://github.com/Sai-Charan-Batchu/type2diabetes-ai.git
cd type2diabetes-ai
```

### 2. Frontend Setup
```
npm install
echo "VITE_BACKEND_URL=http://localhost:5001" > .env
npm run dev
```

### 3. Backend Setup
```
cd backend
pip install -r requirements.txt
ls model/model.pkl model/preprocessing_pipeline.pkl
python app.py
```

### 4. Access Application
- Frontend: http://localhost:8080  
- Backend API: http://localhost:5001  
- Health Check: http://localhost:5001/health  

---

## 📡 API Reference

### Prediction Endpoint
```
POST /predict
Content-Type: application/json
```

Request Example:
```
{
  "HighBP": 0,
  "HighChol": 0,
  "CholCheck": 1,
  "BMI": 25.5,
  "Smoker": 0,
  "Stroke": 0,
  "HeartDiseaseorAttack": 0,
  "PhysActivity": 1,
  "Fruits": 1,
  "Veggies": 1,
  "HvyAlcoholConsump": 0,
  "AnyHealthcare": 1,
  "NoDocbcCost": 0,
  "GenHlth": 3,
  "MentHlth": 2,
  "PhysHlth": 1,
  "DiffWalk": 0,
  "Sex": 1,
  "Age": 5,
  "Education": 6,
  "Income": 5
}
```

Response Example:
```
{
  "prediction": 0
}
```

### Health Check Endpoint
```
GET /health
```

Response:
```
{
  "status": "ok",
  "model_loaded": true
}
```

---

## 📊 Dataset Information

### BRFSS Dataset Highlights
- 200,000+ samples  
- 21 key health indicators  
- Covers Demographic, Clinical, and Lifestyle data  
- Target: Binary classification (Diabetic / Non-diabetic)

| Category | Features | Examples |
|----------|-----------|----------|
| Demographics | 4 | Age, Sex, Education, Income |
| Clinical | 8 | BMI, Blood Pressure, Cholesterol |
| Lifestyle | 5 | Physical Activity, Smoking, Alcohol |
| Health Status | 4 | General Health, Mental/Physical Health |

---

## 🔬 Research Methodology

1. Data Cleaning and Encoding  
2. Polynomial Feature Expansion  
3. Comparative Model Evaluation  
4. Hyperparameter Grid Search  
5. Cross-validation and Metrics Evaluation  

Full methodology available in [Research Documentation](./src/pages/Research.tsx).

---

## 🏥 Clinical Applications

This AI tool supports:
- Primary Care Screening  
- Population Health Analytics  
- Preventive Medicine Programs  
- Personalized Risk Assessments  
- Academic and Research Studies  

**Disclaimer**: For research and educational purposes only. Not for medical decision-making.

---

## 🤝 Contributing

### Guidelines
1. Fork the repository  
2. Create a feature branch (`git checkout -b feature/new-feature`)  
3. Commit and push your changes  
4. Submit a Pull Request  

License: MIT License. See LICENSE file for details.  

Educational use is allowed. Commercial use or redistribution of trained models requires explicit permission.

---

## 👤 Author & Acknowledgments

**Project Author**  
Sai Charan Batchu  
CSE AI/ML Department, SRM University - AP, India  

**Acknowledgments**
- SRM University - AP for academic and technical support  
- CDC BRFSS Dataset for data availability  
- Open source community contributors  

---

## 🔗 Links & Resources
- Live App: [https://type2diabetes-ai.vercel.app/](https://type2diabetes-ai.vercel.app/)  
- Documentation: [Documentation.md](./documentation.md)  
- Backend Guide: [Backend.md](./backend.md)  
- Performance Results: [Results Page](https://type2diabetes-ai.vercel.app/results)  
- Issue Tracker: [GitHub Issues](https://github.com/Sai-Charan-Batchu/type2diabetes-ai/issues)

---

<div align="center">
<sub>Built with ❤️ by Sai Charan Batchu (CSE AI/ML, SRM University - AP) to advance diabetes prediction research</sub>
</div>
