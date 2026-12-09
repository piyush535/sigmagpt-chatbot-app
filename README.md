# SigmaGPT – Smart AI Workspace 🤖

SigmaGPT is an AI-powered chatbot application built using the **Google Gemini API**. It provides an interactive conversational experience with intelligent chat management and automatic conversation categorisation.

🌐 **Live Demo:** [SigmaGPT](https://sigmagpt-chatbot-app.vercel.app)

## ✨ Features

- **AI-Powered Chat:** Get intelligent responses using Google Gemini.
- **User Authentication:** Secure user registration and login.
- **Chat Management:** Create, manage and delete conversations.
- **Automatic Chat Categorisation:** Organises conversations into relevant topic-based categories.
- **Chat Search:** Easily find previous conversations.
- **Responsive UI:** Clean and user-friendly interface.

## 🏗️ Architecture

![SigmaGPT Architecture](<img width="1200" height="800" alt="image" src="https://github.com/user-attachments/assets/b879b313-5b96-4802-8861-9c2f1fe13e5d" />
)

SigmaGPT follows a classic three-tier design with an external AI service:

| Layer | Technology | Responsibility |
| ----- | ---------- | -------------- |
| **Frontend** | React.js (Vercel) | Login/register pages, chat window, sidebar with history and categories, chat search |
| **Backend** | Node.js + Express.js (Render) | REST API, JWT authentication middleware, password hashing with bcryptjs, chat and categorisation logic |
| **Database** | MongoDB + Mongoose | Persists users (hashed credentials) and chats (messages and categories) |
| **External AI** | Google Gemini API | Generates chat responses and supports topic-based categorisation |

### Request flow

1. The user opens the React app in the browser and registers or logs in.
2. The backend verifies credentials (bcryptjs) and returns a **JWT**, which the frontend attaches to every later REST request.
3. When the user sends a prompt, the backend validates the JWT and forwards the prompt to the **Gemini API**.
4. Gemini's response is returned to the backend, saved to MongoDB with the chat, and sent back to the UI.
5. The chat is assigned a topic category, which appears in the sidebar and can be searched.

## 🛠️ Tech Stack

| Category       | Technologies              |
| -------------- | ------------------------- |
| Frontend       | React.js, JavaScript, CSS |
| Backend        | Node.js, Express.js       |
| Database       | MongoDB, Mongoose         |
| AI Integration | Google Gemini API         |
| Authentication | JWT, bcryptjs             |
| Deployment     | Vercel, Render            |

## 📁 Project Structure

```
sigmagpt-chatbot-app/
├── Backend/      # Express API, auth, chat logic, Mongoose models
├── Frontend/     # React application
├── docs/         # Architecture diagram
└── README.md
```

## 🚀 Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/piyush535/sigmagpt-chatbot-app.git
cd sigmagpt-chatbot-app
```

**2. Install dependencies**

Install dependencies separately inside the `Frontend` and `Backend` directories.

```bash
cd Backend
npm install

cd ../Frontend
npm install
```

**3. Configure environment variables**

Create `.env` files in the respective directories and configure the required variables, such as:

- MongoDB connection URI
- Gemini API key
- JWT secret
- Backend and frontend API URLs

**4. Run the application**

Start the backend and frontend development servers using their respective npm scripts.

## 📌 Future Enhancements

- Improved AI-based categorisation.
- Custom user-defined categories.
- Enhanced search and filtering.
- Better conversation organisation.

## 👨‍💻 Developer

**Piyush Negi**

- GitHub: [@piyush535](https://github.com/piyush535)
- Project: [SigmaGPT Repository](https://github.com/piyush535/sigmagpt-chatbot-app)

---

⭐ If you find this project interesting, consider giving it a star!
