 
# 🎓 Student Management System (SMS Portal)

A modern, full-featured Student Management System built with Django, featuring a beautiful glassmorphism UI, role-based access control, and comprehensive student data management.

![Django](https://img.shields.io/badge/Django-5.1-green)
![Python](https://img.shields.io/badge/Python-3.11+-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

## ✨ Features

### 📊 Core Functionality
- **Excel Import/Export** - Upload student data via Excel files (.xlsx, .xls)
- **Student Profiles** - Comprehensive student information with photos
- **File Management** - Organize students by class, division, year, and academic year
- **Advanced Search** - Quick search and filtering across all student records
- **PDF Generation** - Download student profiles as PDF documents

### 👥 User Roles & Permissions
- **Admin** - Full system access and management
- **HOD (Head of Department)** - View all files and manage department data
- **Teacher** - Access assigned student files with edit request capabilities
- **Guardian** - View assigned student information

### 🔐 Security Features
- Role-based access control (RBAC)
- Permission management system
- Activity logging and audit trails
- Secure authentication
- Password validation

### 📱 Modern UI/UX
- **Glassmorphism Design** - Beautiful modern interface
- **Dark/Light Theme** - Toggle between themes
- **Responsive Layout** - Works on desktop, tablet, and mobile
- **Real-time Notifications** - Toast notifications for user actions
- **Smooth Animations** - Enhanced user experience

### 📋 Additional Features
- **Announcements System** - Broadcast messages to all users
- **Edit Requests** - Teachers/Guardians can request student data edits
- **Reports Dashboard** - Analytics and statistics
- **Bulk Operations** - Manage multiple students efficiently

## 🚀 Quick Start

### Prerequisites
- Python 3.11 or higher
- pip (Python package manager)
- Virtual environment (recommended)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/student-management-system.git
cd student-management-system
```

2. **Create and activate virtual environment**

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/Mac:**
```bash
python -m venv venv
source venv/bin/activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Configure environment variables**

Create a `.env` file in the project root:
```env
DEBUG=True
SECRET_KEY=your-secret-key-here
ALLOWED_HOSTS=localhost,127.0.0.1
```

5. **Run migrations**
```bash
python manage.py migrate
```

6. **Create admin user**
```bash
python manage.py createsuperuser
```
Or the system will auto-create: `admin` / `Admin@123456`

7. **Collect static files**
```bash
python manage.py collectstatic --noinput
```

8. **Run the development server**
```bash
python manage.py runserver
```

9. **Access the application**
```
http://127.0.0.1:8000
```

## 📦 Project Structure

```
student_management_system/
├── accounts/              # User authentication & management
├── announcements/         # System announcements
├── dashboard/            # Dashboard views for different roles
├── notifications/        # Edit request notifications
├── permissions_app/      # Permission management
├── reports/             # Analytics and reporting
├── students/            # Student data management
│   ├── models.py        # Student & StudentFile models
│   ├── views.py         # CRUD operations
│   ├── forms.py         # Form definitions
│   └── utils.py         # Excel parsing utilities
├── static/              # CSS, JS, images
│   ├── css/
│   │   └── custom.css   # Main stylesheet
│   └── js/
│       └── main.js      # JavaScript functionality
├── templates/           # HTML templates
├── media/              # User uploads (photos, Excel files)
├── sms_project/        # Project settings
│   ├── settings.py
│   └── urls.py
├── manage.py
├── requirements.txt
└── README.md
```

## 📝 Usage Guide

### Uploading Student Data

1. Navigate to **Students → Upload Excel**
2. Fill in the form:
   - Class Name (e.g., "TY CSE")
   - Division (A, B, C, D)
   - Year (FY, SY, TY, Final)
   - Academic Year (e.g., "2025-26")
3. Upload Excel file with required columns:
   - Student Roll No
   - PRN No.
   - ABC ID
   - Student Full Name
   - Contact Number (Student)
   - Parent Contact Number (Father)
   - Birthdate
   - Gender
   - Email
   - Local Address
   - Permanent Address

### Managing Students

- **View Students**: Navigate to Student Files → Click on a file
- **Edit Student**: Click on student → Edit button (Admin only)
- **Request Edit**: Teachers/Guardians can request edits via Edit Requests
- **Download**: Export student data as Excel or individual PDFs

### Managing Permissions

Admins can assign file access to teachers and guardians:
1. Go to **Access Control → Permissions**
2. Select user and file
3. Grant access

## 🛠️ Technology Stack

### Backend
- **Django 5.1** - Web framework
- **Python 3.11+** - Programming language
- **SQLite/PostgreSQL** - Database
- **Pillow** - Image processing
- **openpyxl** - Excel file handling
- **xhtml2pdf** - PDF generation

### Frontend
- **HTML5/CSS3** - Markup and styling
- **JavaScript (Vanilla)** - Client-side functionality
- **Glassmorphism UI** - Modern design aesthetic
- **Font Awesome** - Icons

### Deployment
- **Gunicorn** - WSGI HTTP Server
- **WhiteNoise** - Static file serving
- **Railway/Render** - Deployment platforms

## 🔧 Configuration

### Database Configuration

**For Production (PostgreSQL):**
```env
DATABASE_URL=postgresql://user:password@host:port/dbname
DB_SSL_REQUIRE=True
```

**For Development (SQLite):**
Leave `DATABASE_URL` empty in `.env`

### Static Files

```python
# settings.py
STATIC_URL = '/static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'
```

### Security Settings

For production, set:
```env
DEBUG=False
SECRET_KEY=your-production-secret-key
ALLOWED_HOSTS=yourdomain.com
CSRF_TRUSTED_ORIGINS=https://yourdomain.com
SECURE_SSL_REDIRECT=True
```

## 📊 Database Schema

### Key Models

**Student**
- Roll Number, PRN, ABC ID
- Personal info (name, DOB, gender, contact)
- Academic info (class, division, year)
- Parent/Guardian details
- Photo upload

**StudentFile**
- File metadata
- Class/Division/Year
- Academic year
- Upload tracking

**User** (Custom)
- Roles: Admin, HOD, Teacher, Guardian
- Permission groups

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 🐛 Known Issues

- Photo uploads require `DEBUG=True` for local development
- Large Excel files (>10MB) may timeout - adjust `MAX_UPLOAD_SIZE` in settings

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- Email: your.email@example.com

## 🙏 Acknowledgments

- Django Documentation
- Font Awesome for icons
- Plus Jakarta Sans font
- Bootstrap inspiration for UI components

## 📞 Support

For support, email sauravkolte2104@gmail.com or open an issue in the GitHub repository.

## 🗺️ Roadmap

- [ ] Mobile app (React Native)
- [ ] Attendance tracking
- [ ] Grade management
- [ ] Parent portal
- [ ] SMS notifications
- [ ] Bulk edit capabilities
- [ ] Advanced reporting
- [ ] API for third-party integrations

---

**⭐ If you find this project helpful, please give it a star!**
