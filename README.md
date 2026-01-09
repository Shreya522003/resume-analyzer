# Resume Analyzer 🚀

🔗 **Live:** https://resume-analyzer-production-22ad.up.railway.app

A full-stack web application that analyzes resumes and provides ATS (Applicant Tracking System) insights to help candidates improve their job-readiness.

---

## 📌 Features
- Upload resume in PDF format
- ATS score analysis
- Section-wise resume feedback
- Clean and responsive UI
- Real-time resume evaluation

---

## 🛠️ Tech Stack
- React Router
- TypeScript
- Tailwind CSS
- PDF.js
- Vite
- Docker
- Railway (Deployment)

---

## 🚀 Live Deployment
The application is deployed on **Railway** using **Docker**, with GitHub CI/CD integration.

🔗 **Production URL:** https://resume-analyzer-production-22ad.up.railway.app

---

## 🧑‍💻 Getting Started (Run Locally)

Follow these steps to run the project on your local machine.

### 🔹 Prerequisites
- Node.js (v18 or above)
- npm or yarn
- Git

---

## Getting Started

### Installation

Install the dependencies:

```bash
npm install
```

### Development

Start the development server with HMR:

```bash
npm run dev
```


## Building for Production

Create a production build:

```bash
npm run build
```

## Deployment

### Docker Deployment

To build and run using Docker:

```bash
docker build -t my-app .

# Run the container
docker run -p 3000:3000 my-app
```

The containerized application can be deployed to any platform that supports Docker, including:

- AWS ECS
- Google Cloud Run
- Azure Container Apps
- Digital Ocean App Platform
- Fly.io
- Railway

### DIY Deployment

If you're familiar with deploying Node applications, the built-in app server is production-ready.

Make sure to deploy the output of `npm run build`

```
├── package.json
├── package-lock.json (or pnpm-lock.yaml, or bun.lockb)
├── build/
│   ├── client/    # Static assets
│   └── server/    # Server-side code
```

## Styling

This template comes with [Tailwind CSS](https://tailwindcss.com/) already configured for a simple default starting experience. You can use whatever CSS framework you prefer.

---

Built with ❤️ by Shreya Sharma using React Router.

