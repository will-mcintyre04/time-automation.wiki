# Database Update Automation

**Author:** Will McIntyre  
**Date:** 2023-06-26

---

## Description

This script provides a graphical user interface (GUI) for updating or uploading data to a time study database from a time tracking spreadsheet. The user specifies the spreadsheet file and the desired database file to be updated or uploaded to.

## Usage
1. Launch the GUI from the main automation window.
2. The following screen should appear:

[![Screenshot-2023-07-07-073712.jpg](https://i.postimg.cc/tJsBWkWQ/Screenshot-2023-07-07-073712.jpg)](https://postimg.cc/m1G3GQm8)

3. Enter the path of the time tracking spreadsheet file into the first input.
4. Enter the path of the database file to be updated or leave blank to use the default (`C:/Users/WMcIntyre/time_study.db`).
5. Click the "Update Database" button to start the update process.

**Note:** The default database path and other constants used in this script are specific to the author's directory structure and can be modified according to your own requirements.

---

## Dependencies

The script relies on the following dependencies:

- `tkinter`: Used to create the graphical user interface (GUI).
- `sqlite`: Used to connect to the SQLite database.
- `openpyxl`: Used to load and manipulate Excel spreadsheets.