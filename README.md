# BloodConnect – Smart Blood Donor Matching & Emergency Response System

## Overview

BloodConnect is a Java-based desktop application designed to manage blood donors and blood requests through an interactive graphical interface. It features donor registration, blood request management, compatibility checking, distance-based donor matching, and report generation.

The application demonstrates Core Java, Object-Oriented Programming, Java Swing, file handling, serialization, and algorithmic problem-solving.

## Features

- **Donor Management:** Register, view, and manage blood donor records.
- **Blood Request Management:** Create and manage blood requests with urgency levels and request statuses.
- **Smart Donor Matching:** Identify and rank potential donors based on blood group compatibility, availability, eligibility, and geographical distance.
- **Blood Group Compatibility:** Implements ABO and Rh red blood cell compatibility logic.
- **Distance Calculation:** Uses the Haversine formula to calculate geographical distance between donors and request locations.
- **Donor Privacy:** Masks donor contact information by default and supports consent-based contact access.
- **Report Generation:** Generates system summary reports and displays donor and request statistics.
- **Data Persistence:** Stores donor and request records using Java file handling and object serialization.
- **Automated Verification:** Includes a test runner for checking storage, compatibility, matching, privacy, distance calculation, and report generation.

## Technologies Used

- **Programming Language:** Java
- **GUI:** Java Swing and AWT
- **Core Concepts:** OOP, Encapsulation, Inheritance, Polymorphism, Abstraction
- **Data Structures:** Lists, Sets, Maps, Collections Framework
- **Algorithms:** Donor ranking, compatibility checking, Haversine distance calculation
- **File Handling:** Java I/O Streams and Object Serialization
- **Exception Handling:** Custom exceptions and validation

## Project Structure

```text
BloodConnect/
│
├── data/
│   └── README.txt
│
└── src/
    └── com/
        └── bloodconnect/
            ├── Main.java
            ├── TestRunner.java
            │
            ├── exception/
            ├── model/
            ├── service/
            ├── storage/
            ├── ui/
            └── util/
```

### Main Modules

| Module | Responsibility |
|---|---|
| model | Donor, recipient, blood request, blood group and match entities |
| service | Donor management, request management, matching and reports |
| storage | File-based persistence and demonstration data seeding |
| ui | Desktop interface, dashboard and management panels |
| util | Compatibility, distance, date and validation utilities |
| exception | Custom application exceptions |

## Requirements

- Java Development Kit (JDK 21 recommended)
- Visual Studio Code or any Java-compatible IDE
- Windows, Linux, or macOS

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/SubarnaLodh/BloodConnect.git
```

### 2. Navigate to the project directory

```bash
cd BloodConnect
```

### 3. Compile the source files

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force out
javac -d out (Get-ChildItem -Recurse src -Filter *.java | ForEach-Object FullName)
```

### 4. Run the application

```bash
java -cp out com.bloodconnect.Main
```

### 5. Run the automated verification suite

```bash
java -cp out com.bloodconnect.TestRunner
```

The test runner checks core application functionality, including storage, donor privacy, blood group compatibility, matching, distance calculation, and report generation.

## Data Storage

The application uses binary file storage through Java object serialization. Donor and blood request information is stored in:

- `data/donors.dat`
- `data/requests.dat`

Demonstration data is automatically seeded when the storage files are empty.

## Important Disclaimer

BloodConnect is an educational software project. Its donor matching and blood group compatibility logic is intended for demonstration purposes only. It does not replace professional medical assessment, laboratory testing, crossmatching, or hospital transfusion approval.

## Learning Outcomes

- Applied object-oriented programming principles in a modular Java application.
- Implemented a layered architecture separating models, services, storage, and user interface.
- Practised Java Collections, Generics, custom exception handling, and serialization.
- Developed a donor matching and ranking algorithm.
- Implemented automated verification of important application modules.
