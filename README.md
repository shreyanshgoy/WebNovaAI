# 🚀 AI Web Builder (WebNovaAI)

An AI-powered website generation platform that transforms natural language prompts into complete, responsive websites using Generative AI.

Instead of manually writing HTML, CSS, and JavaScript, users can simply describe the website they want, and the application generates the corresponding code.

## 🌟 Project Overview

AI Web Builder is designed to simplify website development by using Generative AI. Users enter a prompt describing their requirements, and the application processes it through an AI-powered backend to generate website code.

The generated website can be previewed, edited, downloaded, and prepared for publishing.

## ✨ Key Features

- **AI Website Generation:** Generate complete websites using simple natural language prompts.
- **Prompt Enhancement:** Improve user prompts to generate more relevant website output.
- **Live Website Preview:** View generated websites directly inside an iframe.
- **Code Editor:** View and edit generated HTML, CSS, and JavaScript in separate tabs.
- **Voice Input:** Provide website requirements using voice input.
- **Responsive Preview:** Switch between desktop and mobile preview modes.
- **Download Website:** Export the generated website as a ZIP file.
- **Publish Option:** Includes a publishing workflow connected to a backend API endpoint.

## 🛠️ Tech Stack

### Frontend
- React.js
- Vite
- Redux
- HTML5
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js

### Artificial Intelligence
- Generative AI APIs
- Gemini API
- AI-powered prompt processing and code generation

### Other Tools
- Git and GitHub
- JSZip (for downloading generated website files)
- REST APIs

## 🏗️ System Architecture

The application follows a frontend-backend-AI service architecture.

1. **User Input:** The user enters a natural language prompt describing the required website.
2. **Frontend Processing:** React handles the user interface and sends the generation request to the backend.
3. **Backend Processing:** Node.js and Express receive the request and communicate with the AI service.
4. **AI Code Generation:** The AI model processes the prompt and generates HTML, CSS, and JavaScript.
5. **Response Handling:** The generated code is returned to the frontend.
6. **Website Rendering:** The generated website is displayed using an iframe.
7. **Additional Operations:** Users can edit the code, preview different screen sizes, download the website, and use the publishing workflow.

## 📂 Project Structure

```text
AI-Web-Builder/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── routes/
│   ├── controllers/
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
```

*Note: This is a representative structure. Adjust it to match your actual repository.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd AI-Web-Builder
```

### 2. Install Frontend Dependencies

```bash
cd frontend
npm install
```

### 3. Install Backend Dependencies

Open another terminal:

```bash
cd backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the backend directory and configure the API credentials required by your AI integration.

```env
PORT=5000
GEMINI_API_KEY=your_api_key_here
```

Never commit your actual API keys to GitHub.

### 5. Run the Application

Start the backend:

```bash
cd backend
npm run dev
```

Start the frontend:

```bash
cd frontend
npm run dev
```

Open the local URL displayed by Vite in your browser.

*Note: Update the commands and environment variable names according to your actual package.json and backend configuration.*

## 💡 Example Usage

**Input Prompt:**

"Create a modern portfolio website for a software developer with a dark theme, navigation bar, skills section, project cards, and contact form."

**Expected Output:**

An AI-generated website containing:
- Responsive navigation bar
- Developer introduction section
- Skills and technologies section
- Project showcase
- Contact section
- Modern styling and layout

## 🎯 Project Objectives

- Reduce the time required for building basic websites.
- Make website development accessible to non-technical users.
- Explore practical applications of Generative AI.
- Understand frontend-backend communication and third-party AI integrations.
- Build an interactive application combining web development and AI.

## 🔮 Future Improvements

- Support for additional AI models.
- More advanced website customization.
- User authentication and saved projects.
- Improved code generation and validation.
- Production-ready website deployment.
- More website templates and design options.

## 👨‍💻 Developer

**Shreyansh Goyal**

B.Tech – Artificial Intelligence and Data Science

GitHub: [Your GitHub Profile](https://github.com/shreyanshgoy)

---

⭐ If you find this project interesting, consider giving the repository a star!
