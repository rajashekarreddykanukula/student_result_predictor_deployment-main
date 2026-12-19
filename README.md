# Student Result Predictor – ML Model Deployment

## Project Overview

A Python-based machine learning application that predicts student pass/fail outcomes using a pre-trained Random Forest Classifier. The application provides an interactive Streamlit interface for entering student details, generating real-time predictions and displaying model confidence scores.

## Live Application

[Launch Student Result Predictor](https://studentresultpredictordeployment-main-if64tymhclhapbunhnkzp6.streamlit.app/)

**Hosting:** Streamlit Community Cloud

The application may enter sleep mode during inactivity. Visitors can wake it up directly from the application page.

## Key Features

- Interactive Streamlit web interface
- Student academic outcome prediction
- Automated input preprocessing and label encoding
- Pre-trained Random Forest model inference
- Prediction confidence scores
- Cloud-based application hosting
- GitHub-integrated continuous deployment

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Streamlit | Web interface |
| Scikit-learn | Machine learning inference |
| Random Forest | Classification algorithm |
| Pandas | Data preprocessing |
| Joblib | Model deserialization |
| GitHub | Source code management |
| Streamlit Community Cloud | Cloud hosting and deployment |

## Application Architecture

```mermaid
flowchart TD
    A[User Browser] --> B[Streamlit Application]
    B --> C[Input Preprocessing]
    C --> D[Label Encoding]
    D --> E[Random Forest Model]
    F[model.pkl] --> E
    E --> G[Pass or Fail Prediction]
    E --> H[Confidence Score]
```

## Repository Structure

```text
student_result_predictor_deployment-main/
├── app.py
├── model.pkl
├── requirements.txt
└── README.md
```

## Local Execution

Clone the repository:

```bash
git clone https://github.com/rajashekarreddykanukula/student_result_predictor_deployment-main.git
```

Navigate to the project directory:

```bash
cd student_result_predictor_deployment-main
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

## Deployment Architecture

```mermaid
flowchart LR
    A[Local Development] --> B[Git Commit and Push]
    B --> C[GitHub Main Branch]
    C --> D[Streamlit Community Cloud]
    D --> E[Dependency Installation]
    E --> F[Application Runtime]
    F --> G[Public HTTPS Endpoint]
```

Changes pushed to the GitHub main branch are automatically detected by Streamlit Community Cloud, enabling continuous deployment without a separately configured deployment pipeline.

## Deployment Troubleshooting

During cloud deployment, a Scikit-learn compatibility issue caused the serialized Random Forest model to fail during deserialization.

The issue was resolved by pinning Scikit-learn to version 1.8.0 in `requirements.txt`, matching the model's training environment.

Streamlit automatically detected the GitHub commit, reinstalled the dependencies and restarted the application successfully.

## Engineering Concepts Demonstrated

- Machine learning model serving and inference
- Model serialization and deserialization
- Dependency version management
- Training-serving environment compatibility
- Git version control
- Cloud application deployment
- Continuous deployment
- Runtime log analysis and troubleshooting
- Managed cloud infrastructure

## Future Enhancements

- Model training pipeline
- Model evaluation and performance metrics
- Automated unit and integration testing
- Docker containerization
- CI/CD quality gates
- Model versioning and monitoring

## Disclaimer

This application is intended for educational and machine learning demonstration purposes. Predictions should not be used as the sole basis for academic decisions.
