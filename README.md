# AI-Based Website Testing Agent

### AI-Assisted Test Case Generation, Browser Automation & Automated Reporting

## 📌 Project Overview

The AI-Based Website Testing Agent is an intelligent web application designed to simplify and automate the software testing process. It uses AI-assisted analysis to convert user-provided testing requirements into structured test scenarios and supports automated browser testing through Playwright.

The application provides a centralized dashboard where users can configure an application under test, submit requirements through text or file uploads, review generated test scenarios, approve test cases, and execute browser-based tests.

It integrates a React-based frontend with a Python FastAPI backend to provide an interactive testing workflow. The system also supports execution tracking, screenshots, and test report generation to help users analyze testing results efficiently.

## 🎯 Key Outcomes

- AI-assisted generation of structured test scenarios from natural-language requirements.
- Simplified test planning through text input, file uploads, and ZIP folder uploads.
- Browser automation using Playwright for executing approved test scenarios.
- Test scenario review and approval before execution.
- Centralized execution tracking and test result management.
- Automated report generation with supporting screenshots and artifacts.

## 🧩 Modules Implemented

### 1️⃣ Project Configuration Module

Allows users to configure the application they want to test.

**Features:**
- Project selection for Web, Mobile App, and Admin Portal.
- Application URL configuration.
- Authentication configuration options:
  - None
  - Basic Authentication
  - Bearer Token
  - API Key
- Backend connection testing.

### 2️⃣ Requirement Input & AI Analysis Engine

Accepts testing requirements and analyzes them to generate structured test scenarios.

**Features:**
- Text-based requirement submission.
- File upload for testing requirements.
- ZIP folder upload.
- AI-assisted requirement analysis.
- Integration with Groq and Perplexity API providers.
- Generated analysis available for review.

### 3️⃣ Test Scenario Review & Approval Module

Allows users to inspect generated test scenarios before running them.

**Features:**
- Review generated test scenarios.
- Examine proposed testing steps.
- Approve scenarios for execution.
- Store approved scenarios for the testing workflow.

### 4️⃣ Automated Browser Testing Engine

Executes approved test scenarios using browser automation.

**Features:**
- Browser automation using Playwright.
- Automated execution of testing actions.
- Browser interaction and validation.
- Screenshot capture during execution.
- Execution status tracking.

### 5️⃣ Execution Dashboard & Reporting Module

Provides visibility into test executions and generated reports.

**Features:**
- View previous test runs.
- Track execution results.
- Access generated reports.
- Export test reports in PDF format.
- View screenshots and supporting execution artifacts.

## 🛠️ Technologies Used

**Frontend**
- React.js
- JavaScript
- HTML5
- CSS3
- Vite

**Backend**
- Python
- FastAPI
- Uvicorn
- Pydantic

**AI & Automation**
- Groq API
- Perplexity API
- Playwright

**Libraries & Tools**
- Requests
- Python-dotenv
- ReportLab
- Python Multipart
- Git & GitHub
- VS Code

## 📆 Project Workflow

🔹 **Step 1: Application Configuration**
- Select the project type.
- Enter the application URL.
- Configure authentication details if required.
- Test the backend connection.

🔹 **Step 2: Requirement Submission**
- Enter testing requirements through text input.
- Upload requirement files or ZIP folders.
- Submit the input for AI-assisted analysis.

🔹 **Step 3: Test Scenario Generation**
- Analyze the submitted requirements.
- Generate structured test scenarios.
- Review the generated analysis.

🔹 **Step 4: Approval & Execution**
- Approve the required test scenarios.
- Execute approved scenarios through Playwright.
- Capture execution screenshots and results.

🔹 **Step 5: Reporting**
- View execution history.
- Review test results.
- Access generated PDF reports and supporting artifacts.

## ▶️ How to Run the Project

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/PravalikaJedla77/AI-Based-Website-Testing-Agent.git
cd AI-Based-Website-Testing-Agent
```

### 2️⃣ Set Up the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a Python virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Install the Playwright Chromium browser:

```bash
playwright install chromium
```

### 3️⃣ Configure AI API Keys

Create a `.env` file inside the `backend` directory and add your API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Alternatively, configure `PERPLEXITY_API_KEY` if using the Perplexity provider.

Keep your `.env` file private. Do not upload API keys to GitHub.

### 4️⃣ Start the Backend Server

From the `backend` directory, run:

```bash
python reports/ai_test_automation.py
```

When the command-line menu appears, select:

```text
8
```

The FastAPI server starts at:

```text
http://127.0.0.1:8000
```

Backend health check:

```text
http://127.0.0.1:8000/api/health
```

### 5️⃣ Set Up the Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install frontend dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

Open the application in your browser:

```text
http://127.0.0.1:5173/
```

## 📌 Future Enhancements

- Expanded support for mobile application testing.
- Advanced test result analytics and visual dashboards.
- More browser and cross-browser testing capabilities.
- Enhanced test coverage and validation.
- Integration with CI/CD pipelines.
- Test scheduling and automated regression testing.

## 👤 Author

**J. Pravalika**  
AI & Software Development Enthusiast

GitHub: https://github.com/PravalikaJedla77

LinkedIn: https://linkedin.com/in/pravalika-jedla