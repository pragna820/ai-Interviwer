 AI Interviewer 🎯

About the Project

Preparing for a job interview can be challenging, especially when you don't have someone available to practice with. That's why I started building AI Interviewer.
AI Interviewer is a Python-based application that helps candidates practice interviews using AI. Users can enter their details, upload their resume, select the job role they are preparing for, and participate in an interview based on their profile.
The goal of this project is to make interview preparation easier, more interactive, and accessible.

✨ Key Features

- Candidate Information: Users can enter their name and the job role they want to apply for.
- Resume Upload: Upload a resume so the application can understand the candidate's skills and experience.
- AI-Powered Resume Analysis: The application uses an LLM to process resume information and support personalized interview preparation.
- Multiple Interview Modes: Users can choose between a text-based interview and a video interview.
- Interactive AI Interview: Practice answering questions related to the selected job role and resume.
- Video Avatar Integration: Beyond Presence is used for the video avatar experience.
- Performance Evaluation: At the end of the interview, users receive a score and feedback to help them understand their performance.

🛠️ Technologies Used

- Python – Main programming language.
- Streamlit – Used to build the interactive web application.
- Groq API – Provides access to LLM capabilities for AI-powered interview interactions.
- LLM (Large Language Model) – Helps process resume information and generate interview-related responses.
- Beyond Presence – Used for the AI video avatar experience.

📂 Project Structure

text
AI-Interviewer/
│
├── app.py
├── ai_helpers.py
├── auth.py
├── avatar.py
├── landing.py
├── utils.py
├── requirements.txt
├── .env.example
├── .gitignore
├── PRD.md
└── README.md

 ⚙️ How to Run the Project
Follow these steps to run the application on your computer.

1. Clone the Repository
bash
git clone https://github.com/pragna820/ai-Interviwer.git

 2. Open the Project Folder
bash
cd ai-Interviwer

 3. Create a Virtual Environment
bash
python -m venv .venv

 4. Activate the Virtual Environment
For Windows PowerShell:
powershell
.venv\Scripts\Activate.ps1

 5. Install the Required Packages
bash
pip install -r requirements.txt

 6. Configure API Keys
Create a .env file using .env.example as a reference.
Add the required API keys and credentials to the .env file.

Important: Never share or upload your actual API keys to GitHub.

7. Run the Application
bash
python -m streamlit run app.py
After running the command, open the local URL displayed in your terminal to use the application.

🎯 Project Goal
The main aim of AI Interviewer is to help job seekers build confidence, improve their interview skills, and prepare for opportunities in their chosen career paths.

 👩‍💻 Developed By

Pragna Vuyyuru

AI & Data Science Graduate

GitHub: [pragna820](https://github.com/pragna820)


This project is being developed as a practical learning experience to explore Python, LLMs, API integration, and AI-powered application development.
