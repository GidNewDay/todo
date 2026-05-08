# Todo List Application

A simple web-based todo list application built with PHP and MySQL.

## Features

- User authentication (login/logout)
- Create, view, and manage tasks
- Pagination for task lists
- Sort tasks by name, email, or status
- Task status tracking (completed/not completed)
- Bootstrap 5 UI framework

## Requirements

- PHP 7.4 or higher
- MySQL 5.7 or higher
- Web server (Apache/Nginx)

## Installation

1. Clone the repository to your web server directory

2. Configure database connection in `boot.php`:
   ```php
   $config = [
       'db_name' => 'todo',
       'db_host' => '127.0.0.1',
       'db_user' => 'root',
       'db_pass' => 'root',
   ];
   ```

3. Create the MySQL database and tables:

   ```sql
   CREATE DATABASE todo;
   
   USE todo;
   
   CREATE TABLE users (
       id INT AUTO_INCREMENT PRIMARY KEY,
       username VARCHAR(255) NOT NULL UNIQUE,
       password VARCHAR(255) NOT NULL
   );
   
   CREATE TABLE tasks (
       id INT AUTO_INCREMENT PRIMARY KEY,
       name VARCHAR(255) NOT NULL,
       email VARCHAR(255) NOT NULL,
       task VARCHAR(255) NOT NULL,
       description TEXT,
       status TINYINT DEFAULT 0
   );
   ```

4. Set appropriate permissions for the web server

## Usage

1. Access the application through your web browser
2. Register a new user account or login with existing credentials
3. Add new tasks using the form at the bottom of the task list
4. Edit tasks and mark them as complete when logged in
5. Use pagination to navigate through multiple pages of tasks
6. Sort tasks by clicking on column headers

## File Structure

```
├── boot.php          # Database connection and helper functions
├── index.php         # Main page with task list
├── login.php         # User authentication handler
├── logout.php        # User logout handler
├── register.php      # Task creation/editing handler
├── css/              # Bootstrap CSS files
│   ├── bootstrap.min.css
│   └── style.css
└── js/               # Bootstrap JavaScript files
    └── bootstrap.bundle.min.js
```

## Technologies Used

- **Backend**: PHP
- **Database**: MySQL
- **Frontend**: HTML5, CSS3, JavaScript
- **UI Framework**: Bootstrap 5
- **JavaScript Library**: jQuery

## License

This project is open source.
