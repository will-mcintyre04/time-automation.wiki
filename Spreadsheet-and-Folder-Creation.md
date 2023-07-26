# Time Study Folder and Spreadsheet Creator

**Author:** Will McIntyre  
**Date:** 2023-06-26

---

## Description

This script allows the user to create a new folder and input a time tracking spreadsheet (copied from `J:\6.0 - Designer Folders\Will\Time Study Forms\Time Tracking Template v3`) with the same name and a 'Videos' folder within it. The script provides a Graphical User Interface (GUI) for the user to input the file name and destination folder path or use the default values. It is designed to standardize time-tracking documentation and increase efficiency in making folders.

See below for a screenshot of the `Time Tracking Templatev3.xlsm` file that is created.

<div align="center">
<img src="https://i.postimg.cc/yxJxXCk6/Screenshot-2023-07-07-071514.jpg"></img>
</div>

---

## Usage

1. Open the application from the main Time Study Automation GUI (download found [here](https://drive.google.com/file/d/1Fy28Ba5x0wQScx8R9H29Ba8LpitO5GhB/view?usp=sharing)).

2. After opening, a GUI screen should appear:

<div align="center">
<img src = "https://i.postimg.cc/Nfk9VLxv/Screenshot-2023-07-06-152826.jpg" alt="GUI screen"></img>
</div>

3. Enter the file name (without a date) when prompted. The script will create the file given the input and the current date. See below for an example on input and the structure created by the script.
```
Input: file_name
Current Date: 2023-07-24 (YYYY-MM-DD)

Created Structure:
|-- file_name 2023-07-24
|   |-- file_name 2023-07-24.xlsm
|   `-- Videos
```

4. Enter the destination folder path when prompted or leave it blank to use the default (`J:/6.0 - Designer Folders/Will/Time Study Forms/New Time Studies`). Click the `browse` button to select the destination folder interactively.

5. Click the `Create Folder and Spreadsheet` button to create a folder with the inputted name as well as a time-tracking .xlsm spreadsheet and a `Videos` folder within it. Alternatively, click the `Create and Open Spreadsheet` button to also open the newly created spreadsheet.

**Note:** The default source file path and other constants used in this script are specific to the author's directory structure. Modification discussions are to be forwarded to WMcIntyre@metalumen.com.

---

## Support
For any issues or inquiries, please contact Will McIntyre at WMcIntyre@metalumen.com.