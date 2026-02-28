# Pomodoro App

This is a classic Pomodoro application built entirely with Python and Tkinter. It helps you manage your time and stay focused by breaking work into intervals, traditionally 25 minutes long, separated by short and long breaks.

## Built With
* **Python**
* **Tkinter:** The standard Python GUI library used for rendering the application window and its components.
* **Math module:** Used for the internal timer logic.

## How to Run the Project

1. **Activate the Virtual Environment:**
   Run the following command to activate the environment managed by `uv`:
   ```bash
   .venv\Scripts\activate
   ```

2. **Run the Application:**
   Start the Pomodoro timer by executing the main script:
   ```bash
   python main.py
   ```

## Features
* **Work Intervals:** Dedicated 25 minutes focus timer.
* **Short Breaks:** 5-minute break timer after each work session.
* **Long Breaks:** 20-minute break after completing 4 continuous work sessions.
* **Visual Tracking:** Checkmarks appear as you finish intervals, and a dynamic label indicates your current session status (Work, Short Break, Long Break).
* **Reset Function:** Quickly restart the timer back to its initial state.
