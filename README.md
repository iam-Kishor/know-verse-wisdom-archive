# 🌌 Knowledge Verse

### *A universe of knowledge, curated for curious minds.*

**KnowledgeVerse** is a personal digital knowledge library built to collect, organize, discover, and explore valuable learning resources in one place.

It brings together books, articles, videos, websites, research papers, courses, podcasts, and other educational resources through an interactive bookshelf and a structured grid-based browsing experience.

The goal is to create a dedicated personal space for continuous learning, intellectual exploration, and knowledge discovery. ✨

---

## ✨ Features

### 1. 📚 Multiple Browsing Experiences
- **Bookshelf View:** Explore resources through a visually distinctive digital bookshelf with individual book spines.
- **Grid View:** Browse resources through an organized, card-based layout.
- **View Preference Persistence:** Automatically remembers your last selected browsing view after refreshing the page.

### 2. 🔍 Search & Filtering
- Search resources across titles, authors, categories, and notes.
- Filter by multiple topic categories simultaneously.
- Filter by specific resource types.
- Combine search queries, categories, and resource-type filters seamlessly.
- Quickly reset the resource-type selection using **All Types**.

**Supported Resource Types:**
- 📖 Books
- 📰 Articles
- 🎥 Videos
- 🌐 Websites
- 📄 Research Papers
- 🎓 Courses
- 🎙️ Podcasts
- 🗂️ Other

### 3. ✅ Reading Progress Tracking
- Mark resources as completed.
- Track overall reading progress at a glance.
- Filter resources by reading status.
- Preserve reading progress locally using browser storage.

### 4. 🔎 Resource Details
- Open individual resource detail views.
- Access direct external resource links.
- View author, category, and resource metadata.
- Navigate the library smoothly through interactive resource cards and bookshelf spines.

### 5. 🛠️ Administrative Interface
- Manage library items through a dedicated admin interface.
- Add, update, and delete resources.
- Create and organize topic categories.
- Assign multiple categories to any resource.
- Toggle resource visibility between published and unpublished states.

### 6. ⚡ Smooth Loading Experience
- Skeleton loading placeholders for both bookshelf and grid views.
- Parallel resource and category data retrieval.
- Locally installed Lucide icons for crisp, fast-loading UI elements.

---

## 🧰 Technology Stack

| Technology | Purpose |
| :--- | :--- |
| **HTML5** | Semantic page structure |
| **CSS3** | Custom styling and shelf aesthetics |
| **Tailwind CSS** | Utility-first layout and responsive styling |
| **Vanilla JavaScript** | Frontend application logic and interactivity |
| **Vite** | Fast development server and production bundling |
| **Supabase** | Backend database, authentication, and security |
| **Supabase JS** | Client-side database connectivity |
| **Lucide** | Clean interface iconography |
| **localStorage** | Local reading progress and view preference persistence |

---

## 🏗️ Architecture

The application pairs a lightweight, modular frontend with a secure Supabase backend.

### 🖥️ Frontend
- `index.html` — Public library interface.
- `admin.html` — Administrative management interface.
- `js/app.js` — Core application logic, rendering, search, filtering, and UI interactions.
- `js/libraryService.js` — Supabase resource and category data retrieval.
- `js/supabase.js` — Supabase client initialization.
- `js/data.js` — Seed data and visual resource properties.
- `css/styles.css` — Custom styling rules.

### 🗄️ Backend
**Supabase** powers the PostgreSQL database, user authentication, and row-level security policies.

### 🔒 Security
**Row Level Security (RLS)** protects all database operations:
- Public visitors can read published resources.
- Public visitors can read topic categories.
- Authorized administrators can create, edit, and delete resources and categories.
- Administrator permissions are verified against the authenticated user's UUID.

---

## 🚀 Getting Started

### 📋 Prerequisites
- **Node.js** and **npm**
- A **Supabase** project
- **Git**
- A code editor such as **Visual Studio Code**

### 1. Clone the Repository
```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd "Knowledge Library"
