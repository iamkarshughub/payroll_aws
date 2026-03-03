Payroll Management System

Overview

The Payroll Management System is a full-stack web application designed to streamline employee administration, attendance tracking, leave management, and automated payroll generation for enterprise environments.

The platform supports multiple roles including Admin, Supervisor, and Employee, enabling secure authentication, structured contract management, and dynamic paycheck calculation.

System Architecture

Backend: Flask (Python)

Database: MySQL (RDS compatible)

Cloud Services: AWS S3, AWS SES

Frontend: HTML + Jinja2 Templates

Deployment Ready: Cloud & Docker compatible

The system follows a modular structure separating authentication, payroll processing, employee management, and attendance tracking.

Core Features
Role-Based Authentication

Admin login

Supervisor login

Employee login

Session-based access control

Email verification via AWS SES

Department & Supervisor Management

Add and manage departments

Assign supervisors to departments

Filter supervisors by department

Employee Management

Add employees with profile picture upload

Store images securely in AWS S3

Assign supervisors

Search employees (role-based access)

Email verification workflow

Attendance & Working Hours

Clock-in / Clock-out tracking

Automatic total hour calculation

Overtime tracking

Prevent duplicate entries

Leave conflict validation

Leave Management

Apply for multi-day leave

Supervisor approval / rejection

Automatic leave-hour calculation

Leave-day breakdown tracking

Contract & Payroll Processing

Hourly / Monthly wage configuration

Overtime pay setup

Tax calculation (State + Income)

Allowances (Food, Travel, Housing)

Health insurance deduction

Bonus processing

Automated paycheck generation

Paycheck history tracking

Payroll Calculation Logic

The system dynamically calculates:

Total working hours

Overtime hours

Leave days

Basic salary

State tax

Income tax

Allowances

Net payable amount

Payroll is generated using:

Employee contract configuration

Attendance records

Approved leaves

Wage type (Hourly or Monthly)

Cloud Integrations
AWS S3

Secure employee image storage

Centralized file management

AWS SES

Email identity verification

Login confirmation notifications

Security & Design Practices

Role-based session management

Structured payroll validation

Modular helper functions

SLA-focused attendance validation

Cloud-ready architecture

Project Structure
Payroll-Management-System/
│
├── main.py
├── templates/
├── static/
│   └── employee/
├── database schema
└── README.md

Main application entry point:
main.py

Setup Instructions
1️⃣ Install Dependencies
pip install flask pymysql boto3
2️⃣ Configure Database

Update MySQL connection settings inside main.py.

3️⃣ Configure AWS

Replace AWS credentials securely (recommended: use environment variables instead of hardcoding).

4️⃣ Run Application
python main.py

Application runs at:

http://localhost:80
📈 Scalability Highlights

Handles high-volume transaction records

Dynamic payroll computation engine

Modular design for easy feature extension

Cloud-integrated storage & notification services

Production-ready backend structure

Future Enhancements

Password hashing & encryption

Parameterized queries (SQL injection prevention)

JWT authentication

REST API versioning

React/Angular frontend upgrade

Docker & Kubernetes deployment

CI/CD automation pipeline
