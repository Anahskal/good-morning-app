# Good Morning App

A simple React + Node.js + PostgreSQL project that lets users submit their **name**, **phone number**, and **email**, and displays a personalized "Good Morning" message.

---

## Features

- React frontend with a clean card UI
- Node.js + Express backend API
- PostgreSQL database to store user submissions
- Responsive and modern design
- Loading and success messages for user feedback

---

## Project Structure

```
good-morning-app/
├─ backend/
│ ├─ index.js
│ ├─ package.json
│ ├─ package-lock.json
│ ├─ .env 
│ └─ db.sql 
├─ frontend/
│ ├─ src/
│ │ ├─ App.jsx
│ │ ├─ App.css
│ │ ├─ main.jsx
│ │ ├─ index.css
│ │ └─ assets/
│ │ └─ react.svg
│ ├─ public/
│ │ └─ vite.svg
│ ├─ package.json
│ ├─ package-lock.json
│ ├─ vite.config.js
│ └─ README.md
├─ .gitignore

```

## Setup Instructions

1. **Clone the repo**

```
git clone https://github.com/<your-username>/good-morning-app.git
cd good-morning-app
```
2. **Backend setup**

```
cd backend
npm install
```

3. **Create a .env file with:**

```
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_HOST=localhost
DB_PORT=5432
DB_NAME=goodmorning_db
PORT=5000
```
(Optional) Run db.sql to create the users table in PostgreSQL.
```
psql -U <your_db_user> -d goodmorning_db -f db.sql
```
4. **Frontend setup**
```
cd ../frontend
npm install
npm run dev
```
5. **Open your browser at http://localhost:5173 (or the port Vite outputs)**

6. **Usage**
   
   * Enter your Name, Phone, and Email in the form

   * Click Submit

   * See a personalized “Good Morning” message
