# 🏥 eHospital | Healthcare Management System for Harar City

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![TF-IDF](https://img.shields.io/badge/TF--IDF-4B8BBE?style=flat-square)](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html)
[![Text Processing](https://img.shields.io/badge/Text%20Processing-2E7D32?style=flat-square)](#)
[![Logistic Regression](https://img.shields.io/badge/Logistic%20Regression-6A1B9A?style=flat-square)](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)
[![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)](https://git-scm.com/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/)

**A web-based healthcare management platform designed to digitize healthcare operations, streamline patient services, and support intelligent doctor recommendations.**

eHospital is a Django-based healthcare management system developed to improve healthcare service delivery in Harar City. The platform provides an integrated environment for managing patients, doctors, appointments, electronic medical records, billing, and other essential hospital operations.

The system also incorporates a machine learning-based doctor recommendation feature to help patients identify suitable doctors based on their reported symptoms.

## 🎯 Project Objectives

- Digitize and streamline hospital management processes.
- Improve patient information management and accessibility.
- Simplify appointment scheduling and healthcare service coordination.
- Support informed doctor selection through intelligent recommendations.
- Centralize medical records and administrative operations.

## ✨ Core Features

### 👨‍⚕️ Patient Management

- Patient registration and profile management.
- Access to patient information and medical history.
- Centralized patient record management.

### 🤖 Intelligent Doctor Recommendation

- Recommends suitable doctors based on patient-reported symptoms.
- Uses Natural Language Processing (NLP) techniques.
- Implements TF-IDF for text feature extraction and Logistic Regression for classification.

### 📅 Appointment Management

- Schedule, update, and cancel appointments.
- Manage patient-doctor appointment records.
- Support appointment reminders.

### 📋 Electronic Medical Records (EMR)

- Maintain patient diagnosis histories.
- Manage prescriptions and medical reports.
- Organize patient medical information.

### 💳 Billing & Payment Management

- Generate invoices for healthcare services.
- Track payments and outstanding balances.
- Manage billing records.

### 🔐 Authentication & Role-Based Access Control

- Secure user authentication.
- Role-based access for administrators, doctors, pharmacists, laboratory technicians, and patients.
- Role-specific access to system functionalities.

## 🧠 Machine Learning Approach

The doctor recommendation component uses text classification techniques to process patient-reported symptoms and recommend an appropriate medical specialization.

**Machine Learning Pipeline:**

1. Collect and preprocess symptom descriptions.
2. Transform textual data into numerical features using TF-IDF.
3. Apply Logistic Regression for classification.
4. Use the predicted category to identify suitable doctors.

**Algorithms and Techniques:**

- Natural Language Processing (NLP)
- TF-IDF (Term Frequency–Inverse Document Frequency)
- Logistic Regression

_The recommendation feature is intended as a decision-support tool and does not replace professional medical diagnosis._

## 🛠️ Technology Stack

| Category         | Technologies            |
| ---------------- | ----------------------- |
| Backend          | Python, Django          |
| Frontend         | HTML5, CSS3, JavaScript |
| Database         | SQLite                  |
| Machine Learning | Scikit-learn            |
| NLP              | TF-IDF, Text Processing |
| Classification   | Logistic Regression     |
| Version Control  | Git, GitHub             |

## 🏗️ System Architecture

The application follows a modular web application architecture:

- **Presentation Layer:** Provides interfaces for patients, doctors, and hospital administrators.
- **Application Layer:** Handles business logic, authentication, patient management, appointments, and hospital operations.
- **Data Layer:** Manages patient records, appointments, medical information, and other application data.
- **Recommendation Component:** Processes symptom descriptions and generates doctor recommendations using machine learning.

## 🚀 Getting Started

Follow these instructions to set up the project locally.

### Prerequisites

Ensure you have the following installed:

- Python 3.10 or later
- Git
- pip
- A compatible database configured for the project

### 1. Clone the Repository

```bash
git clone https://github.com/ClickWithMuleta/e-hospital-for-harar-city.git
```

### 2. Navigate to the Project Directory

```bash
cd e-hospital-for-harar-city
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Configure the required database credentials and other environment-specific settings according to the project's configuration.

Do not commit secrets or credentials to the repository.

### 6. Apply Database Migrations

```bash
python manage.py migrate
```

### 7. Start the Development Server

```bash
python manage.py runserver
```

Open your browser and navigate to:

```text
http://127.0.0.1:8000/
```

## 📸 Application Screenshots

**Dashboard**

<div align="center">
  <img src="assets/ehospitalforharardasboard.png" />
</div>

**Departement**

<div align="center">
  <img src="assets/departements.png" />
</div>

## 👥 Development Team

Developed as a Bachelor of Science in Computer Science final-year capstone project by a team of four at **Haramaya University**.

**My Contribution — Muleta Sisay**

- Participated in system design and development.
- Contributed to application implementation and backend development.
- Worked on integrating intelligent doctor recommendation functionality.
- Contributed to the overall development and implementation of the system.

## 🔮 Future Improvements

- Enhanced healthcare analytics and reporting.
- Improved patient-doctor communication.
- Advanced recommendation capabilities.
- Additional integrations with digital healthcare services.

## 📌 Project Information

| Attribute      | Details                         |
| -------------- | ------------------------------- |
| Project        | eHospital System for Harar City |
| Type           | Academic Capstone Project       |
| Institution    | Haramaya University             |
| Team Size      | 4 Members                       |
| Backend        | Django                          |
| Database       | SQLite                          |
| Project Status | Academic Project                |

## 👨‍💻 Author

**Muleta Sisay**

Software Developer | Python & Django | React | AI/ML

[Portfolio Website](https://muleta-portfolio.pages.dev)
[GitHub Account](https://github.com/ClickWithMuleta)

---

_Developed with the goal of applying software engineering and machine learning to real-world healthcare challenges._
