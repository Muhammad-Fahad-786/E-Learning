# 🚀 MERN Stack E-Learning Platform

A comprehensive online learning platform built with the MERN stack (MongoDB, Express, React, Node.js). This application provides a seamless and interactive educational experience for students, teachers, and administrators.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)



## ✨ Features

The platform is designed with three distinct user roles, each with a tailored set of functionalities.

| Feature                 | Student 🧑‍🎓                                     | Teacher 🧑‍🏫                                         | Admin 👑                                          |
| ----------------------- | ----------------------------------------------- | --------------------------------------------------- | ------------------------------------------------- |
| **Authentication** | ✅ (Login/Register)                             | ✅ (Login/Application)                              | ✅ (Secure Login)                                 |
| **Dashboard** | View purchased courses & progress               | View created courses & student enrollments          | Manage users, courses, and applications           |
| **Course Management** | Browse & purchase courses                       | Create, update, and manage courses & content        | Approve/reject teacher-submitted courses          |
| **Application Process** | Apply for an account                            | Apply for a teacher account                         | Review and approve/reject all applications        |
| **Live Classes** | Join live video sessions                        | Host live video sessions with enrolled students     | N/A                                               |
| **Communication** | In-app messaging with teachers                  | In-app messaging with students                      | Broadcast announcements (Future Scope)            |
| **Payments** | Securely purchase courses via payment gateway   | Receive earnings (Future Scope)                     | View platform-wide transaction history            |

---

## 💻 Tech Stack

This project leverages a modern and powerful stack to deliver a robust and scalable application.

| Category               | Technology / Service                                                                                                   |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **UI/UX Design** | [Figma](https://www.figma.com/file/6b4R8evBkii6mI53IA4vSS/Online-Learning-Platform?type=design&node-id=0-1), Dribbble      |
| **Frontend** | **React (Vite)**, **Tailwind CSS** |
| **Backend** | **Node.js**, **Express.js**, **Mongoose** |
| **Database** | **MongoDB** (Atlas or Local)                                                                                           |
| **Authentication** | **JWT** (JSON Web Tokens)                                                                                              |
| **Video Conferencing** | **ZegoCloud SDK** (or other WebRTC-based service)                                                                        |
| **Payment Gateway** | **PayU** |

---

## 🛠️ Installation & Running Locally

Follow these steps to get the project up and running on your local machine.

### ✅ Prerequisites

-   **Node.js** (v16 or above)
-   **MongoDB** (ensure you have a connection URI)
-   **Git**

---

### 📦 Installation Steps

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/Madrid-2003/Learning_Plat.git](https://github.com/Madrid-2003/Learning_Plat.git)
    cd Learning_Plat
    ```

2.  **Setup Backend:**
    ```bash
    cd server
    npm install
    ```
    Create a `.env` file in the `server` directory and add the following environment variables. Replace the placeholder values with your actual credentials.
    ```env
    # .env
    PORT=4400
    MONGO_URI=your_mongodb_connection_string
    JWT_SECRET=your_super_secret_jwt_key
    CLIENT_URL=http://localhost:5173

    # PayU Payment Gateway Keys
    PAYU_MERCHANT_KEY=your_payu_merchant_key
    PAYU_SALT=your_payu_salt_key
    ```

3.  **Setup Frontend:**
    ```bash
    cd ../client
    npm install
    ```

4.  **Run the Application:**
    -   **Run the Backend Server:** From the `server` directory:
        ```bash
        npm run dev
        ```
    -   **Run the Frontend Client:** From the `client` directory:
        ```bash
        npm run dev
        ```

Your application should now be running!
-   Frontend: `http://localhost:5173`
-   Backend: `http://localhost:4400`

---

## 👥 Authors & Contributors

-   **Project Lead:** [madrid-2003](https://github.com/madrid-2003)
  

Feel free to contribute! Please fork the repository and submit a pull request.
