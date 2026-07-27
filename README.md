# 🧪 AI Lab Assistant

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://ai-lab-assistant-gfbnnvzkauwxdqv89rh6ct.streamlit.app)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/zarminag722-tech/ai-lab-assistant)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![OpenRouter API](https://img.shields.io/badge/AI-OpenRouter%20API-7400FF?style=for-the-badge)](https://openrouter.ai/)

> **An intelligent, 24/7 AI-powered academic companion built to help university science and computer science students perform experiments safely, troubleshoot errors, and format publication-ready lab reports instantly.**

---

## 🚀 Live Application & Repository

- 🌐 **Live Deployed Application:** [https://ai-lab-assistant-gfbnnvzkauwxdqv89rh6ct.streamlit.app](https://ai-lab-assistant-gfbnnvzkauwxdqv89rh6ct.streamlit.app)
- 📦 **GitHub Source Repository:** [https://github.com/zarminag722-tech/ai-lab-assistant](https://github.com/zarminag722-tech/ai-lab-assistant)

---

## 📌 Problem Statement & Target Audience

### 🎯 The Problem
University students in STEM fields (Chemistry, Physics, Biology, Computer Science, and Engineering) face recurring challenges when preparing for and completing laboratory sessions:
1. **Unstructured & Unsafe Information:** Standard web searches yield fragmented lab instructions that often omit crucial safety precautions, dangerous chemical handling procedures, or required protective gear.
2. **In-Lab Errors & Confusion:** Students lack immediate guidance when experimental outcomes deviate from expectations or when code/apparatus fails during execution.
3. **Time-Consuming Lab Report Formatting:** Converting handwritten lab notes and raw observations into structured, academic-grade lab reports is inefficient and prone to formatting errors.

### 💡 The Solution
**AI Lab Assistant** acts as an instant, expert lab tutor. It generates structured, safety-first experiment guides with detailed procedures, expected observations, troubleshooting steps, and automatically formats raw student notes into formal academic reports.

### 👥 Target Audience
- **University Undergraduate & Postgraduate Students** (Science & CS majors)
- **Graduate Teaching Assistants (TAs)** & Lab Instructors
- **STEM Researchers & High School Science Educators**

---

## ✨ Features & Capabilities

### 📋 1. Experiment Guide Generator
- **Instant Procedure Synthesis:** Generates step-by-step experimental protocols for any university science lab (e.g., *Acid-Base Titration*, *DNA Extraction*) or Computer Science lab (e.g., *Binary Search Trees*, *Socket Programming*).
- **Safety First Architecture:** Highlights compulsory safety protocols, chemical hazard warnings, and required apparatus/PPE before presenting procedures.
- **Troubleshooting & Expected Outcomes:** Predicts common student mistakes, offers corrective measures, and details exact expected observations (color changes, mathematical outputs, runtime states).
- **Data Recording Templates & LaTeX Formulas:** Provides structured data tables for note-taking and standard calculation formulas in LaTeX format.

### 📑 2. Academic Lab Report Formatter
- **Raw-to-Formal Conversion:** Converts rough student notes, titles, aims, and raw numerical observations into a polished, university-standard lab report.
- **Structured Academic Layout:** Enforces standard academic sections: *Title, Objective/Aim, Observations/Data Table, and Analytical Conclusion*.

### ⚡ 3. Dynamic Multi-Model Auto-Fallback Engine
- **Dynamic API Fetching:** Connects to OpenRouter to query active LLM endpoints dynamically.
- **Zero-Downtime Resilience:** Implements an automated fallback chain across up to 5 active models to guarantee 100% service uptime even if a specific model encounters rate limits or maintenance.

---

## 🤖 The AI Feature & System Prompt

The core intelligence of **AI Lab Assistant** is engineered using prompt-constrained LLM completion via the OpenRouter API.

### 🎯 What the AI Feature Does
The AI acts as a rigorous academic tutor. It enforces safety protocol rules, structures raw query text into reproducible methodology, and structures student data into clean Markdown formatting with clear hierarchy.

### 📜 System Prompt / System Instructions
```text
You are an expert AI Lab Assistant for university students.
Always follow this structured response format:
1. **Safety First & Equipment**: List precautions and apparatus needed.
2. **Step-by-Step Procedure**: Clear numbered instructions.
3. **Expected Observations & Troubleshooting**: What should happen and common mistakes.

Keep explanations clear, structured, and academic.
```

### 🧠 Prompt Engineering Strategy
- **Role Definition:** Establishes domain authority as an expert university lab assistant.
- **Enforced Response Schema:** Standardizes every response into 3 compulsory sections (*Safety/Equipment*, *Procedure*, *Observations/Troubleshooting*).
- **Academic Tone:** Ensures concise, precise, and educational vocabulary without generic filler.

---

## 🛠️ Tools, Services & AI Models

| Component | Technology / Service Used | Description |
| :--- | :--- | :--- |
| **Frontend & UI** | [Streamlit](https://streamlit.io/) | Lightweight Python web framework for responsive UI |
| **Backend Runtime** | Python 3.10+ | Core application logic and API orchestration |
| **AI Infrastructure** | [OpenRouter API](https://openrouter.ai/) | Unified API gateway for accessing state-of-the-art open models |
| **AI Models (Primary & Fallbacks)** | `stepfun/step-1-flash:free`<br>`qwen/qwen-2.5-72b-instruct:free`<br>`google/gemma-2-9b-it:free` | High-performance open LLMs powering reasoning and formatting |
| **HTTP Client** | `requests` | Python library for dynamic model querying |
| **Hosting & Cloud** | [Streamlit Community Cloud](https://streamlit.io/cloud) | Serverless cloud deployment |
| **Version Control** | Git & GitHub | Source code management |

---

## 📸 Screenshots of the App in Action

### 1. 📋 Experiment Guide Search Interface
*The main landing view allowing students to search for any science or CS experiment protocol.*

![Experiment Guide Interface](./Screenshot%202026-07-27%20002635.png)

---

### 2. 📑 Lab Report Generator Interface
*The interactive formatting suite where students input raw observations and objective statements.*

![Lab Report Generator Interface](./Screenshot%202026-07-27%20002757.png)

---

### 3. 🧪 Live Generated Experiment Guide & Safety Protocol
*Example output generated in real-time showing safety equipment lists, step-by-step procedures, and structured troubleshooting tables.*

![Generated AI Output in Action](./Screenshot%202026-07-27%20Generated%20Result.png)

---

## ⚙️ How to Run the Project Locally

Follow these simple steps to run **AI Lab Assistant** on your local machine:

### Prerequisites
- Python 3.8 or higher installed on your system.
- An **OpenRouter API Key** (available for free at [openrouter.ai](https://openrouter.ai/)).

### Step 1: Clone the Repository
```bash
git clone https://github.com/zarminag722-tech/ai-lab-assistant.git
cd ai-lab-assistant
```

### Step 2: Install Dependencies
Install all required Python packages listed in `requirements.txt`:
```bash
pip install -r requirements.txt
```

### Step 3: Configure API Key
Set your OpenRouter API Key in your environment variable:

**On Windows (PowerShell):**
```powershell
$env:OPENROUTER_API_KEY="your_openrouter_api_key_here"
```

**On Linux / macOS:**
```bash
export OPENROUTER_API_KEY="your_openrouter_api_key_here"
```

*(Alternatively, create a `.streamlit/secrets.toml` file in the project root and add `OPENROUTER_API_KEY = "your_key_here"`)*

### Step 4: Run the Streamlit Application
Start the local development server:
```bash
streamlit run app.py
```

The application will open automatically in your browser at `http://localhost:8501`.

---

## 🎓 Academic Presentation & Summary

This project was engineered to showcase practical AI application design, robust error handling with model fallbacks, and real-world value for university STEM education. 

---
*Developed with ❤️ for Students and Educators worldwide.*
