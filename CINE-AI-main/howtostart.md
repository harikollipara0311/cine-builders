# How to Start the Application

Follow these steps to set up and run the Flask application:

### 1. Open Terminal in the Project Directory
Ensure your terminal is located in the root of the project folder:
```bash
cd a:\hari
```

### 2. Create a Virtual Environment
Create an isolated Python environment to manage dependencies:
```bash
python -m venv venv
```

### 3. Activate the Virtual Environment
Activate the environment so that installed packages are confined to this project:

**On Windows (PowerShell):**
```bash
.\venv\Scripts\Activate.ps1
```

**On macOS/Linux:**
```bash
source venv/bin/activate
```

### 4. Install Requirements
Install all the necessary Python dependencies listed in the file:
```bash
pip install -r requirements.txt
```

### 5. Configure Your API Key
Ensure you have a `.env` file in the root of your project directory containing your Gemini API key:
```env
GEMINI_API_KEY="your_api_key_here"
```

### 6. Run the Application
Start the Flask development server:
```bash
python app.py
```

### 7. Access the App
Once the server is running, open your web browser and go to:
[http://127.0.0.1:5000](http://127.0.0.1:5000)
