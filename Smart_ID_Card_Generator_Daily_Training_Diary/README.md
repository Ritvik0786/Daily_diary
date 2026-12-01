# Daily Training Diary – Smart ID Card Generator System

## About This Repository

This repository contains a structured day-wise diary draft for the project **Development of a Smart ID Card Generator System with QR-Based Verification**. It is based on the uploaded training report and is a different project from CyberShield.

The entries follow the same consistent format:
- Topics Covered
- Concepts Learned
- Practical Work
- Learning Outcome
- Next Day's Focus

> **Academic accuracy note:** The source report describes the project schedule as indicative, not as a verified daily activity log. These entries therefore provide a coherent day-wise draft based on the report's stated requirements, technologies, workflow, implementation phases and testing. Before submission, the trainee must confirm each day's activities and remove or correct anything that was not actually performed.

## Training Details (as stated in the source report)

| Particular | Details |
|---|---|
| Student | Ritvik Abrol |
| University Roll No. | 2435148 |
| Institution | Guru Nanak Dev Engineering College, Ludhiana |
| Training Organization | Novem Controls Pvt. Limited |
| Company Mentor | Ms. Muskan Sharma |
| Training Period in Report | 25 June 2026 – 9 August 2026 |
| Project Title | Development of a Smart ID Card Generator System with QR-Based Verification |
| Project Domain | Web Application / Software Development |

The source report calls the training four weeks, while the stated calendar dates span 25 June to 9 August 2026. The 33 weekday entries in this diary run from **25 June 2026 to 10 August 2026**, excluding Saturdays and Sundays, to match the 33-working-day format requested earlier. Confirm the final diary end date against the official training certificate and attendance record before submission.

## Project Overview

The Smart ID Card Generator System is a Flask-based web application intended to automate identity-card preparation, maintain person records and support QR-based verification.

An administrator signs in and enters a person's name, roll number, department, blood group, contact number and photograph. Records can also be imported through a CSV file. The application stores information in SQLite, generates a unique identifier in the format `SID-YYYY-XXXXXX`, creates a QR code containing the verification address and unique ID, and generates an ID card as a PNG image and printable PDF.

The dashboard presents total records, department-wise counts and recently generated IDs. The records page provides actions such as edit, verify, QR display/download, PNG download, PDF export, regenerate and delete.

## Main Modules

1. **Administrator Login** – provides an authenticated entry point for management functions.
2. **Add Person / Record Management** – collects name, roll number, department, blood group, contact number and photograph.
3. **Unique ID Generation** – creates an identifier in the `SID-YYYY-XXXXXX` format and associates it with the person record.
4. **QR Code Generation and Verification** – creates a QR code containing the verification address and unique ID; the verification route looks up the matching record.
5. **ID Card Generation** – uses Pillow to compose the card as a PNG image.
6. **PDF Export** – uses ReportLab to create a printable PDF version.
7. **Dashboard and Records Page** – displays record summaries and provides record-level actions.
8. **CSV Bulk Upload** – uses the Python `csv` module to process multiple records.

## Technologies and Tools (as stated in the source report)

- Python – backend programming and application logic.
- Flask – routes, forms, request handling and application logic.
- HTML / CSS / Jinja – frontend pages and templates.
- SQLite – local storage for administrator, person and card records.
- Pillow – image composition for PNG identity cards.
- qrcode – QR-code generation.
- ReportLab – PDF identity-card export.
- Python `csv` module – bulk record processing.
- Python `sqlite3` module – database access.

## Indicative Project Schedule from the Source Report

| Phase | Period | Main work |
|---|---|---|
| Requirement understanding | 25–30 June 2026 | Project scope and data fields identified |
| System and database design | 1–7 July 2026 | Workflow and database structure planned |
| Core implementation | 8–23 July 2026 | Login, forms, database and unique ID generation |
| QR and card generation | 24–30 July 2026 | QR, PNG and PDF generation |
| Dashboard, CSV and testing | 31 July – 6 August 2026 | Management views, bulk upload and functional checks |
| Documentation | 7–9 August 2026 | Report preparation and project summary |

## Day-wise Schedule

