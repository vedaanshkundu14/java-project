[README_350.md](https://github.com/user-attachments/files/22542317/README_350.md)
# Campus Course & Records Manager (CCRM)

The **Campus Course & Records Manager (CCRM)** is a console-based Java SE application designed to demonstrate how an educational institute might manage students, courses, enrollments, grading, and academic records. It is structured around modern Java programming practices and academic syllabus requirements. This project aims to balance practical functionality with showcasing Java’s language features, APIs, and design patterns.

## Overview

CCRM provides a menu-driven interface that allows administrators to perform the following tasks:
- **Student Management:** Create, list, update, and deactivate student records. Each student has an ID, registration number, name, email, and status. Students can be enrolled in or unenrolled from courses, and their transcripts can be printed.
- **Course Management:** Create, list, update, and deactivate courses. Each course includes a code, title, credits, semester, department, and assigned instructor. Courses can be searched and filtered using the Stream API.
- **Enrollment & Grading:** Students can be enrolled in courses with rules such as maximum credits per semester. Marks can be recorded and translated into letter grades via enums. GPA and transcripts can be computed and displayed.
- **File Operations:** The system imports data from simple CSV files and exports data to text files. Backup utilities use Java NIO.2 APIs to recursively copy data into timestamped folders and calculate their size.
- **Reports:** Generate grade distributions, top students, or GPA summaries using Java Streams.

## Technical Highlights

- **Object-Oriented Principles:** Encapsulation, inheritance, abstraction, and polymorphism are demonstrated via domain classes such as `Person`, `Student`, `Instructor`, and `Course`.
- **Design Patterns:** Singleton (`AppConfig`, `DataStore`) and Builder (`Course.Builder`) patterns are implemented.
- **Java APIs:** Uses Streams, Date/Time API, NIO.2 for file operations, recursion utilities, enums with constructors, and functional interfaces with lambdas.
- **Error Handling:** Includes custom exceptions (`DuplicateEnrollmentException`, `MaxCreditLimitExceededException`) and robust exception management.

## Usage

1. Compile the source code:
   ```bash
   javac -d out src/edu/ccrm/**/*.java
   ```
2. Run the application:
   ```bash
   java -cp out edu.ccrm.cli.MainCLI
   ```

Sample CSV files are available in the `test-data` folder. Screenshots and configuration details should be added before submission.

---
*This README is part of the scaffold. Extend it with screenshots, full Java evolution timeline, installation steps, and the syllabus mapping table before final submission.*
