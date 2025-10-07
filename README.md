# Transcription API(FastAPI + OpenAI)
This is a basic text transcription API built with FastAPI. It uses OpenAI API to convert text input into transcribed output.

## Setup:
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/transcription.git
   cd transcription
   ```
2. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate      (or venv\Scripts\activate on windows)
    ```
3. Install dependencies:
   ```bash
     pip install -r requirements.txt
     ```
4. crate a .env file and add your OpenAi API key:
     OpenAI_API_KEY = your_api+key_here

5. Run the app:
   ```bash
   uvicorn main:app --reload
   ```
   

