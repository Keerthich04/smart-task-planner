🧠 Smart Task Planner
A simple API that uses AI to break down your goals into actionable tasks.
This project provides a backend service built with FastAPI that can generate a detailed project plan from a single goal statement. It features a fallback local mode for deterministic planning and an integrated web UI to make it easy to use.

✨ Features
- AI-Powered Planning: Uses OpenAI (if configured) to create context-aware task lists.
- Reliable Fallback: Includes a local mode that generates a standard, structured plan without needing an API key.
- Automatic Timeframe Detection: Intelligently figures out your project duration from phrases like "in 2 weeks" or "in 30 days".
- Simple Frontend Included: A clean, single-page web interface is built-in and served directly by the API.
- Fast & Modern: Built with Python, FastAPI, and Pydantic for speed and reliability.

🚀 Quick Start
1. Setup
First, you'll need to clone the repository from GitHub. After that, install the necessary Python libraries, including FastAPI, Uvicorn, and OpenAI.
2. Configure API Key (Optional)
To enable the AI planning mode, you can create a .env file in the project's main directory and add your OpenAI API key to it. If you skip this step, the planner will work perfectly fine using its default local mode.
3. Run the Server
Launch the application by running the main.py file with a Uvicorn server.
4. Use the Planner
Once the server is running, just open your web browser and go to http://127.0.0.1:8000. You can enter your goal there, click "Generate Plan," and see the results!

📝 API Usage
You can also interact with the API directly through the POST /generate_plan endpoint. Sending a JSON object with your goal text will return a structured plan with tasks, timelines, and dependencies.
