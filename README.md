# TilsPics

## 1. Purpose

This is a Laravel-based application which provides users with a place to store and showcase their high quality images.

## 2. Prerequisites

Software required for the application to run:

- PHP (8.4).
- Composer.
- MySQL.
- Git.

Check the installed versions:

```bash
php --version
composer --version
```

## 3. Installation and Setup

### Step 1: Clone the repository

```bash
git clone https://github.com/Tyler-de-Wit/tilspics.git
cd tilspics
```

### Step 2: Create the database

Create the database `tilspics` using your database management tool or through the command line.

### Step 3: Run setup command

```bash
composer run setup
```

This command runs

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --force
npm install
npm run build
```

### Step 4: Seed the database

```bash
php artisan db:seed
```

## 4. Major Functionality

The application provides the following functionality.

### Authentication

- Authenticate users.
- CRUD actions for images or users are only allowed for authenticated users.

### User Management

- Admins create new users.
- View existing users.
- Users update their own account details.
- Users delete their own account.
- Associate user with their relevant images.

### Image Management

- Users upload their own images.
- View existing user's images.
- Users update their existing images.
- Users delete their existing images.
- Associate images with their relevant user.

### Data Validation and Database Operations

- Validate incoming requests.
- Use Eloquent models and relationships to retrieve and update records.
- Apply database migrations and seeders to maintain a consistent database structure.

## 5. Running the Application

Start the Laravel development server:

```bash
php artisan serve
```

Visit the running application at:

http://127.0.0.1:8000

## 6. Running Tests

Run the complete test suite:

```bash
php artisan test
```

### Running Individual Tests

To run a specific test file:

```bash
php artisan test tests/Feature/Auth/LoginTest.php
```

## 7. Troubleshooting

### Database Connection Errors

- Confirm that the database server is running.
- Verify the database name, username, password and URI in `.env`.
- Ensure the database exists and the configured user has the necessary permissions.

### Missing Application Key

Run:

```bash
php artisan key:generate
```

### Missing Dependencies

Run:

```bash
composer install
```

### Missing Database Tables Or Data

Run:

```bash
php artisan migrate:refresh --seed
```

### Tests Are Failing

- Review the failing test name and error message.
- Check that required migrations and seeders have been executed where appropriate.
- Run the affected test individually to isolate the problem.
