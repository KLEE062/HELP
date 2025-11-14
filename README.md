# Help Us - PWD Assistance Platform

[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PHP](https://img.shields.io/badge/PHP-8.3%2B-blue.svg)](https://www.php.net)
[![MySQL](https://img.shields.io/badge/MySQL-8.0%2B-blue.svg)](https://www.mysql.com)

A comprehensive web platform for connecting Persons With Disabilities (PWD) with donors and supporters. Create assistance cases, manage donations, and build community support.

## 🎯 Features

- **User Roles:** Admin, PWD (Person with Disability), Donor
- **Case Management:** Create, browse, and manage assistance cases
- **Donation System:** Secure donation tracking with multiple payment methods
- **Admin Dashboard:** Manage users, cases, donations, and activity logs
- **Responsive Design:** Mobile-first, optimized for all devices
- **JSON API:** RESTful API for programmatic access (v1)
- **Security:** Input validation, CSRF protection, password hashing, role-based access control

## 🚀 Quick Start

### Requirements
- PHP 8.3+
- MySQL 8.0+ or MariaDB
- Apache with mod_rewrite
- WAMP or similar local dev environment

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/help-us-platform.git
   cd help-us-platform
   ```

2. **Set up database:**
   ```bash
   # Import database schema
   mysql -u root -p < help_us.sql
   ```

3. **Configure application:**
   ```bash
   # Edit config.php with your settings
   nano config.php
   # Update: DB_HOST, DB_USER, DB_PASS, API_KEY
   ```

4. **Create directories:**
   ```bash
   mkdir -p uploads logs
   chmod 755 uploads logs
   ```

5. **Access application:**
   - Home: `http://localhost/HELP`
   - Admin: Login with admin credentials
   - API Docs: `http://localhost/HELP/api/test.php`

## 📚 API Documentation

The platform includes a comprehensive JSON API for programmatic access.

### Quick API Example

**List cases:**
```bash
curl http://localhost/HELP/api/cases.php?page=1&limit=10
```

**Create case (requires API key):**
```bash
curl -X POST http://localhost/HELP/api/cases.php \
  -H "Content-Type: application/json" \
  -H "X-API-KEY: your_api_key" \
  -d '{
    "title": "Medical Assistance",
    "description": "Surgery assistance needed",
    "category": "medical",
    "goal_amount": 500000
  }'
```

**Full API Documentation:** See `api/README.md` or visit `http://localhost/HELP/api/test.php`

## 🏗️ Architecture

### Core Components
- **`config.php`** — Centralized configuration and constants
- **`database.php`** — OOP mysqli wrapper for database operations
- **`functions.php`** — Utility functions (sanitization, auth, logging)
- **`api/`** — RESTful API endpoints and helper utilities

### Pages
- `index.php` — Home page
- `login.php` — Authentication
- `register.php` — User registration
- `browse_cases.php` — Case listing
- `case_detail.php` — Case details and donation
- `create_case.php` — Create new case
- `admin_dashboard.php` — Admin panel
- `profile.php` — User profile management

### API Endpoints
- `api/cases.php` — Case CRUD operations
- `api/users.php` — User listing (read-only)
- `api/donations.php` — Donation management
- `api/ApiHelper.php` — Shared utilities
- `api/test.php` — Interactive API documentation

## 🔐 Security

- **Input Validation:** All user inputs sanitized and validated
- **CSRF Protection:** Token-based CSRF prevention
- **Password Hashing:** bcrypt password hashing
- **Role-Based Access:** Admin, PWD, and Donor roles
- **Activity Logging:** All important actions logged
- **Prepared Statements:** Protection against SQL injection
- **API Authentication:** API key validation on protected endpoints

## 📱 Responsive Design

The application is fully responsive with CSS breakpoints for:
- Mobile (< 480px)
- Tablet (480px - 1024px)
- Desktop (> 1024px)

## 📦 Database Schema

Main tables:
- `users` — User accounts and authentication
- `cases` — Assistance cases
- `donations` — Donation records
- `contacts` — Contact form submissions
- `activity_log` — User activity tracking
- `messages` — User messaging (future)
- `attachments` — File attachments (future)

## 🚀 Deployment

### Local Development (WAMP)
```bash
# Place files in C:\wamp64\www\HELP
cd c:\wamp64\www\HELP
# Start Apache & MySQL via WAMP control panel
```

### Production (Linux/Apache)
```bash
# See DEPLOYMENT.md for detailed instructions
# Quick summary:
git clone https://github.com/YOUR_USERNAME/help-us-platform.git /var/www/help-us
cd /var/www/help-us
chmod 755 .
# Update config.php with production credentials
# Enable HTTPS (Let's Encrypt recommended)
```

### Hosting Providers
See `DEPLOYMENT.md` for shared hosting configuration.

## 📋 Pre-Deployment Checklist

- [ ] Replace `API_KEY` in `config.php` with secure token
- [ ] Set `DEVELOPMENT_MODE` to `false`
- [ ] Update database credentials
- [ ] Create logs/ and uploads/ directories
- [ ] Enable HTTPS
- [ ] Set appropriate file permissions
- [ ] Test all critical flows (register, login, case creation, donation)
- [ ] Run API tests via `api/test.php`

Full checklist: See `DEPLOYMENT.md`

## 🤝 Contributing

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Make your changes and commit: `git commit -am 'Add feature'`
3. Push to the branch: `git push origin feature/your-feature`
4. Submit a pull request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 📞 Support

For issues, questions, or suggestions:
- Check the API test page: `http://localhost/HELP/api/test.php`
- Review error logs: `logs/error.log`
- Check DEPLOYMENT.md for common issues

## 🎉 Acknowledgments

Built with:
- PHP 8.3
- MySQL/MariaDB
- Apache
- Modern responsive CSS
- RESTful API design

---

**Version:** 2.0  
**Last Updated:** 2025-11-14  
**Status:** Production Ready

Made with ❤️ for community support.
│
├── profile.php          # User profile management
├── contact.php          # Contact form
├── about_us.php         # About page
│
├── admin_dashboard.php  # Admin control panel
│
└── help_us.sql         # Database schema
```

## 🗄️ Database Schema

The platform uses the following main tables:

- **users** - User accounts (PWDs, donors, admins)
- **cases** - Help request cases
- **donations** - Donation records
- **contacts** - Contact form submissions
- **messages** - Internal messaging
- **activity_log** - Audit trail
- **attachments** - File uploads

## 🚀 Installation

### Prerequisites
- WAMP/XAMPP server
- PHP 7.4 or higher
- MySQL 5.7 or higher
- Modern web browser

### Setup Steps

1. **Import Database**
   - Open phpMyAdmin
   - Create a new database or use existing one
   - Import `help_us.sql`

2. **Configure Database Connection**
   - Open `database.php`
   - Update credentials if needed:
     ```php
     define('DB_HOST', 'localhost');
     define('DB_USER', 'root');
     define('DB_PASS', '');
     define('DB_NAME', 'help_us');
     ```

3. **Create Uploads Directory**
   ```bash
   mkdir uploads
   chmod 755 uploads
   ```

4. **Start WAMP Server**
   - Start all services
   - Navigate to `http://localhost/HELP`

## 👥 Default User Roles

### Admin Account
To create an admin account, manually insert into the database:
```sql
INSERT INTO users (full_name, email, password, role) 
VALUES ('Admin User', 'admin@helpus.org', '$2y$10$...', 'admin');
```
Or register normally and update the role in the database.

### User Roles
- **admin** - Full system access
- **pwd** - Can create and manage cases
- **donor** - Can browse and donate to cases

## 🔐 Security Features

- Password hashing with bcrypt
- Prepared statements (SQL injection prevention)
- Input sanitization (XSS prevention)
- CSRF token protection
- Session management
- Role-based access control
- File upload validation

## 📊 Key Functionalities

### Case Management
1. PWD creates case
2. Admin verifies case
3. Verified cases appear to donors
4. Donors can donate
5. Donations update case progress

### Donation Flow
1. Donor views case details
2. Enters donation amount and details
3. Donation recorded in database
4. Case received amount updated
5. Donation appears in history

## 🎨 Design Features

- Responsive design (mobile-friendly)
- Modern UI with gradient colors
- Card-based layouts
- Progress bars for case funding
- Flash messages for user feedback
- Sticky navigation
- Dropdown menus

## 📱 Pages Overview

### Public Pages
- **index.php** - Homepage with featured cases
- **browse_cases.php** - All cases with filters
- **case_detail.php** - Individual case view
- **about_us.php** - Platform information
- **contact.php** - Contact form

### Authenticated Pages
- **profile.php** - User profile management
- **create_case.php** - Create new case (PWD)
- **admin_dashboard.php** - Admin panel

### Authentication Pages
- **register.php** - New user registration
- **login.php** - User login
- **logout.php** - Session logout

## 🛠️ Technologies Used

- **Backend**: PHP (PDO)
- **Database**: MySQL
- **Frontend**: HTML5, CSS3, JavaScript
- **Server**: Apache (WAMP)

## 📈 Future Enhancements

- Email notifications
- Payment gateway integration
- SMS notifications
- Advanced search with full-text
- Case updates/progress reports
- Social media sharing
- Multi-language support
- Mobile app

## 🤝 Contributing

This is an educational project. To contribute:
1. Fork the repository
2. Create feature branch
3. Make changes
4. Test thoroughly
5. Submit pull request

## 📄 License

This project is open-source and available for educational purposes.

## 👨‍💻 Developer

Created as part of a web development project for PWD assistance.

## 🆘 Support

For issues or questions:
- Check the code comments
- Review the database schema
- Test with sample data
- Contact: info@helpus.org

---

**Version**: 1.0.0  
**Last Updated**: 2025  
**Status**: Production Ready
