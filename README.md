# Gyan Yatra - Frontend
This repository contains the frontend code for Gyan Yatra, a full-stack MERN (MongoDB, Express, React, Node.js) Quiz Game. Gyan Yatra is an interactive learning platform designed to make education fun and engaging through quizzes.

 # 🚀 Features
User Authentication: Secure user registration, login, and logout functionality.

Interactive Quizzes: Users can take a variety of quizzes on different topics.

Result Tracking: View your quiz results and track your progress.

Leaderboard: A dynamic leaderboard to showcase top performers and foster friendly competition.

User Profiles: Manage and update your user profile information.

Responsive UI: A clean, modern, and responsive user interface built to work on all devices.

Navigation: An intuitive navigation bar for easy access to all features.

Loading Spinners: Provides a smooth user experience by indicating when content is loading.

# 🛠️ Technologies Used
Frontend: React

Build Tool: Vite

Styling: CSS

# ⚙️ Getting Started
Prerequisites
Before you begin, ensure you have the following installed:

Node.js (LTS version recommended)

npm or yarn


# Installation
1. Clone the repository:
git clone https://github.com/Ram-Bhatt08/Gyan_Yatra-Frontend.git <br>
cd Gyan_Yatra-Frontend

2. Install dependencies:
npm install
or
yarn install

3. Run the application:
npm run dev
 or
yarn dev

The application will be running on http://localhost:5173 by default.

# 🔗 Backend
This is the frontend repository. The full functionality of the application requires the corresponding backend.

# Note: You will need to set up the backend and configure the API endpoint in the frontend for the application to work correctly.

# 📂 Project Structure

Gyan_Yatra-Frontend/ <br>
├── public/ <br>
│   └── vite.svg <br>
├── src/ <br>
│   ├── assets/ <br>
│   │   └── react.svg <br>
│   ├── components/ <br>
│   │   ├── Leaderboard/ <br>
│   │   │   └── Leaderboard.jsx <br>
│   │   ├── Login/ <br>
│   │   │   └── Login.jsx <br>
│   │   ├── Navbar/ <br>
│   │   │   └── Navbar.jsx <br>
│   │   └── ... (other components) <br>
│   ├── App.jsx <br>
│   └── main.jsx <br>
├── .eslintrc.cjs <br>
├── index.html <br>
├── package.json <br>
└── vite.config.js <br>


# 🎮 How It Works

User Login – Users log in or register using JWT authentication.

Start Quiz – App fetches a set number of questions from the backend.

Answer & Timer – Users see current question number, remaining questions, and timer.

Submit – On last question, quiz auto-submits and saves the result to the backend.

View Results – Users can view their score and see past quiz attempts.


# Contributing
We welcome contributions! Please follow these steps:

Fork the repository

Create your feature branch (git checkout -b feature/AmazingFeature)

Commit your changes (git commit -m 'Add some AmazingFeature')

Push to the branch (git push origin feature/AmazingFeature)

# Author

Gaurav Prakash
Open a Pull Request




