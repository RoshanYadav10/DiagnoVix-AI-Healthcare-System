# DiagnoVix - AI Healthcare Diagnosis System

An intelligent multimodal healthcare platform that combines symptom analysis, machine learning prediction, medical image diagnosis, and AI-powered chatbot assistance within a single web-based system.

## Overview

DiagnoVix is an AI-powered healthcare diagnosis platform designed for preliminary medical analysis and clinical decision support. The system integrates:

- Symptom-based disease prediction
- Machine learning clinical assessment
- Deep learning medical image analysis
- AI chatbot assistance
- PDF medical report generation
- Dashboard analytics

The platform is built with Python and Streamlit, with machine learning, deep learning, Retrieval-Augmented Generation (RAG), and generative AI components.

## Features

- Symptom-based disease prediction
- Machine learning clinical assessment
- MRI, CT scan, and X-ray image analysis
- AI chatbot using Gemini API
- Automated PDF medical reports
- Interactive Streamlit web interface
- SQLite database integration
- RAG-based healthcare assistance
- Dashboard analytics system
- Admin dashboard access

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Python | Core programming language |
| Streamlit | Web application interface |
| Scikit-learn | Machine learning models |
| TensorFlow | Deep learning models |
| XGBoost | Disease prediction |
| LangChain | RAG pipeline |
| Gemini API | AI chatbot |
| FAISS | Vector database |
| SQLite | Database management |
| ReportLab / xhtml2pdf | PDF report generation |

## Installation

1. Clone the repository:

```bash
git clone https://github.com/RoshanYadav10/DiagnoVix-AI-Healthcare-System.git
cd DiagnoVix-AI-Healthcare-System
```

2. Create and activate a virtual environment:

```bash
python -m venv venv
venv\Scripts\activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Configure environment variables in `.env`.

## Usage

Run the Streamlit application:

```bash
streamlit run app.py
```

## Project Structure

```text
.
├── app.py
├── requirements.txt
├── setup.py
├── src/
├── data/
├── models/
├── notebooks/
├── reports/
├── static/
└── vectorstore/
```

## License

This project is licensed under the MIT License. See `LICENSE` for details.
