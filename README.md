# TailorEase – Digital Tailoring & Order Management System

An Android mobile application that helps one tailoring-shop owner manage customers, Shalwar Kameez measurements, orders, payments, and backups in one place.

**Course:** CSC-331 – Software Engineering

**University:** Namal University, Mianwali (Department of Computer Sciences)

**Submitted To:** Ms. Asiya Batool

**Current Document:** Software Requirements Specification (SRS), Version 1.0 – Milestone 2

## Project Overview

A tailoring shop owner often writes customer details, measurements, order instructions, delivery dates, and payments by hand or keeps them in different places. This can cause lost records, wrong measurements, missed deadlines, and confusion about unpaid balances.

TailorEase brings these records together in one Android application on the owner’s phone. The owner opens the app with a four-digit PIN and manages everything from there. Records are stored on the phone, so the main functions work without an internet connection.

## Who Uses the System

- **Shop owner (Tayyab Haroon):** the only user and the project’s Requirement Provider.
- **Customers:** do not log in or use the app. The owner enters their information.

## Main Features

| Module | What it does |
| --- | --- |
| **PIN Access and Recovery** | Protects shop records with a four-digit PIN. If the PIN is forgotten, the owner sets a new one by answering a security question. If the answer is also forgotten, the owner can reset the app and restore records from a backup. |
| **Customer Management** | Add, view, update, and search customer profiles, and see each customer’s previous orders. |
| **Measurement Management** | Enter Shalwar Kameez measurements manually, add fitting notes, and view previous measurement records. |
| **Order and Payment Management** | Create and update orders (quantity, design instructions, fitting and delivery dates, status). Record the total price and payments received, and see the payment history and remaining balance. Payments are recorded only, not processed online. |
| **Dashboard** | Shows active orders, upcoming and overdue deliveries, and unpaid balances. |
| **Backup and Restore** | The owner creates a backup file manually and may save it to Google Drive. Restoring merges the backup with the records already on the phone without deleting them. |

## Use Case Diagram

The SRS includes a use case diagram (Figure 2.1) with the Shop Owner as the only actor. Its use cases are:

Create PIN and Security Question · Enter PIN · Reset Forgotten PIN · Reset Application · Manage Customer Profiles · Manage Measurements · Manage Orders · Record Payments and View Balance · View Dashboard · Create Backup · Restore Backup

## Requirements Summary

- **Functional requirements:** 26 requirements (FR-1.1 to FR-6.4), grouped by the six modules above. Each has an ID, description, input, processing, and output.
- **Performance requirement:** common record-management actions should complete within a short response time during normal use (NFR-PER-1).
- **System attributes:** the PIN and security answer must not be stored as plain text (NFR-SEC-1), and saved records must stay on the phone after the app is closed or the phone restarts (NFR-DP-1).
- **Design constraints:** DC-1 to DC-9 cover the platform, tools, local storage, manual backup, and project scope.
- **External interfaces:** the Android user interface, the owner’s Android phone, the local SQLite database, and manual file transfer with Google Drive.

## Scope

**Included**
- One tailoring shop and one owner
- Android phones only
- Shalwar Kameez records only (first version)
- Local storage on the phone, with manual backup and restore

**Not included**
- Sign-up, staff accounts, customer accounts, or different access levels
- PC web application or iOS application
- Online payments, automatic SMS/WhatsApp messages, payroll, or advanced inventory management
- Multiple shop branches
- Automatic backup or synchronization with Google Drive

## Assumptions and Dependencies

- The owner has an Android phone with enough storage for records and backup files.
- The owner enters records correctly and creates backups regularly.
- The Requirement Provider stays available to answer questions and give feedback.
- Backup transfer depends on the owner’s access to Google Drive and an internet connection.
- Any detail not defined in Proposal V-2 will depend on clarification from the Requirement Provider.

## Technology Stack

- Android Studio and Android SDK
- Java
- XML (screen design)
- SQLite with SQLiteOpenHelper (local database)
- Git and GitHub
- draw.io (diagrams)
- Google Drive (manual backup files)

## Development Method

The team follows the Scrum framework with two-week sprints, sprint planning, daily scrums, sprint reviews, and retrospectives. The Requirement Provider gives feedback on the work during the project.

## Team Members

| Name | Roll No. |
| --- | --- |
| Amjid Ali | NUM-BSCS-2025-06 |
| Ayesha Parveen | NUM-BSCS-2025-13 |
| Izhar Ul Haq | NUM-BSCS-2025-22 |
| Laiba Zafar Khan | NUM-BSCS-2025-61 |

## Repository Structure

- `Meeting Minutes/` – Records of meetings with the Requirement Provider.
- `Milestone 1/` – Project proposal (V-2) and milestone documents.
- `Milestone 2/` – Software Requirements Specification (SRS).

## Project Status

| Milestone | Deliverable | Status |
| --- | --- | --- |
| Milestone 1 | Project Proposal (V 2.0) | Submitted |
| Milestone 2 | Software Requirements Specification (V 1.0) | Submitted on 1 December 2026 |

Development has not started yet.
