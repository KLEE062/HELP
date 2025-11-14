# 📁 CSS Structure Guide

## ✅ Separated CSS Architecture

All inline styles have been extracted into individual CSS files for better organization and maintainability.

---

## 📂 CSS File Structure

```
HELP/
├── style.css (Global styles - already linked)
└── css/
    ├── index.css
    ├── login.css
    ├── register.css
    ├── browse_cases.css
    ├── case_detail.css
    ├── admin_dashboard.css
    ├── admin_users.css
    ├── my_donations.css
    ├── profile.css
    ├── contact.css
    ├── about_us.css
    └── create_case.css
```

---

## 🔗 How to Link CSS to PHP Files

### **Step 1: Add $page_css Variable**

In each PHP file, add this line **before** `include 'header.php';`:

```php
$page_css = 'page_name';  // Without .css extension
```

### **Step 2: header.php (Already Updated)**

The header.php file now automatically includes page-specific CSS:

```php
<?php if (isset($page_css)): ?>
    <link rel="stylesheet" href="css/<?= $page_css ?>.css">
<?php endif; ?>
```

---

## 📋 Complete Implementation Guide

### **✅ Already Updated:**
- login.php → `$page_css = 'login';`
- register.php → `$page_css = 'register';`
- index.php → `$page_css = 'index';`

### **🔧 To Update:**

#### **browse_cases.php**
```php
$page_title = 'Browse Cases';
$page_css = 'browse_cases';  // Add this line
include 'header.php';
```

#### **case_detail.php**
```php
$page_title = $case['title'];
$page_css = 'case_detail';  // Add this line
include 'header.php';
```

#### **admin_dashboard.php**
```php
$page_title = 'Admin Dashboard';
$page_css = 'admin_dashboard';  // Add this line
include 'header.php';
```

#### **admin_users.php**
```php
$page_title = 'User Management';
$page_css = 'admin_users';  // Add this line
include 'header.php';
```

#### **my_donations.php**
```php
$page_title = 'My Donations';
$page_css = 'my_donations';  // Add this line
include 'header.php';
```

#### **profile.php**
```php
$page_title = 'My Profile';
$page_css = 'profile';  // Add this line
include 'header.php';
```

#### **contact.php**
```php
$page_title = 'Contact Us';
$page_css = 'contact';  // Add this line
include 'header.php';
```

#### **about_us.php**
```php
$page_title = 'About Us';
$page_css = 'about_us';  // Add this line
include 'header.php';
```

#### **create_case.php**
```php
$page_title = 'Create Case';
$page_css = 'create_case';  // Add this line
include 'header.php';
```

---

## 📑 CSS File Contents

### **css/index.css** - Homepage Styles
- Impact section
- Featured cases
- How it works section
- CTA section

### **css/login.css** - Login Page Styles
- Role selection buttons
- Quick login tip box
- Auto-fill features

### **css/register.css** - Register Page Styles
- Role selection cards
- Verification notice
- Password hints

### **css/browse_cases.css** - Browse Page Styles
- Results count
- Case card elements
- Empty state

### **css/case_detail.css** - Case Detail Styles
- Case header
- Donation form sidebar
- Donations list
- Share section

### **css/admin_dashboard.css** - Admin Dashboard Styles
- Dashboard header
- Status badges
- Admin sections

### **css/admin_users.css** - User Management Styles
- User table
- Action buttons
- Role modal
- Pending notice

### **css/my_donations.css** - Donations Page Styles
- Gradient stat cards
- Donations table
- Impact summary
- Empty state

### **css/profile.css** - Profile Page Styles
- Profile grid layout
- Avatar section
- Cases/donations display
- Stats boxes

### **css/contact.css** - Contact Page Styles
- Contact info items
- FAQ section
- Social links

### **css/about_us.css** - About Page Styles
- Values grid
- Steps container
- CTA box

### **css/create_case.css** - Create Case Styles
- Form container
- Info boxes
- Helper text

---

## 🎨 CSS Class Structure

### **Global Classes (style.css)**
- `.container`
- `.btn`, `.btn-primary`, `.btn-secondary`
- `.navbar`, `.nav-menu`
- `.hero`
- `.stats-grid`, `.stat-card`
- `.cases-grid`, `.case-card`
- `.form-group`
- `.table-responsive`
- `.footer`
- Media queries for responsiveness

### **Page-Specific Classes (css/*.css)**
Each page has its own unique classes that don't conflict with global styles.

---

## ⚡ Quick Implementation Script

Run this in each PHP file location (around line with `$page_title`):

```php
// Find this line:
$page_title = 'Page Name';

// Add this line below it:
$page_css = 'page_name';

// Then this line:
include 'header.php';
```

---

## ✅ Benefits of Separated CSS

### **1. Better Organization**
- Each page has its own styles
- Easy to find and modify styles
- No style conflicts

### **2. Maintainability**
- Change one page without affecting others
- Clear separation of concerns
- Easier debugging

### **3. Performance**
- Only load styles needed for each page
- Smaller CSS files per page
- Faster loading times

### **4. Scalability**
- Easy to add new pages
- Consistent pattern across project
- Team-friendly structure

---

## 🔍 How to Verify

### **1. Check if CSS is Loaded**
1. Open any page
2. Right-click → "View Page Source"
3. Look for:
```html
<link rel="stylesheet" href="style.css">
<link rel="stylesheet" href="css/page_name.css">
```

### **2. Check CSS is Applied**
1. Open page
2. Press F12 (DevTools)
3. Go to "Elements" tab
4. Click on any element
5. Check "Styles" panel on right
6. Should see styles from both files

### **3. Test Page-Specific Styles**
- Login page: Role buttons should be styled
- Register: Role cards should highlight
- Browse: Case cards should display properly
- Admin: Tables and badges should be styled

---

## 🐛 Troubleshooting

### **CSS Not Loading**
1. Check file path: `css/page_name.css`
2. Check file exists in css/ folder
3. Check $page_css variable is set
4. Clear browser cache (Ctrl + F5)

### **Styles Not Applied**
1. Check class names match
2. Check CSS file syntax
3. Inspect element in DevTools
4. Check for CSS conflicts

### **Wrong Styles Showing**
1. Check $page_css value
2. Verify correct CSS file
3. Check for duplicate class names
4. Use more specific selectors

---

## 📞 Support

If you need help with CSS:
1. Check browser console for errors
2. Verify file paths are correct
3. Test in incognito mode
4. Clear all caches

---

**Version:** 2.0  
**Last Updated:** 2025  
**Status:** CSS Separated ✅  
**Files Created:** 12 CSS files ✅
