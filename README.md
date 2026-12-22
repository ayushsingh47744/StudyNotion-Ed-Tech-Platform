<div align="center">

# 📚 StudyNotion — AI-Powered EdTech Platform

**A full-stack Learning Management System (LMS) with Gemini-powered learning tools.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20Platform-2563EB?style=for-the-badge&logo=vercel)](https://studynotion-ed-tech-platform-five.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/ayushsingh47744/StudyNotion-Ed-Tech-Platform)

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?logo=googlegemini&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-764ABC?logo=redux&logoColor=white)

</div>

## 🔗 Live Demo

[Explore StudyNotion](https://studynotion-ed-tech-platform-five.vercel.app/) · [Explore AI Tools](https://studynotion-ed-tech-platform-five.vercel.app/ai-tools)

## 📖 Overview

StudyNotion connects instructors and students through a digital learning platform. Instructors create and publish courses, while students discover courses, purchase access, watch lectures, track their progress, take quizzes, and receive personalized learning recommendations.

Beyond a traditional LMS, StudyNotion integrates the Google Gemini API to provide on-demand tutoring, quiz generation, and structured learning roadmaps. Dedicated public AI tools can be accessed without signing in, while course-specific quizzes and activity-based recommendations are available to authenticated students.

## 🤖 AI-Powered Features

| Feature | How it works | Access |
| --- | --- | --- |
| **AI Tutor** | Explains concepts at Beginner, Intermediate, or Advanced learning levels, with examples where helpful. | Public |
| **Quiz Generator from Notes** | Converts pasted notes, articles, or topic summaries into multiple-choice questions with four options, answers, and explanations. | Public |
| **AI Learning Path Generator** | Takes a learning goal and existing skills to create an ordered roadmap, with descriptions and estimated study time. | Public |
| **Lecture-Based AI Quiz** | Generates MCQs from a lecture's title and description, saves the quiz in MongoDB, and reuses it unless regeneration is requested. | Student |
| **Quiz Assessment** | Scores submitted answers on the server, stores attempts, and returns correct answers and explanations for review. | Student |
| **Personalized Recommendations** | Uses completed lectures, course progress, and up to 25 recent quiz attempts to produce prioritized study recommendations. | Student |

### AI workflow

```mermaid
flowchart TD
    A[Student or visitor] --> B[React AI Tools / Course UI]
    B --> C[Express Quiz API]
    C --> D[Quiz Controller]
    D --> E[Gemini Client]
    E --> F[Google Gemini API]
    F --> E
    E --> D
    D <--> G[(MongoDB)]
    D --> B
```

- A shared backend Gemini client (`backend/utils/geminiClient.js`) handles AI requests.
- The quiz controller builds prompts from user input, lecture metadata, or summarized learning activity.
- The tutor returns plain-text explanations; quiz generation, roadmaps, and recommendations request structured JSON.
- Lecture quizzes and submitted quiz attempts are persisted in MongoDB. The public notes-to-quiz tool is stateless and does not write quizzes to the database.
- Gemini is called server-side; the API key belongs in backend environment variables, not frontend code.
- If a student has no recorded learning activity, the recommendations endpoint returns an empty list with a message rather than calling Gemini.

## ✨ Core LMS Features

### Authentication & Authorization

- OTP-based registration and email verification, login, password reset, and change-password workflows.
- JWT authentication, HTTP-only authentication cookies, bcrypt password hashing, and role-based middleware.
- Separate student and instructor experiences.

### Student Experience

- Browse course catalogs, view course details, and enroll in courses.
- Purchase courses through Razorpay and access enrolled course content.
- Watch lectures, mark them complete, track learning progress, and submit ratings and reviews.
- Generate lecture quizzes, receive feedback, and get personalized recommendations.

### Instructor Experience

- Create, edit, publish, and manage courses, including draft status.
- Manage course categories, tags, instructions, learning outcomes, sections, and video lectures.
- Upload course media through Cloudinary and manage instructor-specific courses.

### Payments, Media & Email

- Razorpay order creation and backend HMAC-SHA256 payment signature verification before enrollment.
- MongoDB enrollment and course-progress record creation after verified payment.
- Cloudinary media storage for course thumbnails and lecture uploads.
- Brevo transactional email integration for OTPs, password resets, enrollment/payment confirmations, and contact messages.

## 🏗️ System Architecture

```mermaid
flowchart TD
    U[Students / Instructors / Visitors] --> FE[React + Redux + Tailwind CSS]
    FE <-->|REST APIs| BE[Node.js + Express]
    BE <--> DB[(MongoDB / Mongoose)]
    BE <--> AI[Google Gemini API]
    BE <--> PAY[Razorpay]
    BE <--> CDN[Cloudinary]
    BE <--> MAIL[Brevo]
```

The application follows a modular client-server architecture. The frontend handles user experience and state, while the backend manages business logic, authentication, payment verification, database access, media uploads, email, and AI requests.

## 🛠️ Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite, Redux Toolkit, React Router, Tailwind CSS, Axios |
| UI & utilities | React Hook Form, React Dropzone, Chart.js, Swiper, React Player, React Markdown, React Hot Toast, React Icons |
| Backend | Node.js, Express.js, REST APIs |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt, OTP, role-based middleware |
| Artificial Intelligence | Google Gemini API, prompt engineering, structured JSON generation |
| Media storage | Cloudinary, express-fileupload |
| Payments | Razorpay |
| Email | Brevo, transactional email templates |
| Development | Git, GitHub, Nodemon, npm |

## 📁 Project Structure

```text
StudyNotion-Ed-Tech-Platform/
├── backend/
│   ├── config/                   # MongoDB, Cloudinary, Razorpay
│   ├── controllers/
│   │   ├── Auth.js
│   │   ├── Course.js
│   │   ├── Payments.js
│   │   ├── Quiz.js               # AI tools, quizzes, recommendations
│   │   ├── Profile.js
│   │   └── courseProgress.js
│   ├── mailTemplates/
│   ├── middlewares/auth.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Course.js
│   │   ├── CourseProgress.js
│   │   ├── Quiz.js
│   │   └── QuizAttempt.js
│   ├── routes/Quiz.js            # AI and quiz REST endpoints
│   ├── utils/geminiClient.js     # Shared Gemini integration
│   ├── index.js
│   └── package.json
└── frontend/my-app/
    ├── public/
    ├── src/
    │   ├── assets/
    │   ├── components/
    │   ├── data/
    │   ├── hooks/
    │   ├── pages/
    │   ├── reducer/
    │   ├── services/
    │   ├── slices/
    │   ├── utils/
    │   ├── App.jsx
    │   └── main.jsx
    └── package.json
```

*Selected files shown; additional LMS controllers, models, routes and utilities are included in the repository.*

## 🔌 AI & Quiz REST APIs

The following endpoints are implemented in [`backend/routes/Quiz.js`](backend/routes/Quiz.js) and [`backend/controllers/Quiz.js`](backend/controllers/Quiz.js).

| Method | Endpoint | Request parameters | Access |
| --- | --- | --- | --- |
| POST | `/api/v1/quiz/explain` | `question`, `level` (optional) | Public |
| POST | `/api/v1/quiz/generate-from-text` | `notes`, `numQuestions` (optional) | Public |
| POST | `/api/v1/quiz/generate-learning-path` | `goal`, `knownSkills` (optional) | Public |
| POST | `/api/v1/quiz/generate` | `subSectionId`, `courseId`, `numQuestions`, `regenerate` (last two optional) | Student |
| POST | `/api/v1/quiz/submit` | `quizId`, `subSectionId`, `courseId`, `answers` | Student |
| GET | `/api/v1/quiz/recommendations` | `courseId` (optional query parameter) | Student |

For example, a public AI tutor request:

```json
{
  "question": "What is a REST API?",
  "level": "Beginner"
}
```

A successful response contains `success`, `message`, and `data.answer`. Student endpoints use the existing `auth` and `isStudent` middleware.

Other API namespaces: `/api/v1/auth`, `/api/v1/profile`, `/api/v1/course`, `/api/v1/payment`, `/api/v1/reach`.

## 🔄 Core User Flows

**Student:** Register → Verify OTP → Login → Browse & Purchase Course → Verify Payment → Watch Lectures → Track Progress → Take AI Quiz → Review Performance → Get Recommendations.

**Instructor:** Login → Create Course → Upload Media → Add Sections and Lectures → Publish → Manage Courses.

**Public AI Tools:** Open AI Tools → Select Tutor, Quiz Generator, or Learning Path → Enter Input → Get AI-generated output.

## ⚙️ Getting Started

### Prerequisites

- Node.js and npm
- MongoDB connection
- Gemini, Cloudinary, Razorpay, and Brevo credentials for their respective integrations

### 1. Clone the repository

```bash
git clone https://github.com/ayushsingh47744/StudyNotion-Ed-Tech-Platform.git
cd StudyNotion-Ed-Tech-Platform
```

### 2. Set up the backend

```bash
cd backend
npm install
```

Create `backend/.env` with your own values:

```dotenv
PORT=4000
MONGODB_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
FOLDER_NAME=your_cloudinary_folder
RAZORPAY_KEY=your_razorpay_key
RAZORPAY_SECRET=your_razorpay_secret
BREVO_API_KEY=your_brevo_api_key
GEMINI_API_KEY=your_gemini_api_key
# Optional: GEMINI_MODEL=your_supported_gemini_model
```

```bash
npm run dev
```

The backend runs on `http://localhost:4000` with the example port above.

### 3. Set up the frontend

Open a new terminal from the repository root:

```bash
cd frontend/my-app
npm install
npm run dev
```

Open the local URL shown by Vite. Ensure the frontend's API configuration points to your running backend.

### Development Scripts

| Directory | Command | Purpose |
| --- | --- | --- |
| `backend` | `npm start` | Run Node.js server |
| `backend` | `npm run dev` | Run development server with Nodemon |
| `frontend/my-app` | `npm run dev` | Start Vite development server |
| `frontend/my-app` | `npm run build` | Create production build |
| `frontend/my-app` | `npm run preview` | Preview production build |
| `frontend/my-app` | `npm start` | Run frontend and backend together using concurrently |

## 🔒 Security & Reliability

- Passwords are hashed with bcrypt; authentication uses JWT and role-based middleware.
- Payment signatures are verified on the backend prior to enrollment.
- External service credentials should be managed through environment variables; never commit `.env` files or API keys.
- Cached lecture quizzes reduce repeated AI requests. Backend controllers handle missing required inputs and AI service errors.
- AI responses may contain inaccuracies and should be treated as learning assistance, not guaranteed ground truth.
- Public AI endpoints would benefit from rate limiting and abuse prevention before unrestricted production use.

## 🎯 What I Learned

- Building a modular MERN application with REST APIs and role-based authentication.
- Modeling related data in MongoDB and maintaining student progress and quiz attempts.
- Integrating payment verification, cloud media uploads, and transactional email.
- Integrating generative AI using backend prompts, structured outputs, quiz caching, and activity-aware recommendations.
- Managing frontend state with Redux Toolkit and connecting frontend features to backend services.

## 🚀 Future Improvements

- AI response validation, stronger API rate limiting, and improved production monitoring.
- Automated tests and comprehensive API documentation.
- Live classes, discussion forums, certificates, notifications, and enhanced instructor analytics.
- Improved course search and advanced learning recommendations.

## 👨‍💻 Author

**Ayush Singh** — [GitHub Profile](https://github.com/ayushsingh47744)

This project is intended for educational and portfolio purposes. If you find it useful, consider starring the repository. ⭐