| Day | Date | Focus |
|---:|---|---|
| 1 | 25 Jun 2026 | Training Orientation and Project Introduction |
| 2 | 26 Jun 2026 | Problem Identification and Requirement Gathering |
| 3 | 29 Jun 2026 | Functional Requirements and Project Scope |
| 4 | 30 Jun 2026 | Feasibility Study and Non-Functional Requirements |
| 5 | 01 Jul 2026 | SDLC Model and Development Planning |
| 6 | 02 Jul 2026 | Python and Web Application Fundamentals |
| 7 | 03 Jul 2026 | Flask Framework and Routing |
| 8 | 06 Jul 2026 | HTML, CSS and Jinja Templates |
| 9 | 07 Jul 2026 | SQLite and Relational Database Concepts |
| 10 | 08 Jul 2026 | Database Design and Data Fields |
| 11 | 09 Jul 2026 | Database Operations and Input Validation |
| 12 | 10 Jul 2026 | Administrator Login and Authentication Design |
| 13 | 13 Jul 2026 | Login Module Implementation and Review |
| 14 | 14 Jul 2026 | Add Person Form Design |
| 15 | 15 Jul 2026 | Record Creation and Database Integration |
| 16 | 16 Jul 2026 | Unique ID Generation |
| 17 | 17 Jul 2026 | Unique ID Integration and Duplicate Checks |
| 18 | 20 Jul 2026 | QR Code Fundamentals and Library |
| 19 | 21 Jul 2026 | QR Code Generation and Verification Route |
| 20 | 22 Jul 2026 | Pillow and Image Processing Fundamentals |
| 21 | 23 Jul 2026 | Smart ID Card Layout and PNG Generation |
| 22 | 24 Jul 2026 | ReportLab and Printable PDF Export |
| 23 | 27 Jul 2026 | QR, PNG and PDF Integration |
| 24 | 28 Jul 2026 | Dashboard Design and Summary Information |
| 25 | 29 Jul 2026 | Records Management and Available Actions |
| 26 | 30 Jul 2026 | CSV File Handling and Bulk Upload |
| 27 | 31 Jul 2026 | CSV Integration and Bulk Record Processing |
| 28 | 03 Aug 2026 | Functional Testing: Login and Record Creation |
| 29 | 04 Aug 2026 | Functional Testing: Unique IDs and QR Verification |
| 30 | 05 Aug 2026 | Functional Testing: Exports, CSV and Dashboard |
| 31 | 06 Aug 2026 | Record Actions, Debugging and Data Consistency |
| 32 | 07 Aug 2026 | Final Application Review and Documentation |
| 33 | 10 Aug 2026 | Training Completion and Final Project Review |

## Daily Diary

Entries are grouped into weekly folders. Open an individual Markdown file to view the complete entry.

### Week 1

| Day | Date | Topic | Entry |
|---:|---|---|---|
| 1 | 25 Jun 2026 | Training Orientation and Project Introduction | [Day 1](./Week1/Day-01.md) |
| 2 | 26 Jun 2026 | Problem Identification and Requirement Gathering | [Day 2](./Week1/Day-02.md) |
| 3 | 29 Jun 2026 | Functional Requirements and Project Scope | [Day 3](./Week1/Day-03.md) |
| 4 | 30 Jun 2026 | Feasibility Study and Non-Functional Requirements | [Day 4](./Week1/Day-04.md) |
| 5 | 01 Jul 2026 | SDLC Model and Development Planning | [Day 5](./Week1/Day-05.md) |

### Week 2

| Day | Date | Topic | Entry |
|---:|---|---|---|
| 6 | 02 Jul 2026 | Python and Web Application Fundamentals | [Day 6](./Week2/Day-06.md) |
| 7 | 03 Jul 2026 | Flask Framework and Routing | [Day 7](./Week2/Day-07.md) |
| 8 | 06 Jul 2026 | HTML, CSS and Jinja Templates | [Day 8](./Week2/Day-08.md) |
| 9 | 07 Jul 2026 | SQLite and Relational Database Concepts | [Day 9](./Week2/Day-09.md) |
| 10 | 08 Jul 2026 | Database Design and Data Fields | [Day 10](./Week2/Day-10.md) |

### Week 3

