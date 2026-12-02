# DU Exam Tracker

**YOUR EXAMS. YOUR DATES. ALL IN ONE PLACE.**

A full-stack MERN application built for Delhi University students to turn official DU examination datesheets and student admit cards into verified, chronological personalized timetables — with zero student accounts required.

---

## Architecture & Stack

- **Frontend (`client/`)**: React 18, Vite, Tailwind CSS (Retro Neo-Brutalism design), React Router DOM, Axios, Lucide React icons.
- **Backend (`server/`)**: Node.js, Express.js, MongoDB + Mongoose, JWT Admin Auth, Bcrypt, Multer, `pdfjs-dist` (PDF text extraction), `tesseract.js` (OCR for image admit cards), `pdfkit` (personalized timetable PDF export).

## Key Features

### Public Student Flows (No Login / Signup)
1. **Homepage (`/`)**: Hero CTA, instant search bar, admin-managed course category cards, latest uploaded datesheets, recently revised datesheets, and 3-step workflow.
2. **Admit Card Upload (`/upload`)**: Drag-and-drop & file picker for PDF, JPG, JPEG, PNG with type/size validation, real upload progress, and explicit processing states. Temporary files are automatically deleted immediately after extraction.
3. **Admit Card Verification (`/verify`)**: Displays extracted course, semester, session, subject names, and paper codes with inline editing, manual row addition/removal, and confirmation before matching.
4. **Personalized Timetable (`/timetable`)**: Strict paper-code matching against verified published datesheets in MongoDB, chronological sorting, next upcoming exam highlight, conflict detection, separate unmatched papers section (`"Date Not Found – Please Check Official Datesheet."`), print view, and downloadable PDF export.
5. **Datesheet Library (`/datesheets`) & Individual Datesheet (`/datesheets/:id`)**: Searchable/filterable published datesheets with PDF preview, original PDF download, `REVISED` badges, and revision history.
6. **Search (`/search`)**: Search published examination schedules by paper code, subject name, course, semester, and session.

### Admin Dashboard (`/admin/login`, `/admin/*`)
- Protected by JWT + Bcrypt authentication.
- **Dashboard**: Live counts, recent uploads, recent updates, and admin activity log.
- **Upload Datesheet**: Upload official DU PDF -> extract entries -> verify/edit/add rows -> save as Draft or Published (never auto-publishes unverified rows).
- **Manage Datesheets**: Search, filter, paginate, view, edit entries, publish/unpublish, replace PDF with automatic revision numbering & history preservation, and delete.
- **Manage Courses, Subjects & Examination Sessions**: Full CRUD for course categories, uniquely indexed paper codes, and examination sessions.

---

## Setup & Running Locally

### 1. Backend (`server/`)
```bash
cd server
cp .env.example .env
# Edit .env with your MONGODB_URI, JWT_SECRET, ADMIN_EMAIL, ADMIN_PASSWORD
npm install
npm run seed   # Optional: seeds sample DU courses, sessions, and official sample PDFs
npm run dev
```
> Note: In `development` mode, if `ALLOW_IN_MEMORY_FALLBACK=true` and no local MongoDB instance is reachable on `MONGODB_URI`, the server automatically starts `mongodb-memory-server` so you can test locally right away. Set `ALLOW_IN_MEMORY_FALLBACK=false` in production.

### 2. Frontend (`client/`)
```bash
cd client
cp .env.example .env
npm install
npm run dev
```

### 3. Run Backend Integration Tests
```bash
cd server
npm test
```
# duexamtrack
