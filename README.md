# Untis Sync

A personal Python automation script that fetches school timetable data from **WebUntis** and synchronizes lessons, room changes, and cancellations with **Google Calendar**.

## Features

* **Automated Timetable Fetching:** Retrieves upcoming schedule blocks directly from WebUntis.
* **Google Calendar Integration:** Creates, updates, and removes calendar events to match current school hours.
* **Local Execution:** Runs locally on the user's machine using official Google OAuth 2.0 credentials.

## Setup & Usage

1. Install dependencies inside a Python virtual environment:
   ```bash
   pip install -r requirements.txt
