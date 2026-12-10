# AI-Based Website Testing Agent

An AI-powered website testing application that analyzes websites, generates test scenarios, executes browser-based tests, and produces test reports.

## Project Structure

- frontend/ - React application built with Vite.
- backend/ - FastAPI backend and Playwright-based test automation.
- backend/reports/ - Report generation functionality.
- backend/data/ - Application workflow data.

## Technology Stack

Frontend: React, JavaScript, Vite, Chart.js, React Router.

Backend: Python, FastAPI, Playwright, Pydantic, ReportLab.

## Setup

### Frontend
1. Open a terminal in the frontend folder.
2. Run: npm install
3. Run: npm run dev

### Backend
1. Open a terminal in the backend folder.
2. Create a virtual environment: python -m venv .venv
3. Activate it: .venv\Scripts\Activate.ps1
4. Install dependencies: pip install -r requirements.txt
5. Install browser: playwright install chromium

### Project Background

Developed as a college mini project to automate website testing using AI-assisted test generation and browser automation.

Original project repository: Automated Website Testing Agent

### License

No license has been specified. All rights remain with their respective copyright holders.