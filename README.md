# Campus Assignment Tracker

An automated university assignment management and deadline reminder system built using **n8n, Google Sheets and Gmail**.

## About the Project

The Campus Assignment Tracker helps university students organise their coursework and keep track of assignment deadlines.

Students submit their assignment details through an online registration form. The system stores the information in Google Sheets and automatically sends email confirmations and deadline reminders.

## Features

- Online assignment registration.
- Automatic assignment storage in Google Sheets.
- Email confirmation after successful registration.
- Automated 24-hour deadline reminders.
- Automated 1-hour deadline reminders.
- Tracking of sent reminders to prevent duplicate notifications.

## Technologies Used

- **n8n:** Workflow automation.
- **Google Sheets:** Assignment data storage.
- **Gmail:** Automated email notifications.

## How It Works

1. A student submits an assignment through the registration form.
2. n8n records the details in Google Sheets.
3. The student receives a confirmation email.
4. A separate reminder workflow checks upcoming deadlines.
5. Students receive reminders 24 hours and 1 hour before their deadlines.

## Project Structure

```text
campus-assignment-tracker/
│
├── README.md
└── Campus-Assignment-Tracker-clean.json
```

Additional reminder workflow exports and screenshots will be added.

## Learning Outcomes

This project demonstrates practical experience with:

- Workflow automation.
- API-based application integrations.
- Data management.
- Conditional logic.
- Automated email notifications.
- Building solutions to real-world student problems.

  
## Project Structure

The project contains two independent n8n workflows:

1. `Campus-Assignment-Tracker-clean.json` – Handles assignment registration and confirmation emails.
2. `Assignment-Deadline-Reminder-clean.json` – Checks deadlines every 15 minutes and sends 24-hour and 1-hour reminders.

Both workflows use the same Google Sheets document to store and retrieve assignment records.
## Author

**Elvis Wamuha**

Computer Science Student | Automation Enthusiast
