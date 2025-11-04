# 📥 How to Download This Project

## Method 1: Save to GitHub (Recommended)

1. **Use the "Save to GitHub" feature** in the Emergent platform
   - Look for the "Save to GitHub" button in the chat input area
   - This will push your code to a GitHub repository
   - You can then clone it to your local machine:

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

## Method 2: Manual Download

If you don't have access to the GitHub integration:

### Option A: Download as ZIP
1. If this is in a Git repository, you can download it as a ZIP file
2. Extract the ZIP to your desired location
3. Follow the setup instructions in README.md

### Option B: Copy Files Manually
1. Copy all project files to your local machine
2. Maintain the same directory structure
3. Exclude these folders (they will be regenerated):
   - `node_modules/`
   - `__pycache__/`
   - `venv/` or `.venv/`
   - `build/` or `dist/`

## 🚀 After Downloading

### 1. Open in VS Code

```bash
# Navigate to the project directory
cd path/to/your/project

# Open the VS Code workspace
code app.code-workspace
```

Or simply:
- Open VS Code
- File → Open Workspace from File
- Select `app.code-workspace`

### 2. Install Dependencies

**Backend:**
```bash
cd backend
python -m venv venv
# Activate venv (see README.md for your OS)
pip install -r requirements.txt
```

**Frontend:**
```bash
cd frontend
yarn install
```

### 3. Configure Environment Variables

**Backend:**
```bash
cd backend
cp .env.example .env
# Edit .env with your settings
```

**Frontend:**
```bash
cd frontend
cp .env.example .env
# Edit .env with your settings
```

### 4. Start Development

Follow the instructions in `README.md` to:
1. Start MongoDB
2. Start the backend server
3. Start the frontend server

## 🎯 Quick Start Commands

```bash
# Terminal 1 - Backend
cd backend
source venv/bin/activate  # or venv\Scripts\activate on Windows
uvicorn server:app --reload --host 0.0.0.0 --port 8001

# Terminal 2 - Frontend
cd frontend
yarn start
```

## 📚 Next Steps

1. Read the `README.md` for detailed setup instructions
2. Open `app.code-workspace` in VS Code for the best development experience
3. Install recommended VS Code extensions when prompted
4. Configure your environment variables
5. Start building!

## ❓ Need Help?

If you encounter any issues:
1. Check the Troubleshooting section in `README.md`
2. Ensure all prerequisites are installed (Python 3.8+, Node.js 16+, MongoDB)
3. Verify your environment variables are correctly set

## 🔐 Important Notes

- **Never commit `.env` files** to version control
- Use `.env.example` as a template
- Keep your API keys and secrets secure
- The `.gitignore` file is already configured to exclude sensitive files

Happy coding! 🚀
