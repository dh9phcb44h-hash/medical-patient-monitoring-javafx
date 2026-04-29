# Medical Patient Monitoring System - JavaFX

## Overview
This project is a JavaFX-based Medical Patient Monitoring and Treatment Tracker developed for the COMP242 Data Structures course.

The system manages patients, medical conditions, treatments, medications, and symptoms using a custom circular doubly linked list. It reads data from text files, validates treatments and medications based on each patient's condition, displays records in JavaFX tables, and generates reports.

## Key Idea
Each patient is connected to:
- A medical condition
- A linked list of treatments
- A linked list of medications
- A linked list of symptoms

Each condition also has:
- A linked list of recommended treatments
- A linked list of recommended medications

This structure makes the project focused on linked-list relationships instead of using arrays or ArrayLists.

## Features
- Load conditions, patients, treatments, and medications from text files
- Display patients in a JavaFX TableView
- Display selected patient treatments and medications
- Display conditions with their recommended treatments and medications
- Add and delete patients
- Add, rename, and delete conditions
- Add treatments using a DatePicker
- Add medications to patients
- Validate treatments according to the patient’s condition
- Validate medications according to the patient’s condition
- Track and view patient symptoms
- Navigate between patients using Next and Previous buttons
- Sort patients by name or age
- Generate reports:
  - Condition Summary Report
  - Patient Treatment Report
  - Medication Adherence Report

## Data Structures Used
- Custom generic circular doubly linked list
- Dummy head node
- Generic doubly linked node
- Nested linked lists for each patient
- Linked lists for condition recommendations
- Linear search
- Sorted insertion for reports

## Main Classes

### Main.java
Runs the JavaFX GUI. It contains the dashboard, tables, menus, file chooser buttons, sorting options, reports, and patient navigation.

### HealthSystem.java
The main manager class. It stores patients and conditions using circular doubly linked lists and handles loading, searching, adding, deleting, updating, and validating records.

### CircularDoublyLinkedList.java
A custom generic circular doubly linked list implementation with a dummy head node. It supports insertion, deletion, searching, traversal, size calculation, and sorted insertion.

### DNode.java
A generic node class used inside the circular doubly linked list. Each node stores data plus next and previous references.

### Patient.java
Represents a patient with an ID, name, age, condition, treatments, medications, and symptoms.

### Condition.java
Represents a medical condition and stores its recommended treatments and medications.

### Treatment.java
Represents a treatment assigned to a patient, including treatment ID, type, start date, and end date.

### Medication.java
Represents a medication assigned to a patient, including medication ID, name, dosage, and frequency.

### Symptom.java
Represents a symptom recorded for a patient.

### FileService.java
Handles loading records from text files.

### ReportGenerator.java
Generates sorted reports using linked-list traversal and sorted insertion.

## Project Structure
```text
src/
└── application/
    ├── Main.java
    ├── HealthSystem.java
    ├── CircularDoublyLinkedList.java
    ├── DNode.java
    ├── Patient.java
    ├── Condition.java
    ├── Treatment.java
    ├── Medication.java
    ├── Symptom.java
    ├── FileService.java
    ├── ReportGenerator.java
    ├── conditions.txt
    ├── patients.txt
    ├── treatments.txt
    ├── medications.txt
    └── application.css
