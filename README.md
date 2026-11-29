# Job Portal

A full-stack job portal application built using Next.js, TypeScript, PostgreSQL and Prisma.

## Features

- User registration and login
- Applicant and employer roles
- Browse and search job listings
- Filter jobs by keyword, location, job type and experience
- Employers can post job openings
- Applicants can apply for jobs
- Resume upload functionality
- Track job applications
- Applicant and employer dashboards

## Tech Stack

- **Frontend:** Next.js, React, TypeScript
- **Backend:** Next.js
- **Database:** PostgreSQL
- **ORM:** Prisma
- **Authentication:** Session-based authentication
- **Deployment:** Vercel

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Shreyajadhav09/job-portal.git
cd job-portal
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root.

Add your PostgreSQL connection details:

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE"
DIRECT_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE"
SESSION_SECRET="your-long-random-secret"
```

Replace the placeholders with your actual configuration.

Never upload your `.env` file to GitHub.

### 4. Generate Prisma Client and synchronize the database

```bash
npx prisma generate
npx prisma db push
```

### 5. Run the application

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

## Project Structure

```text
job-portal/
├── prisma/
│   └── schema.prisma
├── scripts/
├── src/
├── uploads/
├── public/
├── .env.example
├── .gitignore
├── next.config.mjs
├── package.json
└── README.md
```

## Deployment

The application can be deployed using Vercel.

A hosted PostgreSQL database and appropriate environment variables must be configured for production deployment.

## Author

Shreya V Jadhav