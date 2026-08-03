STUDENT REGISTRATION SYSTEM - SETUP GUIDE

( .NET Framework 4.8 WinForms + MySQL Backend )
FOLDER CONTENTS

    StudentRegForm.csproj -> Project file (open this folder as a project in Visual Studio)

    Program.cs -> Application entry point (opens Form1 first)

    Form1.cs / Form1.Designer.cs -> Registration form (front-end UI, validation, and INSERT logic)

    frmViewAll.cs / frmViewAll.Designer.cs -> "View All Records" form (SELECT, Refresh, Delete, Back functionality)

    Database/ -> Placeholder folder (the main SQL script is located at the project root)

    StudentDB_Script.sql -> MySQL script to create the database and the STUDENTS table

STEP 1: INSTALL MYSQL

If MySQL is not installed yet, download and install MySQL Community Server along with MySQL Workbench from dev.mysql.com/downloads/.

    Important Note: Remember the password you set during the root user setup, as you will need to insert this exact password into your C# code.

STEP 2: CREATE THE DATABASE

    Open MySQL Workbench (or MySQL Command Line) and log in as root.

    Open and run the StudentDB_Script.sql file. This will automatically create the StudentDB database and the STUDENTS table.

    Verification: Execute SELECT * FROM STUDENTS;. It should return an empty result set (confirming the table structure has been created successfully).

STEP 3: OPEN THE PROJECT IN VISUAL STUDIO

    Launch Visual Studio -> Select "Open a local folder" (rather than "Open a project or solution") and select this StudentRegForm folder. (Alternatively, you can go to File > New > Project from Existing Code, but opening the folder directly is simpler as .csproj is already present).

    Visual Studio will automatically detect StudentRegForm.csproj.

    In the Solution Explorer, right-click on the project and select "Restore NuGet Packages", or simply build the project. The MySql.Data package will automatically be downloaded and installed via NuGet (an active internet connection is required).

STEP 4: CONFIGURE YOUR MYSQL PASSWORD IN CODE

Inside both files — Form1.cs and frmViewAll.cs — locate the following line:
C#

private string connStr =
    "Server=localhost;Database=StudentDB;Uid=root;Pwd=YOUR_PASSWORD;";

Replace "YOUR_PASSWORD" with your actual MySQL root password. If your MySQL database is hosted on a different machine or server, replace "localhost" with that server's IP address or hostname.
STEP 5: BUILD AND RUN

    Press F5 in Visual Studio (or navigate to Debug > Start Debugging).

    The Form1 (Registration Form) will launch.

    Fill out the fields and click Submit — the data will be saved directly into the MySQL STUDENTS table.

    Clicking the "View All Records" button will launch Form2, displaying all records in a DataGridView, along with working Refresh and Delete Selected buttons.

WHAT WAS FIXED FROM THE LAB DOCUMENT

    Unified Backend Logic: Your lab document contained two versions: an Oracle-based version (theoretical documentation) and a MySQL-based version (your actual working code). The MySQL version was chosen as the base and fully completed to match your final implementation.

    Restored Designer Files: Added the missing Form1.Designer.cs and frmViewAll.Designer.cs files with explicit control declarations, ensuring the layout perfectly matches your lab design specifications (TextBoxes, RadioButtons, CheckBoxes, GroupBox, DataGridView, etc.).

    Form Logic Adjustments: The "Other" gender selection was missing in the original code logic (only Male/Female were present) — this has been fixed.

    Cleaned Operations: Removed duplicate and broken implementations of btnDelete_Click in favor of a clean, functional event handler.

    Resource Management: Wrapped every database operation inside using statements to ensure connections are safely closed even if an exception occurs.
