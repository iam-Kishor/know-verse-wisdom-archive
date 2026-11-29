<div align="center">
  <img src="./assets/favicon.png" alt="Knowledge Verse Emblem" width="88" />
  <br /><br />
  <img src="./assets/logo-banner.png" alt="Knowledge Verse by Kishor" width="380" />
  <h1>🌌 Knowledge Verse</h1>
  <p><em>"Living by design, not by default."</em></p>
  <p><strong>A universe of knowledge, curated for curious minds.</strong></p>
  <p>
    <a href="https://your-site.pages.dev"><strong>🌐 Live Shelf</strong></a> ·
    <a href="#-project-vision"><strong>💡 Project Vision</strong></a> ·
    <a href="#-features"><strong>✨ Features</strong></a> ·
    <a href="#%EF%B8%8F-architecture"><strong>🏗️ Architecture</strong></a> ·
    <a href="#-current-implementation"><strong>📌 Current Status</strong></a> ·
    <a href="#-sample-dataset"><strong>📂 Sample Dataset</strong></a>
  </p>
</div>

---

<div align="center">
  <img src="./assets/shelf-preview.png" alt="Knowledge Verse 2-Row 3D Spine Shelf Preview" width="100%" />
</div>

---

## 📖 Overview

**KnowledgeVerse** is a personal digital knowledge library built to collect, organize, discover, and explore valuable learning resources in one place.

It brings together books, articles, videos, websites, research papers, courses, podcasts, and other educational resources through an interactive 3D-styled bookshelf and a structured grid-based browsing experience.

> **Repository Scope:** This public repository hosts the project vision, architecture documentation, visual previews, and a sanitized sample dataset. The full application source code and private administrative interface are maintained in a separate private repository.

---

## 💡 Project Vision

**KnowledgeVerse** is built around a simple idea:

> **Knowledge becomes more valuable when it is collected, organized, explored, and revisited.**

Rather than letting interesting resources disappear into browser bookmarks and scattered links, KnowledgeVerse provides a dedicated place to preserve, curate, and explore them.

The goal is to create a personal space for continuous learning, intellectual exploration, and knowledge discovery—*a universe of knowledge, curated for curious minds.* 🌟

---

## ✨ Features

### 1. 📚 Multiple Browsing Experiences
- **Bookshelf View:** Explore resources through a visually distinctive 2-row digital bookshelf with custom jewel-tone book spines, lighting bevels, and sequential index badges.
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
- Preserve reading progress locally using browser `localStorage`.

### 4. 🔎 Resource Details & Discovery
- Open individual resource detail views.
- Access direct external resource links.
- View author, category, and resource metadata.
- Navigate the library smoothly through interactive resource cards, bookshelf spines, and a **Spidey-Verse Webbing Randomizer** for serendipitous picks.

### 5. 🛠️ Administrative Interface
- Manage library items through a dedicated admin interface (`admin.html` & `admin-analytics.html`).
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
| **CSS3** | Custom styling and 3D spine shelf aesthetics |
| **Tailwind CSS** | Utility-first layout and responsive dark-mode styling |
| **Vanilla JavaScript** | Frontend application logic, filtering, and animations |
| **Vite** | Fast development server and production bundling |
| **Supabase** | Backend PostgreSQL database, authentication, and Row Level Security |
| **Supabase JS** | Client-side database connectivity |
| **Cloudflare Image Hosting** | High-speed edge delivery for cover artwork and branding |
| **Cloudflare Pages** | Unmetered static hosting with global CDN and automatic SSL |
| **Lucide** | Clean interface iconography |
| **localStorage** | Local reading progress and view preference persistence |

---

## 🏗️ Architecture

The application pairs a lightweight, modular frontend with a secure Supabase backend.

### 🖥️ Frontend Structure
- `index.html` — Public library interface.
- `admin.html` — Administrative management interface.
- `js/app.js` — Core application logic, rendering, search, filtering, and UI interactions.
- `js/libraryService.js` — Supabase resource and category data retrieval.
- `js/supabase.js` — Supabase client initialization.
- `js/data.js` — Seed data and visual resource properties.
- `css/styles.css` — Custom styling rules.

### 🗄️ Backend & Security
**Supabase** powers the PostgreSQL database, user authentication, and **Row Level Security (RLS)** policies:
- Public visitors can read published resources and topic categories.
- Authorized administrators can create, edit, and delete resources and categories.
- Administrator permissions are verified directly against the authenticated user's UUID.

---

## 📌 Current Implementation

The application currently includes:
- ✅ Supabase-backed resource retrieval
- ✅ Public access to published resources
- ✅ Category retrieval and multi-category filtering
- ✅ Resource-type filtering (verified across 24 functional test cases)
- ✅ Combined search and multi-filter querying
- ✅ Interactive Bookshelf and Grid views
- ✅ Persistent browsing-view preference
- ✅ Browser-local reading progress tracking
- ✅ Interactive resource detail views
- ✅ Administrative database architecture
- ✅ Skeleton loading states
- ✅ Parallel data retrieval

---

## 🔮 Future Improvements

Potential areas for future development include:
- 🤖 **AI-Powered Semantic Search:** Natural-language search across resource summaries and notes.
- ☁️ **Cross-Device Sync:** Cloud-synced reading progress across desktop and mobile sessions.
- 🎯 **Smart Recommendations:** Related-read suggestions based on topic clusters and reading history.
- 👤 **User Accounts & Custom Shelves:** Personalized collections for individual readers.
- 🖼️ **Expanded Metadata & Cover Management:** Automated Open Graph metadata and cover extraction.
- 📈 **Performance & Usage Analytics:** Deeper telemetry and shelf engagement insights.

*(These are future possibilities, not claims about currently implemented features.)*

# 🌌 Project Vision — KnowledgeVerse

**KnowledgeVerse** is a personal knowledge library designed to bring valuable learning resources together in one organized, accessible, and visually engaging space.

📚 The idea behind KnowledgeVerse is simple: we come across useful books, articles, research papers, videos, courses, websites, and other learning materials every day. However, these resources often end up scattered across bookmarks, browser tabs, notes, and different platforms.

KnowledgeVerse aims to solve this problem by creating a **centralized space to collect, organize, discover, and revisit knowledge**.

### 🎯 Our Vision

To build a personal digital knowledge space where learning resources are easy to find, explore, organize, and access whenever curiosity strikes.

### 💡 What We Want to Achieve

- 📖 **Centralized Knowledge:** Bring different types of learning resources into one library.
- 🗂️ **Organized Discovery:** Categorize resources so related knowledge can be explored together.
- 🔎 **Easy Exploration:** Find resources through search and filters.
- 🪄 **Engaging Experience:** Make browsing knowledge enjoyable through an interactive bookshelf and grid-based library views.
- 📈 **Learning Progress:** Keep track of reading progress and completed resources.
- 🛠️ **Flexible Management:** Provide an administrative interface to manage library resources and categories.

### 🚀 The Bigger Idea

KnowledgeVerse is more than a place to save links. It is an evolving personal knowledge space — a place where useful information can be collected, connected, revisited, and turned into continuous learning.

**Collect knowledge. Organize ideas. Keep exploring.** 🌱
