# 📌 PG / Hostel Issue Reporting System  
A modern web application designed to help hostel/PG residents **report issues**, **track progress**, and allow administrators to manage and resolve problems efficiently.

Built using **React, Redux Toolkit, React Router, and Tailwind CSS**.

---

## 🚀 Features

### 🧑‍💼 Resident Features
- Register & login  
- Report maintenance issues  
- Select category & priority  
- Auto-fills user details (name, room number)  
- Track issue status  

### 🛠 Admin Tools
- Dashboard showing all issues  
- Update issue status (Pending → In Progress → Resolved)  
- Filter issues by status, category, and search  
- Delete issues  
- View detailed issue information  

### 💾 Storage
- Uses **sessionStorage** for:
  - User authentication  
  - Issue storage  
  - Login state  

---

## 🖥️ Tech Stack

| Tech | Use |
|------|------|
| React.js | UI Components |
| Redux Toolkit | Authentication State |
| React Router | Routing |
| Tailwind CSS | Styling |
| Lucide Icons | Icons |
| sessionStorage API | Temporary data storage |

---

## 📸 Screenshots

### 🏠 Home Page
!<img width="1988" height="2176" alt="Home" src="https://github.com/user-attachments/assets/287a9e73-0a23-4ae5-b2d3-f4a7e53239ba" />


---

### 📊 Dashboard
!<img width="1988" height="1594" alt="Dashboard" src="https://github.com/user-attachments/assets/2c9c5051-5e91-4949-84b0-583bcff617aa" />


---

### 📝 Report Issue Form
!<img width="1988" height="1842" alt="Report Issue" src="https://github.com/user-attachments/assets/4f432281-118f-447b-8ce8-8b48608d5d81" />

## 🔐 Authentication Flow

### Register
- Stores user details in `sessionStorage`

### Login  
- Validates credentials  
- Saves login state in Redux + sessionStorage  
- Redirects to Home  

### Protected Routes  
- `AuthLayout` prevents unauthorized access  

---

## 📝 Issue Reporting Flow

1. User fills out issue details  
2. Auto-fills name, room number, timestamp  
3. Saves issue to `sessionStorage`  
4. Dashboard updates automatically  

---

## 📦 Installation & Setup

```bash
# Clone the repository
git clone https://github.com/your-username/pg-issue-reporter.git

# Navigate into project
cd pg-issue-reporter

# Install dependencies
npm install

# Start the project
npm start
