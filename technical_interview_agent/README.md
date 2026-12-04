# Technical Interview Simulation & Adaptive Evaluation Agent
Frontend prototype for a college project. Built with HTML, CSS, JavaScript and localStorage.

## Run
1. Extract this ZIP and open the `technical_interview_agent` folder in VS Code.
2. Install the Live Server extension.
3. Right-click `index.html` → Open with Live Server.
4. Register a demo account, sign in, and start an interview.

## Files
- `index.html`: login
- `register.html`: registration
- `dashboard.html`: dashboard
- `interview.html`: questions and adaptive difficulty demo
- `result.html`: score and feedback
- `history.html`: previous attempts
- `profile.html`: profile settings
- `css/style.css`: responsive styling
- `js/app.js`: functionality

## Important limitations
This is a frontend prototype. Data is stored in the current browser's localStorage. Passwords are stored locally in plain text, so use only a demo password and never reuse a real password. A production system requires backend authentication, password hashing, and a database. The score uses keyword matching, not a real AI model; it should be described as a basic prototype evaluation method. The adaptive difficulty rule is also a simple demonstration.
