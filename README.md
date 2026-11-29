# Knowledge Verse

### A universe of knowledge, curated for curious minds.

KnowledgeVerse is a personal digital knowledge library built to collect, organize, discover, and explore valuable learning resources in one place.

It brings together books, articles, videos, websites, research papers, courses, podcasts, and other educational resources through an interactive bookshelf and a structured grid-based browsing experience.

The goal is to create a personal space for continuous learning, intellectual exploration, and knowledge discovery.

---

## Features

### 1. Multiple Browsing Experiences

- **Bookshelf View:** Explore resources through a visually distinctive digital bookshelf with individual book spines.
- **Grid View:** Browse resources through an organized card-based layout.
- **View Preference Persistence:** Remembers the last selected browsing view after refreshing the page.

### 2. Search and Filtering

- Search resources by title, author, category, and notes.
- Filter by multiple topic categories.
- Filter by resource type.
- Combine search, category, and resource-type filters.
- Quickly reset the resource-type selection using All Types.

**Supported resource types:**
- Books
- Articles
- Videos
- Websites
- Research Papers
- Courses
- Podcasts
- Other

### 3. Reading Progress Tracking

- Mark resources as completed.
- Track reading progress.
- Filter resources using reading status.
- Preserve reading progress using browser local storage.

### 4. Resource Details

- Open individual resource details.
- Access external resource links.
- View author, category, and resource information.
- Navigate the library through interactive resource cards and bookshelf spines.

### 5. Administrative Interface

- Manage resources through a dedicated admin interface.
- Add, update, and delete resources.
- Manage topic categories.
- Assign multiple categories to resources.
- Publish or unpublish resources.

### 6. Loading Experience

- Skeleton loading placeholders for bookshelf and grid views.
- Parallel resource and category retrieval.
- Locally installed Lucide icons.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Custom styling |
| Tailwind CSS | Utility-based styling |
| Vanilla JavaScript | Frontend functionality |
| Vite | Development and production build |
| Supabase | Backend and database |
| Supabase JS | Database connectivity |
| Lucide | Interface icons |
| localStorage | Local reading progress and view preference |

---

## Architecture

The application uses a lightweight frontend architecture with a Supabase backend.

### Frontend

- `index.html` — Public library interface.
- `admin.html` — Administrative interface.
- `js/app.js` — Application logic, rendering, search, filtering, and interactions.
- `js/libraryService.js` — Supabase resource and category retrieval.
- `js/supabase.js` — Supabase client initialization.
- `js/data.js` — Seed data and visual resource properties.
- `css/styles.css` — Custom styles.

### Backend

Supabase provides the database, authentication, and row-level security.

The database consists of:

| Table | Responsibility |
|---|---|
| `resources` | Resource information |
| `categories` | Topic categories |
| `resource_categories` | Resource-category relationships |
| `admin_users` | Authorized administrator identification |

### Database relationships

Resources and categories have a many-to-many relationship through `resource_categories`.

This allows one resource to belong to multiple categories and one category to contain multiple resources.

### Security

Row Level Security (RLS) protects database operations.

- Public users can read published resources.
- Public users can read categories.
- Authorized administrators can manage resources and categories.
- Administrator access is checked using the authenticated user's UUID.

---

## Project Structure

```text
Knowledge Library/
│
├── css/
│   └── styles.css
│
├── js/
│   ├── app.js
│   ├── data.js
│   ├── supabase.js
│   └── libraryService.js
│
├── backup/
│   └── curated_digital_library.html
│
├── admin.html
├── index.html
├── .env
├── .gitignore
├── package.json
└── package-lock.json
```

---

## Getting Started

### Prerequisites

- Node.js and npm
- A Supabase project
- Git
- A code editor such as Visual Studio Code

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd "Knowledge Library"
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
```

Use your own Supabase project credentials.

Do not commit `.env` to GitHub.

### 4. Start the development server

```bash
npm run dev
```

Open the local URL provided by Vite, usually:

```text
http://localhost:5173/
```

### 5. Build for production

```bash
npm run build
```

### 6. Preview the production build

```bash
npm run preview
```

---

## Deployment — Cloudflare Pages

KnowledgeVerse is designed to be deployed as a static frontend using Cloudflare Pages, while Supabase continues to provide backend services.

Recommended build configuration:

| Setting | Value |
|---|---|
| Framework preset | Vite |
| Build command | `npm run build` |
| Build output directory | `dist` |
| Production branch | `main` |

Configure the following environment variables in Cloudflare Pages:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
```

Once connected to GitHub, Cloudflare Pages can automatically deploy new production builds when changes are pushed to the production branch.

---

## Current Implementation

The application currently includes:

- Supabase-backed resource retrieval.
- Public published-resource access.
- Category retrieval and filtering.
- Resource-type filtering.
- Combined search and filtering.
- Bookshelf and grid views.
- Persistent browsing-view preference.
- Browser-local reading progress.
- Resource detail interactions.
- Administrative database architecture.
- Skeleton loading UI.
- Parallel data retrieval.

The resource-type filtering feature has passed 24 functional test cases.

---

## Future Improvements

Potential areas for future development include:

- AI-powered semantic resource search.
- Cross-device reading-progress synchronization.
- Advanced resource recommendations.
- User accounts and personalized libraries.
- Improved resource metadata and cover management.
- Performance monitoring and optimization.
- Additional analytics for library usage.

These are future possibilities, not claims about currently implemented features.

---

## Project Vision

KnowledgeVerse is built around a simple idea:

**Knowledge becomes more valuable when it is collected, organized, explored, and revisited.**

Rather than letting interesting resources disappear into browser bookmarks and scattered links, KnowledgeVerse provides a dedicated place to preserve and explore them.

A universe of knowledge, curated for curious minds.

---

## License

Choose and add an appropriate open-source license before publishing the repository.
