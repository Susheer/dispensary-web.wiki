
# 📋 Project Tasks for Clinic Web App (Node.js + Next.js)

This document outlines the full list of GitHub project tasks to build a web-based clinic app using:

- **Backend**: Node.js + Express
- **Frontend**: Next.js + Tailwind CSS + SaaS UI
- **Storage**: JSON files (`prescriptions.json`, `users.json`)

---

## 📦 Backend Setup

1. **Initialize Node.js project for API**
   - Set up `express`, `cors`, `body-parser`
   - Structure folders (`routes`, `controllers`, `data`)

2. **Implement file-based storage helpers**
   - Read/write/append/trim JSON data
   - Utility: auto-trim `prescriptions.json` to max 100 entries

---

## 🔐 Authentication

3. **Create `users.json` and user management utils**
   - Structure: `{ id, name, email, passwordHash }`
   - Store hash using bcrypt
   - Provide functions for creating/validating users

4. **API: `POST /api/users` – Create user (from Android only)**

5. **API: `POST /api/login` – Authenticate and return token (JWT)**

6. **Add auth middleware to protect `/prescriptions` endpoints**

---

## 📄 Prescription Management

7. **Design structure of `prescriptions.json`**
   - Structure: `{ id, patientName, diagnosis, notes, date, createdBy, ... }`

8. **API: `POST /api/prescriptions`**
   - Accept batch upload from app
   - Validate max 100 limit
   - Return error if limit exceeded

9. **API: `GET /api/prescriptions` (auth required)**
   - Return list of prescriptions

10. **API: `DELETE /api/prescriptions/:id`**
   - Optional: allow deletion by ID for freeing up space

---

## 🧪 Testing & Validation

11. **Write JSON schema validators for incoming prescription data**

12. **Add tests for trimming logic (when >100 items)**

13. **Add test data for users and prescriptions**

---

## 🌐 Frontend (Next.js + SaaS + Tailwind CSS)

14. **Set up Next.js app with SaaS UI & Tailwind CSS**

15. **Create login page**

16. **Implement protected routes with JWT**

17. **Create prescription list page (read-only)**

18. **Create prescription detail view (optional)**

---

## 🧹 Admin Utilities

19. **Script or endpoint to reset `prescriptions.json`**

20. **Script to manually add test users to `users.json`**

---

## 🚀 Deployment & Maintenance

21. **Add `.env` for secrets, JWT keys, etc.**

22. **Dockerize backend (optional)**

23. **Set up GitHub Actions for lint/test**

24. **Deploy backend (Railway, Render, or VPS)**

25. **Deploy frontend (Vercel or Netlify)**
