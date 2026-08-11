<div align="center">

# 🏥 Smart Hospital Management System

### A Comprehensive Healthcare Management Solution Built with Python Django

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-4.0+-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)](https://github.com/anurag-rvnkr1/Smart-Hospital-Management-System)

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Tech Stack](#-tech-stack) • [Screenshots](#-screenshots) • [Contributing](#-contributing)

</div>

---

## 📋 Overview

**Smart Hospital Management System** is an enterprise-grade, full-stack web application designed to streamline hospital operations and enhance healthcare service delivery. Built with Django framework, this system provides a robust, scalable, and secure platform for managing patient care, pharmacy operations, staff coordination, and administrative tasks.

The system implements a **role-based access control (RBAC)** architecture supporting five distinct user roles: Administrator, Doctor, Pharmacist, Receptionist, and Patient—each with tailored functionalities to optimize workflow efficiency.

### 🎯 Key Highlights

- **Multi-role Architecture**: Seamless coordination between 5 user types
- **Comprehensive Patient Management**: End-to-end patient lifecycle tracking
- **Intelligent Pharmacy Operations**: Real-time inventory management and drug dispensing
- **Prescription Management**: Digital prescription workflow from doctors to pharmacists
- **Responsive Design**: Mobile-friendly interface for on-the-go access
- **Secure Authentication**: Role-based permissions with Django's built-in security features

---

## ✨ Features

### 👨‍💼 Administrator Features
- **Dashboard Analytics**: Real-time insights into hospital operations
- **User Management**: Create, update, and manage system users across all roles
- **Patient Admission System**: Comprehensive patient registration and admission tracking
- **Pharmacy Oversight**: Manage drug categories, inventory, and dispensing operations
- **Prescription Review**: Monitor and approve prescriptions system-wide
- **Stock Management**: Track medicine inventory levels and expiration dates
- **Drug Dispensing**: Override and manage critical medication releases
- **Audit Trails**: Complete system activity logs and reporting

### 👨‍⚕️ Doctor Features
- **Patient Dashboard**: View assigned patients and medical histories
- **Digital Prescriptions**: Create, edit, and manage electronic prescriptions
- **Medication History**: Access patient medication records and interactions
- **Consultation Notes**: Document patient visits and treatment plans
- **Profile Management**: Update professional credentials and availability

### 💊 Pharmacist Features
- **Inventory Management**: Real-time stock tracking and alerts
- **Drug Database**: Maintain comprehensive medicine information
- **Prescription Processing**: Review and fulfill doctor prescriptions
- **Dispensing System**: Efficient medication distribution workflow
- **Patient Feedback**: Handle and respond to medication-related queries
- **Expiry Management**: Automated alerts for expiring medications
- **Stock Replenishment**: Generate purchase orders for low inventory

### 👨‍💻 Receptionist (Pharmacy Clerk) Features
- **Patient Registration**: Quick and efficient patient onboarding
- **Appointment Scheduling**: Manage patient appointments and queues
- **Admission Management**: Process patient admissions and discharges
- **Record Keeping**: Maintain accurate patient demographic data
- **Front Desk Operations**: Handle walk-in patients and inquiries

### 🤒 Patient Features
- **Medical Records**: Access personal health information and history
- **Prescription Tracking**: View current and past prescriptions
- **Medication Schedule**: Track prescribed medications and dosages
- **Feedback System**: Report medication issues or pharmacy concerns
- **Profile Management**: Update contact information and medical history
- **Appointment History**: View past and upcoming appointments

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|-------------|
| **Backend** | Python 3.8+, Django 4.0+ |
| **Frontend** | HTML5, CSS3, JavaScript, Bootstrap 5 |
| **Database** | SQLite (Development) / PostgreSQL (Production) |
| **Authentication** | Django Auth System with Custom User Models |
| **Security** | CSRF Protection, XSS Prevention, SQL Injection Protection |
| **Architecture** | MVT (Model-View-Template) Pattern |

---

## 🚀 Installation

### Prerequisites
```bash
# Check Python version (3.8 or higher required)
python --version

# Verify pip installation
pip --version
```

### Step-by-Step Setup

1. **Clone the Repository**
```bash
git clone https://github.com/anurag-rvnkr1/Smart-Hospital-Management-System.git
cd Smart-Hospital-Management-System
```

2. **Create Virtual Environment** *(Recommended)*
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

3. **Install Dependencies**
```bash
pip install -r requirements.txt
```

4. **Configure Database**
```bash
# Run migrations to set up database schema
python manage.py makemigrations
python manage.py migrate
```

5. **Create Superuser** *(Optional)*
```bash
python manage.py createsuperuser
```

6. **Load Initial Data** *(If seed data available)*
```bash
python manage.py loaddata initial_data.json
```

7. **Run Development Server**
```bash
python manage.py runserver
```

8. **Access the Application**
```
Open your browser and navigate to: http://127.0.0.1:8000/
```

---

## 🔐 Default Login Credentials

> ⚠️ **Security Note**: Change these credentials immediately in production!

| Role | Username | Password |
|------|----------|----------|
| **Administrator** | admin | 1234 |
| **Doctor** | doctor1 | 1234 |
| **Pharmacist** | pharmacist1 | 1234 |
| **Receptionist** | pharmacyclerk1 | 1234 |
| **Patient** | patient1 | 1234 |

---

## 📸 Screenshots

<div align="center">

### Admin Dashboard
<img src="screenshot/Admin%20Login.png" alt="Admin Dashboard" width="700"/>

### Pharmacist Interface
<img src="screenshot/Pharmacist.png" alt="Pharmacist Interface" width="700"/>

### Multi-Role Login System
<table>
  <tr>
    <td><img src="screenshot/Doctor%20Login.png" alt="Doctor Login" width="300"/></td>
    <td><img src="screenshot/Receptionist%20Login.png" alt="Receptionist Login" width="300"/></td>
    <td><img src="screenshot/Patient%20login.png" alt="Patient Login" width="300"/></td>
  </tr>
</table>

</div>

---

## 💡 Usage Tips

### Form Filling Automation
For rapid testing and data entry, use browser extensions:

**Chrome Extension**: [Fake Filler](https://chrome.google.com/webstore/detail/fake-filler/bnjjngeaknajbdcgpfkgnonkmififhfo)

This helps quickly populate patient registration forms with valid test data during development.

### Production Deployment Checklist

- [ ] Update `SECRET_KEY` in settings.py
- [ ] Set `DEBUG = False`
- [ ] Configure production database (PostgreSQL recommended)
- [ ] Set up static files serving (WhiteNoise/AWS S3)
- [ ] Configure email backend for notifications
- [ ] Enable HTTPS/SSL certificates
- [ ] Set up backup and recovery procedures
- [ ] Implement logging and monitoring

---



---

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the root directory:
```env
SECRET_KEY=your-secret-key-here
DEBUG=True
DATABASE_URL=sqlite:///db.sqlite3
ALLOWED_HOSTS=localhost,127.0.0.1
```

### Database Configuration

For PostgreSQL in production:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'hospital_db',
        'USER': 'your_username',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

---

## 🧪 Testing

Run the test suite:
```bash
# Run all tests
python manage.py test

# Run specific app tests
python manage.py test hospital

# Run with coverage
coverage run --source='.' manage.py test
coverage report
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**
```bash
   git checkout -b feature/AmazingFeature
```
3. **Commit your changes**
```bash
   git commit -m 'Add some AmazingFeature'
```
4. **Push to the branch**
```bash
   git push origin feature/AmazingFeature
```
5. **Open a Pull Request**

### Code Style Guidelines
- Follow PEP 8 for Python code
- Write descriptive commit messages
- Add comments for complex logic
- Update documentation as needed

---

## 🐛 Known Issues & Roadmap

### Current Limitations
- Single hospital instance (no multi-tenancy)
- Basic reporting functionality
- Limited API endpoints

### Future Enhancements
- [ ] RESTful API development
- [ ] Mobile application integration
- [ ] Advanced analytics dashboard
- [ ] Telemedicine integration
- [ ] Insurance claim processing
- [ ] Multi-language support
- [ ] Cloud deployment guides
- [ ] Automated testing suite
- [ ] Real-time notifications
- [ ] Smart Features 

---





## 🙏 Acknowledgments

- Django Software Foundation for the excellent framework
- Bootstrap team for the responsive UI components
- The open-source community for continuous inspiration

---

## 📞 Support

For support, email anurag.rvnkr@gmail.com or open an issue in the GitHub repository.

---

<div align="center">

### ⭐ Star this repository if you find it helpful!



[Report Bug](https://github.com/anurag-rvnkr1/Smart-Hospital-Management-System/issues) • [Request Feature](https://github.com/anurag-rvnkr1/Smart-Hospital-Management-System/issues)

</div>
