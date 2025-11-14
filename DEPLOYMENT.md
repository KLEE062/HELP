# Help Us Platform - Deployment & GitHub Guide

## Project Status: ✅ Production Ready (with notes)

This document covers deployment, GitHub setup, and final configuration before going live.

---

## What's Included

### Core Application
- **Framework:** PHP 8.3+ with WAMP Apache server
- **Database:** MySQL/MariaDB (`help_us`)
- **OOP Layer:** `database.php` with mysqli wrapper
- **Responsive Design:** CSS with mobile/tablet/desktop breakpoints

### Key Features
- User registration & authentication (PWD, Donor, Admin roles)
- Case creation, browsing, and detail pages
- Donation system with payment method selection
- Admin dashboard for user & case management
- Activity logging

### API (NEW)
- **Version:** v1
- **Endpoints:** Cases, Donations, Users (JSON)
- **Authentication:** API key (simple shared secret)
- **Docs:** Visit `http://localhost/HELP/api/test.php` to test live
- **Helper Class:** `api/ApiHelper.php` for consistency

---

## Pre-Deployment Checklist

### 1. Security Hardening
- [ ] Replace `API_KEY` in `config.php` with secure token:
  ```php
  define('API_KEY', bin2hex(random_bytes(32)));
  ```
- [ ] Set `DEVELOPMENT_MODE` to `false` in `config.php`:
  ```php
  define('DEVELOPMENT_MODE', false);
  ```
- [ ] Set error logging instead of display:
  ```php
  ini_set('log_errors', 1);
  ini_set('error_log', BASE_PATH . '/logs/error.log');
  ```
- [ ] Move `config.php` outside webroot (optional but recommended)
- [ ] Create `logs/` directory with proper permissions:
  ```bash
  mkdir -p logs
  chmod 755 logs
  ```

### 2. Database Configuration
- [ ] Confirm MySQL/MariaDB connection credentials in `config.php`
- [ ] Run `help_us.sql` to set up schema (if not already done)
- [ ] Create database backups
- [ ] Test DB connection: Visit any login page and check for errors

### 3. Session & Cookies Security
- [ ] In `database.php`, ensure session cookies are secure (for HTTPS):
  ```php
  session_set_cookie_params([
      'secure' => true,
      'httponly' => true,
      'samesite' => 'Lax'
  ]);
  ```
