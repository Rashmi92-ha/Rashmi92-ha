# Hi there, I'm Rashmi KS 👋

### Angular & Full-Stack Developer | React | TypeScript | JavaScript

💻 Building responsive web applications and reusable UI components
⚛️ Angular | React | Node.js | Express.js
🗄️ MongoDB | MySQL | REST APIs
📍 Bengaluru, Karnataka | Open to Full-Stack Developer / Angular / Frontend /  Opportunities

---

## 👩‍💻 About Me

- 2+ years of professional experience developing enterprise frontend applications using Angular and TypeScript.
- Experienced in reusable components, Reactive Forms, RxJS, REST API integration, and performance optimization.
- Building full-stack applications using React, Node.js, Express.js, and MongoDB.
- Hands-on experience with JWT authentication, refresh-token rotation, and role-based authorization.
- Interested in scalable applications and AI-powered integrations.

---

## 🛠️ Technical Skills

**Frontend:** Angular, React.js, TypeScript, JavaScript, RxJS, React Hooks, Context API, React Router, HTML5, CSS3, SCSS, Tailwind CSS.

**Backend:** Node.js, Express.js, REST APIs, JWT, Refresh Tokens, Role-Based Authorization, Winston.

**Databases:** MongoDB, MongoDB Atlas, Mongoose, MySQL, SQL.

**Programming:** Java, OOP, Collections, File I/O.

**Tools:** Git, GitHub, Postman, Swagger, Vercel, Netlify, Render, Docker.

**AI & RAG:** Google Gemini API, OpenAI API, Hugging Face Transformers, Qdrant, Retrieval-Augmented Generation.

---

## 🧭 Skill Map

```mermaid
graph TD
    A["Rashmi KS"] --> B["Frontend Development"]
    A --> C["Backend Development"]
    A --> D["Databases"]
    A --> E["Programming"]
    A --> F["Tools & AI"]

    B --> B1["Angular"]
    B --> B2["React"]
    B --> B3["TypeScript / JavaScript"]
    B --> B4["RxJS / Tailwind CSS"]

    C --> C1["Node.js"]
    C --> C2["Express.js"]
    C --> C3["REST APIs / JWT"]

    D --> D1["MongoDB"]
    D --> D2["MySQL"]

    E --> E1["Java"]
    E --> E2["OOP / Collections"]

    F --> F1["Git / GitHub"]
    F --> F2["Postman / Swagger"]
    F --> F3["Gemini / OpenAI / Qdrant"]
```

---

## 🚀 Featured Projects

### 1. DevTrack – Developer Portfolio & Productivity Platform

A full-stack developer platform combining a personal portfolio, project management, coding progress tracking, GitHub integration, and an admin dashboard.

**Key Features**

- JWT authentication with refresh-token rotation and secure logout.
- Role-based authorization and admin user management.
- Admin analytics dashboard.
- Coding tracker and project management.
- GitHub profile and repository integration.
- Swagger API documentation.
- Health checks and structured logging using Winston.
- Backend automated testing with Jest, Supertest, and MongoDB Memory Server.
- React route-based lazy loading and code splitting.

**Architecture**

```mermaid
flowchart TD
    A["React Frontend"] --> B["Express REST API"]
    B --> C["JWT Authentication"]
    B --> D["MongoDB Atlas"]
    A --> E["GitHub REST API"]
    B --> F["Admin Analytics & User Management"]
    B --> G["Winston Logging / Health Checks"]
```

**Tech Stack:** React, Tailwind CSS, Node.js, Express.js, MongoDB, Mongoose, JWT, Jest, Supertest.

**Links**

