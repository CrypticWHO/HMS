# Hospital Management System

A command-line Hospital Management System written in Python. It simulates day-to-day hospital operations for five user roles, with every record stored in plain text files.

Built as a group assignment for the Python Programming module (CT108-3-1-PYP) at Asia Pacific University, January 2025.

## Features

| Role | What they can do |
|------|------------------|
| Administrator | Manage user accounts, view hospital statistics, generate reports, manage resources such as beds, set operational policies, search users |
| Doctor | View patients, update patient records, schedule follow-ups, view medical history, approve discharge |
| Nurse | Record observations and vitals, log medication, update medical records, look up patient information |
| Receptionist | Register patients, schedule appointments, check patients in and out, record services used, generate bills, send appointment reminders |
| Patient | View and update personal information, book and view appointments, give feedback |

- Role-based menus with input validation and error handling
- Create, read, update and delete operations on users and patients
- Report generation and hospital statistics
- Data persists between runs in comma-separated text files

## Tech stack

- Python 3 (standard library only: file handling, functions, exception handling)
- Text-file storage, no database required

## Getting started

```bash
git clone https://github.com/CrypticWHO/HMS.git
cd HMS
python3 hospital_management_system.py
```

Run it from the repository folder, because the program reads and writes the `.txt` data files in the current directory.

### Sample logins

The repository ships with sample data you can log in with:

| Role | ID |
|------|----|
| Administrator | `A001` |
| Doctor | `D001` |
| Nurse | `N001` |
| Receptionist | `R001` |
| Patient | `P001` |

## Data files

| File | Contents |
|------|----------|
| `Users.txt` | Staff accounts and roles |
| `Patients.txt` | Patient details, condition, assigned doctor, insurance |
| `Appointments.txt` | Scheduled appointments |
| `Medical_Records.txt` | Diagnoses and treatment history |
| `Observations.txt`, `Medication_logs.txt` | Nursing records |
| `Billing.txt`, `services_used.txt` | Charges and services billed |
| `check_in.txt`, `check_out.txt` | Admission and discharge log |
| `Resources.txt`, `Policies.txt`, `Report.txt` | Hospital resources, policies and reports |

All names and records in these files are made-up sample data.
