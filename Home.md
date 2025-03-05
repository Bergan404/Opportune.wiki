## Overview
Opportune is a full-stack job tracking web application designed to streamline the job application process. It includes a Google Chrome extension that allows users to save job listings from LinkedIn with a single click. The web application provides a centralized dashboard to track applications, store job details, and manage job-related tasks. Built with React (Next.js) for the frontend, Node.js (Express) or Django for the backend, and PostgreSQL for the database, Opportune is hosted on Google Cloud and secured with SSL encryption.

## Tech Stack
- **Frontend:** React (Next.js) + TailwindCSS
- **Backend:** Node.js (Express) or Django (Django REST Framework)
- **Database:** PostgreSQL
- **Chrome Extension:** JavaScript (Manifest V3)
- **Hosting:** Google Cloud (Compute Engine, Nginx, Certbot SSL)

## Google Chrome Extension
- Detects when the user is on a LinkedIn job listing page
- Extracts **job title, company, location, and job link**
- Sends the data to Opportune via API
- Saves job instantly in the user’s account

## Deployment Guide

### **Backend (Node.js/Express or Django)**

1. **Clone Repo:** `git clone https://github.com/yourusername/opportune-backend.git`
2. **Install Dependencies:** `npm install` / `pip install -r requirements.txt`
3. **Set Up Database:** Create PostgreSQL DB and update `.env` file
4. **Start Server:** `npm start` / `gunicorn --bind 0.0.0.0:8000 backend.wsgi`
5. **Deploy on Google Cloud**

### **Frontend (Next.js)**

1. **Clone Repo:** `git clone https://github.com/yourusername/opportune-frontend.git`
2. **Install Dependencies:** `npm install`
3. **Build Project:** `npm run build`
4. **Start Server:** `npm start`
5. **Deploy on Google Cloud using Nginx**

### **Chrome Extension**
1. **Load Unpacked Extension in Chrome**
2. **Test API Calls to Web App**
3. **Publish on Chrome Web Store**

## Roadmap / Future Features

🔹 **Automated Job Status Updates** (Check LinkedIn status changes)

🔹 **AI Resume Analysis** (Suggest job improvements based on uploaded resume)

🔹 **Job Reminder Notifications**

🔹 **Import Jobs from Other Sites (Indeed, Glassdoor, etc.)**

## License

MIT License © 2025 Opportune