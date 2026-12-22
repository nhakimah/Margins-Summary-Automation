# Automated 7-Day Margin Analysis & Reporting Pipeline

An automated data pipeline and AI-assisted reporting workflow that pulls daily margin Excel files from Gmail, saved into Google Drive, compiles a rolling 7-day dataset, generates visual reports, and delivers daily summaries via email.

> **Data Privacy Note:** All sensitive company figures and proprietary values in the sample outputs and screenshots have been redacted/masked for confidentiality.

---

## Project Overview

Manually downloading, merging, and analyzing daily margin spreadsheets is repetitive and prone to error. This project automates the end-to-end process by combining **Google Apps Script** for scheduled data collection and delivery with **Gemini Skills** for visualization and "What & Why" variance analysis.

### Key Features
* **Automated File Grabber:** Scans a designated Google Drive folder and automatically pulls the past 7 days of margin Excel files.
* **Rolling 7-Day Compilation:** Consolidates and updates the dataset into a unified structure for trend tracking.
* **Scheduled Daily Execution (9:00 AM – 10:00 AM):** Configured with a time-driven trigger so both the file grabber and email delivery run automatically every morning without manual intervention.
* **Visualizations & Analysis:** Generates margin trend visuals and breaks down the *what* (key variances) and *why* (underlying drivers) behind margin movements.

---

## Project Assets & Demo

### 1. Google Apps Script (File Grabber & Email Automation)
The core automation script handling Google Drive file retrieval, compilation, and scheduled email dispatch is available here:
* **[View Google Apps Script](https://script.google.com/d/1_aEWPSI6QA86x7yZdZBQ9rxcDxx7txpq4fXfboxx1HztbJktwOvbtrBC/edit?usp=sharing)**

### 2. Compiled Report Output (Redacted)
A sample of the generated and edited margin update report can be viewed in this repository:
* **[`margins_update.pdf`](./margins_update.pdf)**

### 3. Automated Email Delivery
Below is a screenshot of the automated daily email delivered between **9:00 AM and 10:00 AM**:

![Automated Email Delivery Screenshot](./email_delivery_screenshot.png)

---

## Automation Schedule

| Task | Trigger Type | Schedule |
| :--- | :--- | :--- |
| **Drive File Grabber & Compilation** | Time-driven (Daily) | 9:00 AM – 10:00 AM |
| **Automated Email Delivery** | Time-driven (Daily) | 9:00 AM – 10:00 AM |

---

## Tech Stack
* **Google Workspace:** Google Drive, Google Sheets, Gmail
* **Automation:** Google Apps Script (Time-Driven Triggers)
* **AI & Analysis:** Gemini Skills (for charting and "What & Why" variance analysis)

---

## Repository Structure
```text
├── README.md
├── margins_update.pdf              # Redacted sample of the 7-day margin report
└── email_delivery_screenshot.png   # Screenshot of the automated 9–10 AM email
```