# PHP CRUD Application - Simple Learning Project

A simple and clean PHP CRUD (Create, Read, Update, Delete) application for learning purposes.

## 📋 Features

- ✅ Create new users
- 📖 Read/View all users
- ✏️ Update existing users
- 🗑️ Delete users
- 🎨 Beautiful, modern UI
- 🔒 Input validation
- 📱 Responsive design

## 🚀 Setup Instructions

### 1. Prerequisites
- PHP 7.0 or higher
- MySQL/MariaDB
- Web server (Apache/Nginx) or PHP built-in server

### 2. Database Setup

1. Open phpMyAdmin or MySQL command line
2. Import the `database.sql` file:
   ```sql
   mysql -u root -p < database.sql
   ```
   Or copy and paste the SQL commands from `database.sql` into phpMyAdmin

### 3. Configure Database Connection

Edit `config.php` and update these values if needed:
```php
define('DB_HOST', 'localhost');  // Your database host
define('DB_USER', 'root');        // Your database username
define('DB_PASS', '');            // Your database password
define('DB_NAME', 'crud_app');    // Your database name
```

### 4. Run the Application

**Option A: Using PHP Built-in Server**
```bash
php -S localhost:8000
```
Then open: http://localhost:8000

**Option B: Using XAMPP/WAMP**
1. Copy the project folder to `htdocs` (XAMPP) or `www` (WAMP)
2. Access via: http://localhost/crud

**Option C: Using Apache/Nginx**
- Configure your web server to point to this directory
- Access via your configured domain/port

## 📁 File Structure

```
crud/
├── config.php      # Database configuration
├── index.php       # List all users (Read)
├── create.php      # Create new user
├── update.php      # Update existing user
├── delete.php      # Delete user
├── database.sql    # Database schema
└── README.md       # This file
```

## 🎓 Learning Points

### CRUD Operations:

1. **CREATE** (`create.php`)
   - Form to input new user data
   - Validation before insertion
   - Prepared statements for security

2. **READ** (`index.php`)
   - Display all users in a table
   - Fetch data from database
   - Display with HTML/CSS

3. **UPDATE** (`update.php`)
   - Pre-fill form with existing data
   - Update database record
   - Validation and error handling

4. **DELETE** (`delete.php`)
   - Remove record from database
   - Redirect after deletion

### Security Features:
- ✅ Prepared statements (prevents SQL injection)
- ✅ Input validation
- ✅ HTML escaping (prevents XSS)
- ✅ Email uniqueness check

## 🔧 Customization

### Change Table Name
If you want to use a different table (e.g., `products`, `students`):
1. Update `database.sql` with your table structure
2. Replace all `users` references in PHP files with your table name
3. Update form fields accordingly

### Add More Fields
1. Add column to database: `ALTER TABLE users ADD COLUMN address VARCHAR(255);`
2. Add input field in `create.php` and `update.php`
3. Update the SQL queries to include the new field
4. Display the field in `index.php`

## 📝 Example Usage

1. **Create a User:**
   - Click "Add New User"
   - Fill in name, email, and phone
   - Click "Create User"

2. **View Users:**
   - All users are displayed on the main page
   - See ID, name, email, phone, and creation date

3. **Update a User:**
   - Click "Edit" button next to any user
   - Modify the information
   - Click "Update User"

4. **Delete a User:**
   - Click "Delete" button
   - Confirm deletion
   - User is removed from database

## 🐛 Troubleshooting

**Connection Error:**
- Check database credentials in `config.php`
- Ensure MySQL service is running
- Verify database exists

**Table Not Found:**
- Run `database.sql` to create the table
- Check database name matches in `config.php`

**Permission Denied:**
- Check file permissions
- Ensure web server has read access

## 📚 Next Steps

Once you understand this basic CRUD:
- Add pagination for large datasets
- Implement search/filter functionality
- Add user authentication
- Implement file uploads
- Add more validation rules
- Use a PHP framework (Laravel, CodeIgniter)

## 💡 Tips for Learning

1. **Read the code carefully** - Each file has clear structure
2. **Modify and experiment** - Change colors, add fields, break things!
3. **Understand the flow** - Follow how data moves from form → PHP → Database
4. **Practice** - Try building your own CRUD for a different entity

Happy Learning! 🎉

