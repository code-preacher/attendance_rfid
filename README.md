# RFID Attendance System

Records time in and time out from RFID card scans.

## Features

- Add students
- Scan to record attendance
- View students and attendance
- Clear records

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/attendance_rfid.git
   ```
3. Extract this archive into the folder that contains it. It holds the CSS, JavaScript, image or other asset files: `extract_here.zip`.
4. Create a MySQL database named `attendance_rfid` and import `sql/attendance_rfid.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `config.php`.
6. Start Apache and MySQL, then open `http://localhost/attendance_rfid/`.

## Database tables

`attendance`, `user`

## Notes

- An RFID reader that types the card number like a keyboard is the expected input for the scan page.
