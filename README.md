# Excel Sorting Application (Database Version)

A PHP and MySQL web application for uploading Excel files, storing their data in a database, and sorting, viewing, comparing and downloading that data. It includes user registration and login, so each user works in their own session.

## Features

- **User authentication**: register, log in and log out with session handling
- **Excel upload**: upload spreadsheet files and store the data in a MySQL database
- **View files**: browse the contents of uploaded files
- **Column selection**: choose which column(s) to use for sorting or comparison
- **Compare files**: compare data between two files
- **Unmatched records**: view rows that do not match between files
- **Download**: export the processed or sorted results as an Excel file

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | PHP |
| Database | MySQL / MariaDB |
| Dependency manager | Composer |
| Excel handling | PHP spreadsheet library (installed via Composer, see `composer.json`) |
| Server | Apache (XAMPP / WAMP / LAMP) |

## Project Structure

```
├── vendor/               # Composer dependencies
├── composer.json         # Dependency definitions
├── composer.lock
├── db.php                # Database connection
├── session.php           # Session handling
├── header.php            # Shared header / navigation
├── register.php          # User registration
├── login.php             # User login
├── logout.php            # User logout
├── index.php             # Main dashboard
├── upload.php            # Upload Excel files
├── view_file.php         # View uploaded file data
├── select_column.php     # Select column(s) for sorting / comparison
├── compare.php           # Compare data between files
├── view_unmatched.php    # View unmatched records
├── view_unmatched2.php   # View unmatched records (second file)
├── download.php          # Download results
├── excel_practice.sql    # Database schema / dump
└── querry.txt            # Sample SQL queries
```

## Prerequisites

- PHP 7.4 or higher
- MySQL or MariaDB
- Apache (XAMPP, WAMP, MAMP or LAMP)
- [Composer](https://getcomposer.org/)

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/meemmahmuda/Excel-Sorting-Application-Database-New2.git
   ```

2. **Move the project into your server's web root**
   - XAMPP: `C:\xampp\htdocs\`
   - WAMP: `C:\wamp64\www\`
   - Linux: `/var/www/html/`

3. **Install dependencies**
   ```bash
   cd Excel-Sorting-Application-Database-New2
   composer install
   ```

4. **Create the database**
   - Open phpMyAdmin (`http://localhost/phpmyadmin`)
   - Create a new database (e.g. `excel_practice`)
   - Import the `excel_practice.sql` file into it

5. **Configure the database connection**

   Open `db.php` and update the credentials:
   ```php
   $host = "localhost";
   $user = "root";
   $pass = "";
   $dbname = "excel_practice";
   ```

6. **Run the application**

   Start Apache and MySQL, then open:
   ```
   http://localhost/Excel-Sorting-Application-Database-New2/
   ```

## Usage

1. **Register** a new account, then **log in**.
2. Go to the dashboard and **upload** an Excel file.
3. **View** the uploaded file's data.
4. **Select** the column(s) you want to work with.
5. **Compare** files and check the **unmatched** records.
6. **Download** the result.

## Notes

- Make sure the `uploads` folder (if used) has write permission.
- Do not commit real database credentials to a public repository.
- For production use, add input validation, prepared statements and password hashing if they are not already in place.

## Author

**Meem Mahmuda**
GitHub: [@meemmahmuda](https://github.com/meemmahmuda)

## License

This project is open for learning and educational purposes. Add a license file if you want to specify terms.
