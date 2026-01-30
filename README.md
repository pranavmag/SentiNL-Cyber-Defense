# SentiNL-Cyber-Defense

SentinL Cyber Defense 🛡️
SentinL is an interactive cybersecurity dashboard designed to help everyday users detect and understand common digital threats. Built with AI-driven analysis and modular security tools, it provides real-time insights into phishing attempts, password vulnerabilities, and data breaches.
🚀 Features

Scam Detection Engine
Analyzes suspicious messages using keyword heuristics and AI to identify manipulation tactics like urgency bias and authority spoofing. Provides threat scores and actionable explanations.
Password Strength Analyzer
Tests password security using entropy calculations (zxcvbn) and ranks passwords on a 5-tier system. Includes AI-powered feedback with technical improvement suggestions.
Breach Awareness Tool
Checks if email addresses appear in known data breaches via API integration and local database failsafe. Offers AI-generated remediation advice for compromised credentials.
AI-Powered Insights
Leverages Google Gemini 2.5 Flash to translate complex security risks into clear, human-readable explanations tailored for non-technical users.

🧠 Tech Stack

Python
Streamlit (UI framework & deployment)
Google Gemini API (google-generativeai)
zxcvbn (password strength library)
BreachDirectory API (via RapidAPI)
Lottie Animations (streamlit-lottie)

🖥️ Run Locally
bashgit clone https://github.com/pranavmag/sentinl.git
cd sentinl
pip install -r requirements.txt
export GOOGLE_API_KEY="your_api_key_here"
streamlit run app.py
📁 Project Structure

app.py — Main dashboard UI and navigation logic
scam_tool.py — Phishing detection module with hybrid analysis
pass_tool.py — Password evaluation and ranking system
leak_tool.py — Breach checker with dual-source architecture
requirements.txt — Project dependencies

🔒 Security & Privacy

API keys are managed via environment variables (not stored in repository)
No user credentials or input data is persisted or logged
All password analysis happens in-memory during active sessions
Local breach database serves as offline failsafe only

🔮 Future Improvements

Browser extension for real-time email/SMS scanning
Multi-language phishing detection
MITRE ATT&CK framework integration
Threat intelligence feed with geolocation mapping
Export functionality for security reports

📌 Project Status
Functional and deployed. Built as a hands-on demonstration of AI integration, modular software design, API orchestration, and secure credential management.
