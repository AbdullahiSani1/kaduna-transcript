# Kaduna Transcript Application System

A web application built with Laravel that lets students apply for academic transcripts online, make payment, and track the status of their request, while administrators manage programmes, courses, results, and transcript requests from a dashboard.

## Features

- Student registration and login (Laravel Breeze authentication)
- Student profile setup and dashboard
- Online transcript request submission
- Payment step with payment verification for transcript requests
- Request tracking for students
- Admin dashboard for reviewing transcript requests and updating their status
- Admin management of courses and student results
- Super admin management of admins and academic programmes
- Email notifications for transcript request confirmation, status updates, and transcript readiness
- Public transcript verification page using a verification code
- PDF transcript generation support (DomPDF) and QR code support

## Tech Stack

- PHP 8.2+
- Laravel 12
- Laravel Breeze (authentication)
- Blade templates with Tailwind CSS and Vite
- MySQL/SQLite via Laravel migrations and seeders
- DomPDF for PDF generation
- Simple QR Code

## Getting Started

```bash
git clone https://github.com/AbdullahiSani1/kaduna-transcript.git
cd kaduna-transcript
composer install
cp .env.example .env
php artisan key:generate
```

Configure your database in `.env`, then run:

```bash
php artisan migrate --seed
npm install
npm run build
php artisan serve
```

Then open http://127.0.0.1:8000 in your browser.

## Project Structure

- `app/Http/Controllers` — student, admin, and super admin controllers
- `app/Models` — Student, Program, Course, Result, Transcript, TranscriptRequest, Payment, Admin, GradeScale
- `database/migrations` — schema for programmes, students, courses, results, transcript requests, payments, and transcripts
- `database/seeders` — demo data, programmes, courses, and grade scales
- `resources/views` — Blade views for student, admin, auth, and email templates
- `routes/web.php` — student, admin, super admin, and public verification routes

## Author

Built by Abdullahi Sani, ND Computer Science graduate of Kaduna Polytechnic, Kaduna, Nigeria.

## License

This project is open-sourced under the MIT license.