- 🌐 [Live Application](https://devtra.netlify.app)
- ⚙️ [Backend API](https://devtrack-api-h5dj.onrender.com)
- 📁 [GitHub Repository](https://github.com/Rashmi92-ha/devtrack-portfolio)

---

### 2. AI-Powered Document Q&A Chatbot

A document question-answering application using Retrieval-Augmented Generation (RAG) to retrieve relevant information from uploaded documents and generate contextual responses.

**Key Features**

- PDF and text document uploads.
- Text chunking and embedding generation.
- Semantic search using Qdrant.
- AI-generated answers using the OpenAI API.
- Hugging Face sentence-transformer embeddings.

**Architecture**

```mermaid
flowchart TD
    A["User Uploads PDF / Text"] --> B["Node.js / Express Backend"]
    B --> C["Text Extraction & Chunking"]
    C --> D["Hugging Face Embeddings"]
    D --> E["Qdrant Vector Database"]
    F["User Question"] --> G["Question Embedding"]
    G --> E
    E --> H["Relevant Context Retrieval"]
    H --> I["OpenAI API"]
    I --> J["Generated Answer"]
    J --> K["React Frontend"]
```

**Tech Stack:** React, Tailwind CSS, Node.js, Express.js, Hugging Face Transformers, Qdrant, OpenAI API.

---

### 3. MERN E-Commerce Application

A full-stack e-commerce application with separate frontend and backend applications.

**Key Features**

- JWT-based authentication and protected routes.
- Role-based authorization for users and administrators.
- Product listing, details, and category filtering.
- Shopping cart and order management.
- Admin product creation, updating, and deletion.
- Backend validation, centralized error handling, and Winston logging.

**Architecture**

```mermaid
flowchart TD
    A["React + Tailwind CSS"] --> B["Axios"]
    B --> C["Express REST API"]
    C --> D["JWT Authentication"]
    C --> E["MongoDB Atlas"]
    C --> F["Product & Order Management"]
    C --> G["Admin Authorization"]
```

**Tech Stack:** React, Tailwind CSS, Node.js, Express.js, MongoDB, Mongoose, JWT, Axios.

**Links**

- 🌐 [Live Frontend](https://sage-sopapillas-800d64.netlify.app)
- ⚙️ [Backend API](https://ecommerce-backend-5m0j.onrender.com)

---

### 4. Employee Management System – Full-Stack Application with AI

An employee management platform featuring employee and department management, invoice summaries, authentication, and AI-powered dashboard explanations.

**Key Features**

- JWT authentication, Angular route guards, and HTTP interceptors.
- Employee and department management.
- Invoice management and dashboard summaries.
- Gemini API integration with rule-based fallback insights.
- Tenant-scoped backend data access.

**Architecture**

```mermaid
flowchart TD
    A["Angular Frontend"] --> B["Node.js / Express API"]
    B --> C["JWT Authentication"]
    B --> D["MongoDB Atlas"]
    B --> E["Gemini API"]
    E --> F["AI Dashboard Explanations"]
    F --> A
```

**Tech Stack:** Angular, TypeScript, Node.js, Express.js, MongoDB, Gemini API.

**Links**

- 🌐 [Live Application](https://mini-project-iota-rosy.vercel.app)
- 📁 [Frontend Repository](https://github.com/Rashmi92-ha/mini-project)
- 📁 [Backend Repository](https://github.com/Rashmi92-ha/mini-project-backend)

---

### 5. Smart Expense Tracker

A responsive React expense dashboard with category-based expense summaries and interactive expense management.

**Key Concepts:** React components, props, state, and event handling.

🌐 [Live Application](https://silver-cannoli-c16a95.netlify.app)

---

### 6. Personal Productivity Dashboard

A JavaScript application for managing user profiles and tasks, organized using ES modules.

**Architecture**

```mermaid
flowchart TD
    A["main.js"] --> B["storage.js"]
    A --> C["profile.js"]
    A --> D["tasks.js"]
    A --> E["jsonIO.js"]
    A --> F["ui.js"]
    B --> G["localStorage / sessionStorage"]
```

**Key Concepts:** ES modules, browser storage, JSON import/export, and DOM manipulation.

---

### 7. Student Management System – Java

A console-based student management application using Object-Oriented Programming principles.

**Architecture**

```mermaid
flowchart TD
    A["Main - CLI Menu"] --> B["StudentManager"]
    B --> C["Student"]
    B --> D["File I/O"]
    D --> E["students.txt"]
```

**Key Concepts:** Java, OOP, ArrayList, Collections Framework, and File I/O.

📁 [GitHub Repository](https://github.com/Rashmi92-ha/StudentManagementSystem)

---

### 8. Library Management Database – MySQL

A relational database project for managing books, users, and borrowing transactions.

**Architecture**

```mermaid
flowchart TD
    A["Users"] --> C["Transactions"]
    B["Books"] --> C
    D["issue_book / return_book"] --> C
    D --> B
```

**Key Concepts:** SQL, foreign keys, constraints, stored procedures, transactions, views, and overdue tracking.

📁 [GitHub Repository](https://github.com/Rashmi92-ha/library-management-db)

---

## 📚 Continuous Learning

- Strengthening React and advanced frontend development concepts.
- Improving Node.js and Express.js backend development.
- Practising Java, OOP, SQL, and problem-solving.
- Exploring application architecture, testing, and performance optimization.

---

## 📊 GitHub Analytics

<p align="center">
  <img
    src="https://github-stats-extended.vercel.app/api?username=Rashmi92-ha&show_icons=true&theme=tokyonight"
    alt="GitHub Stats"
  />
</p>

<p align="center">
  <img
    src="https://github-stats-extended.vercel.app/api/top-langs/?username=Rashmi92-ha&layout=compact&theme=tokyonight"
    alt="Top Languages"
  />
</p>

---

## 🤝 Connect With Me

- 💼 [LinkedIn](https://www.linkedin.com/in/rashmiks-dev/)
- 💻 [GitHub](https://github.com/Rashmi92-ha)

⭐ Thanks for visiting my profile! Feel free to explore my projects and connect with me.
