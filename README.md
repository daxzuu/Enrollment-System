INSTRUCTOR 

JUSTINE THAHVE NAVALTA

# PVU Enrollment System

A desktop enrollment management system built with C# (Windows Forms) and T-SQL (Microsoft SQL Server) to streamline student registration and record management.

## Key Features
- Admin for student information
- Cashier and Offical Receipts
- Registrar Desk Management: Manage student profiles, enrollment statuses, and academic records.
- Master Student Directory where 
- Student Record Search: Quickly look up and filter existing student information.
- Duplicate Prevention: Ensures no duplicate student records are inserted into the database.

## Setup Instructions

### 1. Prerequisites
- Visual Studio (with the .NET desktop development workload installed)
- Microsoft SQL Server Express or SQL Server Management Studio (SSMS)

### 2. Database Setup (T-SQL)
1. Open SQL Server Management Studio (SSMS) and connect to your local SQL Server instance.
2. Create a new database or execute the included T-SQL script (.sql) to generate the required tables and stored procedures.
3. Open the project in Visual Studio and update the connection string in EnrollmentDatabase.cs and ucRegistrarDesk.cs to match your local SQL Server instance name.

### 3. Running the Project
1. Download or clone this repository (if downloaded as a ZIP archive, extract the folder first before opening).
2. Open the solution file (.sln) in Visual Studio.
3. Press Start (or F5) to build and run the application.

## Tech Stack

- Language: C#
- Framework: .NET Windows Forms (WinForms)
- Database: Microsoft SQL Server (T-SQL)
- IDE: Visual Studio

## How to Use the System (User Guide)

### 1. Enrolling a New Student
1. Launch the application and open the Admin View
2. Fill out the required student details (Name, Student ID, Course, Year Level, and Contact Information). Note all field with asterisk must be filled
3. Click the Go to Cashier
4. As you go to the Cashier Area click the Confirm for the Official Receipt. In that view you can also see the admin info click VIEW STI FORM
5. After Cashier and Receipt you are going to finalize the enrollment by Clicking Finalize 
6. Lastly when you already finalized the system you can  see the Master Student Directory you can see each student infos and receipts


CREATED BY 
D.A.G
ROSE AGUSTIN
