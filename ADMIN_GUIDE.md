# Admin User Approval Guide

## 🔐 Admin User Management System

### Access the User Management Page

**URL:** `http://localhost/HELP/admin_users.php`

**Requirements:** You must be logged in as an admin user.

---

## 📊 Features

### 1. **User Statistics Dashboard**
- Total Users
- Pending Approval Count
- Verified Users
- Admin/PWD/Donor Breakdown

### 2. **User Filtering**
- Search by name or email
- Filter by role (Admin/PWD/Donor)
- Filter by verification status

### 3. **User Actions**

#### ✅ **Approve User**
- Click "Approve" button on pending users
- User gets verified status
- User can now fully access the platform

#### ⏸ **Suspend User**
- Click "Suspend" on verified users
- Revokes verification status
- User access is restricted

#### 🔄 **Change User Role**
- Click "Role" button
- Select new role from dropdown:
  - **PWD** - Can create cases
  - **Donor** - Can donate to cases
  - **Admin** - Full system access
- Click "Change Role"

#### 🗑 **Delete User**
- Click "Delete" button
- Confirm deletion
- Permanently removes user (cannot be undone)
- Cannot delete yourself

---

## 🚀 Quick Start Guide

### Step 1: Create Your Admin Account

**Option A: Register then Promote**
1. Go to `http://localhost/HELP/register.php`
2. Register a new account
3. Open phpMyAdmin → `help_us` database
4. Go to `users` table
5. Find your user and edit
6. Change `role` to `admin`
7. Change `is_verified` to `1`

**Option B: Direct Database Insert**
```sql
INSERT INTO users (full_name, email, password, role, is_verified) 
VALUES (
    'Admin User', 
    'admin@helpus.org', 
    '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 
    'admin', 
    1
);
```
*Password: `password` (change this after first login!)*

### Step 2: Access User Management
1. Login as admin
2. Click "User Management" in navigation
3. Or visit: `http://localhost/HELP/admin_users.php`

### Step 3: Approve Pending Users
1. Filter by "Pending Approval"
2. Review user details
3. Click "✓ Approve" for legitimate users
4. User receives verified status

---

## 📋 Common Admin Tasks

### Approve All Pending PWD Users
1. Filter: Role = "PWD", Status = "Pending Approval"
2. Review each user
3. Click "Approve" for each

### Promote User to Admin
1. Search for user by name/email
2. Click "🔄 Role" button
3. Select "Admin"
4. Click "Change Role"

### Suspend Suspicious Account
1. Find user in list
2. Click "⏸ Suspend"
3. User verification revoked

### Delete Spam/Fake Accounts
1. Find user
2. Click "🗑 Delete"
3. Confirm deletion

---

## 🔔 Activity Logging

All admin actions are logged to the `activity_log` table:
- User approvals
- User suspensions
- Role changes
- User deletions

View logs in phpMyAdmin → `activity_log` table

---

## ⚠️ Best Practices

### Security
- ✅ Never share admin credentials
- ✅ Use strong admin password
- ✅ Verify user information before approving
- ✅ Regularly review activity logs

### User Approval
- ✅ Check for complete profiles
- ✅ Verify email addresses look legitimate
- ✅ Look for suspicious patterns
- ❌ Don't approve obvious spam accounts

### Role Management
- ✅ Only promote trusted users to admin
- ✅ PWD role for persons with disabilities
- ✅ Donor role for contributors
- ❌ Don't give admin to unknown users

---

## 🆘 Troubleshooting

### Can't Access Admin Pages
- Check if logged in as admin
- Verify `role = 'admin'` in database
- Clear browser cache and cookies

### Approve Button Not Working
- Check database connection
- Ensure user_id is valid
- Check browser console for errors

### Can't Delete User
- Can't delete yourself (logged-in admin)
- Check foreign key constraints
- User might have active cases/donations

---

## 📞 Support

For issues or questions:
- Check README.md for setup instructions
- Review code comments in admin_users.php
- Contact: admin@helpus.org

---

**Last Updated:** 2025
**Version:** 1.0.0
