# CV Analyzer AI

CV Analyzer AI is a full-stack, AI-powered resume analysis platform designed to help job seekers evaluate and improve their CVs through intelligent feedback and personalized recommendations.

The application integrates Google Gemini AI to analyze resume content, identify areas for improvement, and provide actionable insights that help users strengthen their professional profiles and improve their job readiness.

## Key Features

- AI-powered resume analysis
- Intelligent CV evaluation and feedback
- Personalized improvement recommendations
- Resume content and structure assessment
- User registration and authentication
- JWT-based authentication
- MongoDB database integration

## Technology Stack

| Technology | Purpose |
|------------|---------|
| React | Frontend development |
| TypeScript | Type-safe application development |
| Node.js | Backend runtime environment |
| Google Gemini AI | AI-powered resume analysis |
| MongoDB | Database and data storage |
| JWT | User authentication |
| Vercel | Deployment platform |

## System Architecture

The application follows a full-stack architecture that separates the frontend interface, backend services, database operations, and AI integration.

- **Frontend:** Provides the user interface for authentication, resume submission, and analysis results.
- **Backend:** Handles application logic, API requests, authentication, and database operations.
- **AI Integration:** Uses Google Gemini AI to evaluate resumes and generate intelligent feedback.
- **Database:** Uses MongoDB to manage application data.
- **Authentication:** Uses JSON Web Tokens (JWT) to manage user authentication.

## Getting Started

### Prerequisites

Before running the application, ensure you have:

- Node.js
- npm
- MongoDB database
- Google Gemini API key

### Installation

Clone the repository:

```bash
git clone https://github.com/AbdimajidDooyow/cv-analyzer-ai.git
cd cv-analyzer-ai
```

Install the project dependencies:

```bash
npm install
```

### Environment Configuration

Create a `.env.local` file in the project root and configure the following environment variables:

```env
GEMINI_API_KEY=your_gemini_api_key
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
MONGO_DB_NAME=your_database_name
```

Keep your environment variables private and never commit sensitive credentials to version control.

### Run Locally

Start the development server:

```bash
npm run dev
```

Open the local development URL displayed in the terminal.

## Use Cases

- Resume evaluation and improvement
- Career development and preparation
- Graduate and student job readiness
- Professional profile improvement
- AI-assisted career guidance

## Future Enhancements

- Applicant Tracking System (ATS) compatibility analysis
- Job description matching
- Resume scoring and benchmarking
- AI-powered cover letter generation
- Resume templates and editing tools
- Multilingual resume analysis

## Author

**Abdimajid Dooyow**

[GitHub Profile](https://github.com/AbdimajidDooyow)

---

If you find this project useful, consider giving it a star on GitHub.
