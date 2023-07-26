# Database Update Automation

**Author:** Will McIntyre  
**Date:** 2023-06-26

---

## Description

This script provides a graphical user interface (GUI) for updating or uploading data to a SQLite relational database from a time tracking spreadsheet. The user specifies the spreadsheet file and the desired database file to be updated or uploaded to.

## Usage
1. Launch the GUI from the main automation window.
2. The following screen should appear:

<div align="center">
<img src="https://i.postimg.cc/tJsBWkWQ/Screenshot-2023-07-07-073712.jpg" alt = "GUI"></img>
</div>

3. Enter the path of the time tracking spreadsheet file into the first input.
4. Enter the path of the database file to be updated or leave blank to use the default (`C:/Users/WMcIntyre/time_study.db`).

      - The script will ensure that the database follows the format as shown in the reference template: `references/time_study_db_template`. For 
        simplicity, copy this file template and enter the path into the GUI.

      - If further customization and edits are desired, install the SQLite database engine [here](https://www.sqlite.org/download.html). SQLite is a 
        lightweight, serverless, self-contained, and open-source relational database management system (RDBMS) that is widely used in various 
        applications and software development. It allows data analysis and provides tools to edit the dataset uploaded.

5. Click the "Update Database" button to start the update process.

**Note:** The default database path and other constants used in this script are specific to the author's directory structure and can be modified according to your own requirements.

---

## Support

For any issues or inquiries, please contact Will McIntyre at william.d.j.mcintyre@gmail.com.