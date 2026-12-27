# CareerAI – Agentic AI-Based Intelligent Career and Job Application Assistant

CareerAI is an AI-powered career assistance system designed to help college students, fresh graduates, and job seekers improve their career readiness.

It uses multiple specialized AI agents powered by the Google Gemini API to analyze resumes, evaluate job suitability, identify skill gaps, and generate personalized career roadmaps.

## 🎯 Problem Statement

Students and fresh graduates often face difficulties understanding their career readiness, identifying the skills required for their desired jobs, and planning their career development.

CareerAI addresses these challenges by providing intelligent resume analysis, job matching, skill gap identification, and structured career guidance through a coordinated multi-agent workflow.

## ✨ Key Features

### 1. Resume Analysis Agent
- Upload and analyze resumes in PDF format.
- Extract relevant information from resumes.
- Identify technical skills, strengths, and areas for improvement.

### 2. Job Matching Agent
- Compare an uploaded resume with a job description.
- Estimate the candidate's job match percentage.
- Identify matching and missing or undemonstrated skills.

### 3. Skill Gap Analysis Agent
- Analyze existing skills against a selected career role.
- Identify skills that need improvement.
- Provide a learning plan and recommended resources.

### 4. Career Roadmap Agent
- Generate personalized career development plans.
- Provide 30-day, 60-day, and 90-day learning goals.
- Suggest projects, learning resources, and career preparation steps.

### 5. Coordinator Agent
- Coordinates context between the specialized agents.
- Uses relevant previous reports when appropriate.
- Helps maintain consistency with the selected target career role.

## 🏗️ System Architecture

CareerAI follows a coordinated multi-agent architecture.

1. The user uploads a resume in PDF format.
2. The Resume Analysis Agent extracts and analyzes resume information.
3. The user selects an individual agent to perform a specific task.
4. The Coordinator selects relevant previously generated context.
5. The selected agent processes the request using the Gemini API.
6. The generated report is displayed on the dashboard.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| Google Gemini API | AI-powered analysis and generation |
| PyMuPDF | PDF text extraction |
| HTML | Webpage structure |
| CSS | User interface styling |
| JavaScript | Frontend interactions |
| python-dotenv | Environment variable management |
| Visual Studio Code | Development environment |

## 📁 Project Structure

```text
Agentic-Career-Assistant/
│
├── app.py
├── requirements.txt
├── .gitignore
│
├── templates/
│   └── index.html
│
└── static/
    └── style.css
```

## ⚙️ Installation and Setup

### Prerequisites
- Python 3.11
- Visual Studio Code
- Google Gemini API key

### Step 1: Clone the repository

```bash
git clone https://github.com/dsweetyevangelin/Agentic-Career-Assistant.git
```

### Step 2: Open the project folder

```bash
cd Agentic-Career-Assistant
```

### Step 3: Create a virtual environment

```bash
py -3.11 -m venv .venv
```

### Step 4: Activate the virtual environment (Windows)

```bash
.venv\Scripts\Activate.ps1
```

### Step 5: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Configure the Gemini API key

Create a `.env` file in the project root directory and add:

```text
GEMINI_API_KEY=your_gemini_api_key
```

Replace `your_gemini_api_key` with your own API key. Never share or upload your actual API key.

### Step 7: Run the application

```bash
python app.py
```

Open the following address in your browser:

```text
http://127.0.0.1:5000
```

## 🧪 Testing

The application can be tested using different resumes and target career roles.

| Test Case | Input | Expected Result |
|---|---|---|
| Test 1 | Upload a valid PDF resume | Resume analysis report |
| Test 2 | Enter a Python Developer job description | Job matching report |
| Test 3 | Select AI/ML Engineer as target role | Skill gap analysis |
| Test 4 | Generate a roadmap for a selected role | Personalized career roadmap |
| Test 5 | Upload an invalid or empty file | Appropriate error message |

## ⚠️ Limitations

- AI-generated reports may not always be completely accurate.
- Job match percentages are estimates and not actual hiring decisions.
- The application currently supports PDF resume uploads.
- Resume and generated report data are maintained temporarily during the server session and are not stored in a permanent database.
- Internet connectivity is required to access the Gemini API.

## 🚀 Future Enhancements

- Job portal integration.
- Resume improvement suggestions.
- Persistent user profiles and report storage.
- More specialized career guidance agents.
- Interview preparation and mock interview functionality.

## 👩‍💻 Project Information

**Project Title:** Agentic AI-Based Intelligent Career and Job Application Assistant

**Project Name:** CareerAI

**Category:** Agentic Artificial Intelligence

**Developer:** Sweety Evangelin D.

**Department:** CSE – Artificial Intelligence and Machine Learning

**College:** S.A. Engineering College, Chennai

---

*CareerAI – Build a Career That Matches Your Potential.*