- [ ] Enable HTTPS on the server (use Let's Encrypt for free certificates)

### 4. File Permissions
- [ ] Set appropriate file permissions:
  ```bash
  chmod 755 .
  chmod 644 *.php *.css *.js *.html
  chmod 755 api/ css/
  chmod 644 api/*.php
  chmod 755 uploads/
  chmod 777 logs/
  ```
- [ ] Ensure `config.php` is not publicly readable (move out of webroot or restrict)

### 5. Testing
- [ ] Run all page flows: register → login → create case → donate
- [ ] Test admin dashboard access
- [ ] Test API endpoints via `api/test.php`
- [ ] Check responsive design on mobile/tablet/desktop

### 6. Cleanup
- [ ] Verify no debug files remain
- [ ] Check for any remaining `.bak` files (should be clean)
- [ ] Ensure no hardcoded credentials or secrets in code

---

## GitHub Setup

### 1. Create Repository on GitHub
1. Go to [github.com/new](https://github.com/new)
2. Name it: `help-us-platform`
3. Add description: "PWD Assistance Platform - Case & Donation Management"
4. Choose **Private** (for now) or **Public** based on your preference
5. Click "Create repository"

### 2. Initialize Git Locally (if you have Git installed)
```bash
cd c:\wamp64\www\HELP

# Initialize git
git init
git config user.email "your-email@example.com"
git config user.name "Your Name"

# Create .gitignore
echo "config.php" > .gitignore
echo "logs/" >> .gitignore
echo "uploads/" >> .gitignore
echo ".env" >> .gitignore
echo ".vscode/" >> .gitignore
echo ".DS_Store" >> .gitignore
echo "*.bak" >> .gitignore
echo ".htaccess" >> .gitignore

# Add all files
git add .

# First commit
git commit -m "Initial commit: Help Us Platform - API-enabled PWD assistance platform"

# Add remote (replace YOUR_USERNAME and YOUR_REPO)
git remote add origin https://github.com/YOUR_USERNAME/help-us-platform.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### 3. Alternative: If Git is Not Installed
Download files manually or:
1. Install Git from [git-scm.com](https://git-scm.com)
2. Follow the steps above

---

## Deployment to Production Server

### Option 1: Linux/Apache (Recommended)
```bash
# SSH into server
ssh user@your-server.com

# Clone repository
cd /var/www
git clone https://github.com/YOUR_USERNAME/help-us-platform.git help-us
cd help-us

# Set permissions
chmod 755 .
chmod 644 *.php *.css *.js *.html
chmod 755 api/ css/ uploads/ logs/

# Update config.php for production
nano config.php
# Update: DB_HOST, DB_USER, DB_PASS, API_KEY, DEVELOPMENT_MODE=false

# Create uploads and logs directories
mkdir -p uploads logs
chmod 755 uploads logs

# Set Apache ownership
sudo chown -R www-data:www-data /var/www/help-us
sudo chmod 644 config.php
```

### Option 2: Windows/IIS
1. Copy files to `C:\inetpub\wwwroot\help-us\`
2. Set NTFS permissions for IIS app pool identity
3. Create `logs/` and `uploads/` directories
4. Update `config.php` for IIS (adjust paths as needed)
5. Configure IIS virtual directory with PHP handler

### Option 3: Shared Hosting
1. Use FTP/SFTP to upload files
2. Contact hosting provider to:
   - Set PHP version to 7.4+
   - Enable mysqli extension
   - Configure MySQL database
3. Upload `help_us.sql` and import via phpMyAdmin
4. Update `config.php` with hosting credentials

---

## API Deployment Notes

### API Key Management
- **Development:** Currently `replace_with_secure_token`
- **Production:** Generate & store securely:
  ```php
  // Generate on your dev machine:
  php -r 'echo bin2hex(random_bytes(32));'
  
  // Output example: a1b2c3d4e5f6...
  // Copy to config.php API_KEY
  ```
- **Future:** Consider JWT tokens or OAuth2 for external integrations

### Monitoring APIs
- Log all API requests to `logs/api.log`
- Monitor failed authentication attempts
- Set up alerts for unusual activity

---

## GitHub Collaboration & Updates

### Branching Strategy (Optional)
```bash
# Development branch for new features
git checkout -b develop
git push -u origin develop

# Feature branches
git checkout -b feature/jwt-auth
# ... make changes ...
git commit -m "Add JWT authentication"
git push origin feature/jwt-auth
# Create pull request on GitHub

# Merge to main after review
git checkout main
git pull
git merge feature/jwt-auth
git push
```

### Pulling Updates from GitHub
```bash
# On production server
cd /var/www/help-us
git pull origin main
```

---

## Project Structure (for reference)

```
help-us/
├── config.php                    # Configuration (DB, API, flags)
├── database.php                  # OOP mysqli wrapper
├── functions.php                 # Utility functions
├── index.php                     # Home page
├── index.html                    # Static landing page (optional)
├── login.php                     # Login/auth page
├── register.php                  # Registration page
├── admin_dashboard.php           # Admin panel
├── browse_cases.php              # Case listing
├── case_detail.php               # Case detail + donation
├── create_case.php               # Create new case
├── profile.php                   # User profile
├── my_donations.php              # User donation history
├── style.css                     # Main styles
├── script.js                     # Frontend JS
├── api/                          # API endpoints
│   ├── ApiHelper.php             # Centralized API utilities
│   ├── cases.php                 # Cases API (GET, POST, PUT)
│   ├── users.php                 # Users API (GET, requires key)
│   ├── donations.php             # Donations API (GET, POST)
│   ├── test.php                  # Interactive API docs & testing
│   └── README.md                 # API documentation
├── css/                          # Page-specific styles
├── uploads/                      # File uploads directory
├── logs/                         # Application logs
├── help_us.sql                   # Database schema
├── .gitignore                    # Git ignore rules
├── README.md                     # Project README
└── [docs]                        # Documentation files
```

---

## Next Steps

1. **Secure the API Key** — Replace placeholder with secure token
2. **Test Everything** — Run through all features locally
3. **Set Up GitHub** — Create repo and push code
4. **Deploy to Production** — Follow deployment option above
5. **Monitor & Maintain** — Watch logs, handle issues, plan updates

---

## Troubleshooting

### Database Connection Fails
- Check MySQL is running
- Verify credentials in `config.php`
- Ensure database `help_us` exists

### API Returns 503 (API Disabled)
- Check `API_ENABLED` is `true` in `config.php`

### API Returns 401 (Unauthorized)
- Verify API key matches in header/query param
- Check it's not still `replace_with_secure_token`

### Session Not Persisting
- Ensure cookies are enabled in browser
- Check session_start() is called early in `database.php`
- Verify `sessions` table exists (if using DB sessions)

---

## Support & Questions

For issues or questions:
- Check API test page: `http://localhost/HELP/api/test.php`
- Review error logs in `logs/` directory
- Test with curl: `curl -H "X-API-KEY: your_key" http://localhost/HELP/api/cases.php`

---

**Last Updated:** 2025-11-14  
**Project Version:** 2.0  
**API Version:** v1

Happy deploying! 🚀
