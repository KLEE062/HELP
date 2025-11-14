# 🔐 Login & Registration Guide

## Updated Features

### ✨ **Registration Page Improvements**

#### **Visual Role Selection**
- 💝 **Donor/Supporter** - Click to select
- 🤝 **Person with Disability (PWD)** - Click to select

**Features:**
- Interactive radio cards with descriptions
- Auto-highlight selected role
- Clear explanation of each role
- Placeholders in all fields
- Verification notice displayed

**URL:** `http://localhost/HELP/register.php`

---

### ✨ **Login Page Improvements**

#### **Quick Login Credentials Displayed**
The login page now shows sample credentials for testing:

| Role | Email | Password |
|------|-------|----------|
| **👤 Admin** | admin@helpus.org | password |
| **🤝 PWD** | john.doe@example.com | password |
| **💝 Donor** | michael.chen@example.com | password |

**Features:**
- Sample credentials visible on login page
- Color-coded by role
- Auto-focus on email field
- Placeholders for guidance

**URL:** `http://localhost/HELP/login.php`

---

## 🎯 How to Use

### **For New Users (Registration)**

1. **Go to Register Page**
   ```
   http://localhost/HELP/register.php
   ```

2. **Choose Your Role**
   - Click on **"Donor/Supporter"** if you want to donate
   - Click on **"Person with Disability"** if you need support
   - The selected card will highlight in blue

3. **Fill in Details**
   - Full Name
   - Email Address
   - Phone Number (optional)
   - Password (minimum 6 characters)
   - Confirm Password
   - About Me (optional)

4. **Submit**
   - Click "Create Account"
   - Wait for admin approval
   - You'll see a verification notice

5. **Admin Approval**
   - Admin reviews your account
   - Once approved, you can fully use the platform

---

### **For Existing Users (Login)**

1. **Go to Login Page**
   ```
   http://localhost/HELP/login.php
   ```

2. **Enter Credentials**
   - Email address
   - Password

3. **Click "Log In"**
   - Redirected based on your role:
     - **Admin** → Admin Dashboard
     - **PWD** → Homepage (can create cases)
     - **Donor** → Homepage (can browse & donate)

---

## 🔑 Sample Login Credentials

### **Admin Account**
```
Email: admin@helpus.org
Password: password
Access: Full system control
```

**What you can do:**
- ✅ Approve/suspend users
- ✅ Verify cases
- ✅ View all donations
- ✅ Manage contacts
- ✅ Change user roles
- ✅ View activity logs

---

### **PWD Accounts**

#### **John Doe (Verified)**
```
Email: john.doe@example.com
Password: password
Status: Verified ✓
```

**What you can do:**
- ✅ Create cases
- ✅ View your cases
- ✅ Track donations received
- ✅ Update profile

#### **David Wilson (Pending)**
```
Email: david.w@example.com
Password: password
Status: Pending Approval ⏳
```

**What you can do:**
- ⏳ Limited access until admin approves
- ⏳ Cannot create cases yet

---

### **Donor Accounts**

#### **Michael Chen**
```
Email: michael.chen@example.com
Password: password
Status: Verified ✓
```

**What you can do:**
- ✅ Browse all cases
- ✅ Donate to cases
- ✅ View donation history
- ✅ Leave messages on donations

#### **Emma Wilson**
```
Email: emma.wilson@example.com
Password: password
Status: Verified ✓
```

---

## 📋 User Roles Explained

### **👤 Admin**
- Full system access
- Manage users and cases
- View all activity
- Approve/reject requests

**Access:**
- Admin Dashboard
- User Management
- Case Verification
- All Reports

---

### **🤝 PWD (Person with Disability)**
- Create help request cases
- Upload case images
- Track received donations
- View donation messages

**Can Create:**
- Medical cases
- Education cases
- Equipment cases
- Livelihood cases
- Other cases

**Must Wait For:**
- Admin verification of cases
- Cases appear to donors only after verification

---

### **💝 Donor / Supporter**
- Browse verified cases
- Make donations
- Leave supportive messages
- Track donation history

**Can Browse:**
- All verified cases
- Filter by category
- Search cases
- View case progress

**Can Donate:**
- Any amount (minimum UGX 1,000)
- Multiple payment methods
- Anonymous or named donations
- With optional message

---

## ⚠️ Important Notes

### **Account Verification**
- All new accounts require admin approval
- You can register but access is limited until verified
- Check with admin or wait for notification

### **Password Security**
- Minimum 6 characters required
- Change default passwords immediately
- Keep your password secure
- Don't share login credentials

### **Role Selection**
- Choose carefully during registration
- Can't change role yourself after registration
- Contact admin to change role if needed

---

## 🔧 Troubleshooting

### **Can't Login**
- ✅ Check email spelling
- ✅ Check password (case-sensitive)
- ✅ Ensure account is verified
- ✅ Clear browser cache

### **Account Not Verified**
- ⏳ Wait for admin approval
- 📧 Contact admin: admin@helpus.org
- 📋 Admin checks User Management page

### **Forgot Password**
- 📧 Contact admin to reset
- 🔐 Admin can update password in database

### **Wrong Role Selected**
- 📧 Contact admin
- 🔄 Admin can change role in User Management

---

## 📞 Support

**Admin Email:** admin@helpus.org  
**Platform URL:** http://localhost/HELP

---

**Last Updated:** 2025  
**Version:** 2.0
