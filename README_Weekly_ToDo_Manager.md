## Project Title
**Python Mini Project – Daily Habit Failure Tracker**

---

## Description
The **Daily Habit Failure Tracker** is a menu-driven, console-based Python application designed to help users identify and understand their bad habit patterns using a reverse-tracking approach. Instead of recording positive habits, the system focuses on moments when users fail to avoid negative habits. This method encourages honest self-reflection and helps reveal triggers, recurring patterns, and intensity levels of habit failures.

By clearly documenting failures, users gain better awareness of their behavior and can take more informed steps toward self-improvement.  

This project is developed as part of the **Python Mini Project assignment** and demonstrates the practical application of fundamental Python concepts taught in class.

---

## Features
- Add new failure records with habit name, intensity rating, trigger, and notes  
- View all recorded failures with timestamps  
- Search failure records by habit name (case-insensitive and partial match supported)  
- View statistics showing most common failures and average intensity  
- Track failure intensity on a scale from 1 (minor slip) to 10 (major slip)  
- Delete failure records when required  
- Automatically save and load data using a JSON file  
- Handle invalid user input using exception handling  
- Automatic date and time stamping for each entry  

---

## Concepts Used

### Data Structures
- **List** to store multiple failure records (`failure_records`)  
- **Dictionary** to store individual failure details such as id, habit, intensity, trigger, notes, date, and time  
- **List of dictionaries** for organized data storage  

### Control Flow
- `while` loop for continuous menu execution  
- `for` loops for iterating through records  
- Multiple `if / elif / else` statements for menu selection and validation  

### Functions
- `load_data_from_file()`  
- `save_data_to_file()`  
- `add_failure_record()`  
- `view_all_failures()`  
- `search_failures()`  
- `view_statistics()`  
- `delete_failure()`  
- `display_menu()`  
- `main()`  

### Methods Used
- **List methods**: `append()`, `pop()`  
- **Dictionary methods**: `get()`, `items()`, `keys()`  
- **String methods**: `strip()`, `lower()`, `title()`, `capitalize()`  
- **f-strings** for formatted output  

### Exception Handling
- `try / except FileNotFoundError` for missing files  
- `try / except json.JSONDecodeError` for corrupted JSON data  
- `try / except ValueError` for invalid numeric input  
- General exception handling for file operations  

### Additional Concepts
- `datetime` module for timestamps  
- `json` module for file handling  
- `lambda` functions for sorting  
- `enumerate()` for indexed iteration  
- List comprehension for filtering search results  

---

## Instructions to Run the Program

### Requirements
- Python 3.6 or higher  
- No external libraries required  

### Steps
1. Download `habit_tracker.py`  
2. (Optional) Place `failure_data.json` in the same folder  
3. Open terminal or command prompt  
4. Navigate to the project directory  
5. Run the program:
   ```bash
   python habit_tracker.py
   ```
6. Follow the on-screen menu instructions  

---

## Input Guidelines

### Adding a Failure
- **Habit Name**: Name of the habit you failed to avoid  
- **Intensity**: Number from 1 to 10  
- **Trigger**: Reason for the failure  
- **Notes**: Optional additional details  

### Menu Navigation
- Enter numbers corresponding to menu options  
- Invalid inputs are handled gracefully  
- Always choose **Save & Exit** to store data  

### Searching
- Case-insensitive and partial search supported  

### Deleting
- Enter the exact failure ID  
- Deleted records cannot be recovered  

---

## File Handling Details
- Data is stored in `failure_data.json`  
- File is loaded automatically on startup  
- File is created if it does not exist  
- Data is saved when exiting properly  

---

## Author Information
**Name**: 
**Course**: Python Programming  
**Project**: Python Mini Project – Daily Habit Failure Tracker  
**Date**: January 2026  
**Domain**: Personal Development and Habit Tracking  