| Day | Date | Topic | Entry |
|---:|---|---|---|
| 11 | 09 Jul 2026 | Database Operations and Input Validation | [Day 11](./Week3/Day-11.md) |
| 12 | 10 Jul 2026 | Administrator Login and Authentication Design | [Day 12](./Week3/Day-12.md) |
| 13 | 13 Jul 2026 | Login Module Implementation and Review | [Day 13](./Week3/Day-13.md) |
| 14 | 14 Jul 2026 | Add Person Form Design | [Day 14](./Week3/Day-14.md) |
| 15 | 15 Jul 2026 | Record Creation and Database Integration | [Day 15](./Week3/Day-15.md) |

### Week 4

| Day | Date | Topic | Entry |
|---:|---|---|---|
| 16 | 16 Jul 2026 | Unique ID Generation | [Day 16](./Week4/Day-16.md) |
| 17 | 17 Jul 2026 | Unique ID Integration and Duplicate Checks | [Day 17](./Week4/Day-17.md) |
| 18 | 20 Jul 2026 | QR Code Fundamentals and Library | [Day 18](./Week4/Day-18.md) |
| 19 | 21 Jul 2026 | QR Code Generation and Verification Route | [Day 19](./Week4/Day-19.md) |
| 20 | 22 Jul 2026 | Pillow and Image Processing Fundamentals | [Day 20](./Week4/Day-20.md) |

### Week 5

| Day | Date | Topic | Entry |
|---:|---|---|---|
| 21 | 23 Jul 2026 | Smart ID Card Layout and PNG Generation | [Day 21](./Week5/Day-21.md) |
| 22 | 24 Jul 2026 | ReportLab and Printable PDF Export | [Day 22](./Week5/Day-22.md) |
| 23 | 27 Jul 2026 | QR, PNG and PDF Integration | [Day 23](./Week5/Day-23.md) |
| 24 | 28 Jul 2026 | Dashboard Design and Summary Information | [Day 24](./Week5/Day-24.md) |
| 25 | 29 Jul 2026 | Records Management and Available Actions | [Day 25](./Week5/Day-25.md) |

### Week 6

| Day | Date | Topic | Entry |
|---:|---|---|---|
| 26 | 30 Jul 2026 | CSV File Handling and Bulk Upload | [Day 26](./Week6/Day-26.md) |
| 27 | 31 Jul 2026 | CSV Integration and Bulk Record Processing | [Day 27](./Week6/Day-27.md) |
| 28 | 03 Aug 2026 | Functional Testing: Login and Record Creation | [Day 28](./Week6/Day-28.md) |
| 29 | 04 Aug 2026 | Functional Testing: Unique IDs and QR Verification | [Day 29](./Week6/Day-29.md) |
| 30 | 05 Aug 2026 | Functional Testing: Exports, CSV and Dashboard | [Day 30](./Week6/Day-30.md) |

### Week 7

| Day | Date | Topic | Entry |
|---:|---|---|---|
| 31 | 06 Aug 2026 | Record Actions, Debugging and Data Consistency | [Day 31](./Week7/Day-31.md) |
| 32 | 07 Aug 2026 | Final Application Review and Documentation | [Day 32](./Week7/Day-32.md) |
| 33 | 10 Aug 2026 | Training Completion and Final Project Review | [Day 33](./Week7/Day-33.md) |

## Testing Areas Described in the Source Report

- Administrator login and incorrect-credential handling.
- Person-record creation through the form and CSV upload.
- Unique ID generation in the required format.
- QR-code, PNG-card and PDF-card generation.
- QR verification retrieving the record matching the ID.

The source report marks these main feature areas as working. Do not add additional test results unless they were actually observed.

## Learning Outcomes

The project provides experience in:
- Connecting Flask routes, forms, templates and backend logic.
- Storing and retrieving records with SQLite.
- Generating unique identifiers and QR codes.
- Composing images with Pillow and creating PDFs with ReportLab.
- Processing structured CSV data.
- Testing an integrated application workflow.

## Repository Structure

```text
Smart_ID_Card_Generator_Daily_Training_Diary/
├── README.md
├── DIARY_INDEX.md
├── Week1/
│   ├── Day-01.md
│   └── ...
├── Week2/
├── Week3/
├── Week4/
├── Week5/
├── Week6/
└── Week7/
```

## Responsible Handling of Personal Information

Identity-card records contain personal information such as contact details and photographs. Use only authorized sample/training data in demonstrations and repositories. Do not commit real personal records, photographs, administrator passwords or database files to a public repository.

---

**Project:** Development of a Smart ID Card Generator System with QR-Based Verification  
**Source:** Uploaded training report, 33 pages.
