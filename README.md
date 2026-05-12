# PowerSchool Dashboard Export Plugin

Custom PowerSchool plugin designed to expose structured student, enrollment, grading, and teacher data through PowerSchool plugin queries and OAuth-secured API access.

## Overview

This project provides a PowerSchool plugin configuration and query package used to generate standardized dashboard exports for institutional reporting, analytics, and external data workflows.

The plugin grants controlled read-only access to key PowerSchool tables and exposes reusable query endpoints for:
- Student records
- Course enrollments
- Final grades
- Teacher directory information

The system was designed to support downstream dashboarding, reporting pipelines, data analysis workflows, and operational analytics.

## Features

### OAuth-Enabled API Access
- PowerSchool plugin OAuth integration
- Client ID / Secret generation
- Secure external API authentication

### Structured Data Export Queries
Includes reusable export queries for:

- Active students
- All students
- Course enrollments (CC)
- Final grades (PGFinalGrades)
- Teacher directory data

### Read-Only Security Model
- Explicit field-level access control
- ViewOnly permissions
- Limited exposure to approved fields only

### Flattened Export Queries
- API-friendly output structure
- Reporting-ready formatting
- Consistent ordering and schema structure

## Technologies Used

- PowerSchool Plugin XML
- PowerQuery XML
- SQL
- OAuth
- PowerSchool SIS

## Core Tables Included

### Students
Student demographic, enrollment, GPA, and school history data.

### CC
Course enrollment and scheduling records.

### PGFinalGrades
Stored PowerTeacher Pro final grade records.

### Teachers
Teacher directory and identifier data.

## Query Packages Included

### Active Students Export
```text
org.crjhs.students_active_v5
