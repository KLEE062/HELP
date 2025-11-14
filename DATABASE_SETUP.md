# 📊 Database Setup Guide

## Updated SQL Features (Version 2.0)

### ✨ What's New

1. **Sample Data Included**
   - 1 Admin user (pre-configured)
   - 5 PWD users (4 verified, 1 pending)
   - 3 Donor users
   - 5 Sample cases with realistic descriptions
   - 18 Sample donations
   - 3 Contact messages
   - Activity log entries

2. **Advanced Features**
   - Database views for reporting
   - Stored procedures for complex queries
   - Triggers for automatic status updates
   - Full-text search indexes
   - Performance optimizations

3. **Better Indexing**
   - Composite indexes for faster queries
   - Full-text search on cases
   - Optimized for common operations

---

## 🚀 Quick Import (Method 1: phpMyAdmin)

### Step 1: Start WAMP
- Click WAMP icon
- Ensure all services are **green**

### Step 2: Open phpMyAdmin
- URL: `http://localhost/phpmyadmin`
- Or: WAMP icon → phpMyAdmin

### Step 3: Import Database
1. Click **"Import"** tab
2. Click **"Choose File"**
3. Select: `C:\wamp64\www\HELP\help_us.sql`
4. Click **"Go"** at bottom
5. ✅ **Done!** Database created with sample data

---

## 💻 Alternative Import (Method 2: Command Line)

```bash
# Navigate to MySQL bin folder
cd C:\wamp64\bin\mysql\mysql8.x.x\bin

# Login to MySQL
mysql -u root -p

# Import the database
source C:/wamp64/www/HELP/help_us.sql

# Verify
SHOW DATABASES;
USE help_us;
SHOW TABLES;
EXIT;
```

---



⚠️ **Change these passwords after first login!**

---

## 📋 Database Structure

### Tables Created
1. **users** - User accounts (PWDs, donors, admins)
2. **cases** - Help request cases
3. **donations** - Donation records
4. **contacts** - Contact form submissions
5. **messages** - Internal messaging
6. **activity_log** - Audit trail
7. **attachments** - File uploads

### Views Created
1. **v_active_cases** - Active cases with donation stats
2. **v_donation_stats** - Daily donation statistics
3. **v_user_activity** - User activity summary

### Stored Procedures
1. **sp_get_case_details** - Get detailed case info
2. **sp_get_user_statistics** - Get user stats

### Triggers
1. **tr_update_case_status** - Auto-update case status when funded

---

## ✅ Verify Installation

### Check Tables
```sql
USE help_us;
SHOW TABLES;
```

**Expected Output:**
```
+-------------------+
| Tables_in_help_us |
+-------------------+
| activity_log      |
| attachments       |
| cases             |
| contacts          |
| donations         |
| messages          |
| users             |
+-------------------+
```

### Check Sample Data
```sql
-- Check users
SELECT user_id, full_name, email, role, is_verified FROM users;

-- Check cases
SELECT case_id, title, category, status FROM cases;

-- Check donations
SELECT COUNT(*) as total_donations, SUM(amount) as total_amount 
FROM donations WHERE status = 'confirmed';
```

### Use Views
```sql
-- View active cases
SELECT * FROM v_active_cases;

-- View donation statistics
SELECT * FROM v_donation_stats;

-- View user activity
SELECT * FROM v_user_activity;
```

### Call Stored Procedures
```sql
-- Get case details
CALL sp_get_case_details(1);

-- Get user statistics
CALL sp_get_user_statistics(2);
```

---

## 🎯 Test the System

### 1. Login as Admin
- URL: `http://localhost/HELP/login.php`
- Email: admin@helpus.org
- Password: password
- Access: `http://localhost/HELP/admin_dashboard.php`

### 2. Approve Pending User
- Go to User Management
- Find "David Wilson" (status: Pending)
- Click "✓ Approve"

### 3. Browse Sample Cases
- URL: `http://localhost/HELP/browse_cases.php`
- View 5 pre-loaded cases
- Click any case to see details

### 4. Test Donation
- Login as donor (michael.chen@example.com / password)
- Browse cases
- Make a test donation

---

## 📊 Sample Data Overview

### Cases Summary
1. **Help Me Get a Wheelchair** - UGX 3,250,000 / 5,000,000 (65% funded)
2. **School Fees for Technical Training** - UGX 840,000 / 2,000,000 (42% funded)
3. **Start a Small Business** - UGX 420,000 / 1,500,000 (28% funded)
4. **Surgery and Medical Treatment** - UGX 1,500,000 / 10,000,000 (15% funded)
5. **Hearing Aids for Better Communication** - UGX 2,460,000 / 3,000,000 (82% funded)

### Donation Statistics
- **Total Donations:** 18
- **Total Amount:** UGX 10,470,000
- **Average Donation:** UGX 581,666

---

## 🔧 Troubleshooting

### Error: Table already exists
```sql
-- Drop database and reimport
DROP DATABASE IF EXISTS help_us;
-- Then import again
```

### Error: Access denied
```sql
-- Grant permissions
GRANT ALL PRIVILEGES ON help_us.* TO 'root'@'localhost';
FLUSH PRIVILEGES;
```

### Views not working
```sql
-- Recreate views manually
USE help_us;
SOURCE C:/wamp64/www/HELP/help_us.sql;
```

### Triggers not firing
```sql
-- Check trigger status
SHOW TRIGGERS FROM help_us;

-- Recreate if needed
DROP TRIGGER IF EXISTS tr_update_case_status;
-- Then reimport
```

---

## 🔄 Reset Database (Fresh Start)

```sql
-- Complete reset
DROP DATABASE IF EXISTS help_us;
SOURCE C:/wamp64/www/HELP/help_us.sql;
```

---

## 📞 Support

- **Email:** admin@helpus.org
- **Documentation:** README.md
- **Admin Guide:** ADMIN_GUIDE.md

---

**Database Version:** 2.0  
**Last Updated:** 2025  
**Status:** Production Ready ✅
