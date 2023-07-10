# Time Study Automation Documentation

**Author:** Will McIntyre  
**Date:** 2023-06-26

---

## Description

This script provides a graphical user interface (GUI) for automating the Metalumen time study process. It allows the user to perform two main actions:

1. Creating a new time tracking template folder in a specified directory along with a spreadsheet (see `references/Time Tracking Template v3`) and `Videos` folder.
2. Updating a specified time-tracking database with a valid spreadsheet.

---

## Usage

1. Launch the Automation GUI by accessing the [`.exe`](https://drive.google.com/file/d/1afl8weB4m37HiVd-XIYmysF9lYuUKci1/view?usp=drive_link).
2. After opening, a GUI screen should appear:

[![Screenshot-2023-07-06-150824.jpg](https://i.postimg.cc/J0Rz8513/Screenshot-2023-07-06-150824.jpg)](https://postimg.cc/sQ0r9SG1)

3. Click the "Create Spreadsheet" button to generate a new time study spreadsheet and folder in a specified directory. See the ["Time Study Folder and Spreadsheet Automation"](https://github.com/will-mcintyre04/time-automation/wiki/Spreadsheet-and-Folder-Creation) documentation for usage and more information.
4. Click the "Update Database" button to update a given database with data from a verified spreadsheet. See the ["Database Updating Automation"](https://github.com/will-mcintyre04/time-automation/wiki/Database-Update-Automation) documentation for usage and more information.

---

## Dependencies

This script doesn't require any additional dependencies to be installed as it is packaged as an executable file. If curious, the script relies on the following libraries:

- `tkinter`: Used to create the graphical user interface (GUI).
- `subprocess`: Used to call external scripts.
- `os`: Used for file and directory operations.
- `PIL` (Python Imaging Library): Used to display the question mark button image in the GUI.

---

## Support

For any issues or inquiries, please contact Will McIntyre at WMcIntyre@metalumen.com.
