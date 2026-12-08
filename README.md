# ADYPU Smart Admission Portal

A complete, premium university admission portal for **Ajeenkya D Y Patil University (ADYPU), Pune, Maharashtra** — delivered as a **single self-contained HTML application** with a working admissions database, multi-step application form, student portal, staff console (admin panel), AI admission assistant and a 3D animated campus hero.

**File:** `ADYPU-Smart-Admission-Portal.html` — open it in any modern browser. No build step, no install, no server required.

---

## 1. How to run

| Option | Steps |
|---|---|
| **Simplest** | Double-click `ADYPU-Smart-Admission-Portal.html`. It opens in Chrome / Edge / Firefox / Safari. |
| **Recommended (best storage behaviour)** | Serve it locally: `python3 -m http.server 8000` in this folder, then open `http://localhost:8000/ADYPU-Smart-Admission-Portal.html`. |
| **Publishing** | Upload the single file to any static host (GitHub Pages, Netlify, university web server). Nothing else to deploy. |

> The page loads **Fraunces + Manrope fonts** and **Three.js** from a CDN. Without internet the portal still works fully — fonts fall back to system serif/sans and the 3D hero falls back to a built-in animated canvas skyline.

### Admin Login (Staff Console)
1. Scroll to the footer of any page → click the discreet **Staff** lock button (bottom-right of the footer), or open `#/admin`. All admin routes are protected — visiting them while logged out redirects to the login page.
2. **Initial demo credentials for this mini-project:**

   | Username | Password |
   |---|---|
   | `aaa` | `aaa` |

3. The password is **never stored in plaintext**: the seeded account is stored salted + SHA-256-hashed, and the plaintext appears nowhere in the source code. Sessions are tab-scoped and expire after 8 hours. After login you are redirected to the Admin Dashboard.
4. **Change the initial password immediately** via *My Profile → Change password* (new passwords require 8+ characters with letters and numbers). Once changed, `aaa/aaa` no longer works.
5. A **Logout** button sits at the bottom of the console sidebar.

---

## 2. What is implemented (requirement → feature map)

| Requirement | Where it lives |
|---|---|
| Premium design (navy / royal blue / gold / white / grey), glassmorphism, animations, responsive | Design system at the top of the file; dark **and** light mode via the moon/sun toggle |
| 3D hero | Three.js scene (wireframe campus skyline + gold particles + mouse parallax) with automatic 2D canvas fallback |
| Home page | `#/` — hero, counters, announcements, six school cards, Why-ADYPU, facilities, placement highlights, demo-labelled testimonials, FAQ, CTA band |
| About page | `#/about` — overview, vision & mission, infrastructure, academic excellence, facilities, student development, research & innovation |
| 6 school pages | `#/school/management · design · engineering · law · liberal-arts · hotel-management` — intro, indicative programmes, eligibility, duration, admission process, documents, Apply button, enquiry form |
| Course search + filters | `#/schools` — text search and UG/PG/Doctoral level filters across all programmes |
| 5-step admission form | `#/admissions` — Personal → Academic → Course → Documents → Review; per-step validation, draft auto-save & resume, file type/size validation (JPG/PNG/PDF ≤ 5 MB), unique Application ID (`ADYPU26-XXXXXX`), downloadable HTML receipt |
| Application tracking | `#/track` — Application ID + email/mobile verification, full status timeline |
| Student login | `#/student` — register/login, auto-links applications submitted with the same email, manual Application-ID linking, status timelines, receipts |
| AI admission assistant | Floating button on **every** page — answers only from verified information (admissions, documents, contacts, hostel, scholarships, tracking, location, timings), quick-question chips, honest fallback that hands over the official contacts instead of guessing |
| Placements page | `#/placements` — demo-labelled statistics dashboard, career-development stages, internships, recruitment process, sector categories + reserved logo wall (no invented recruiters) |
| Campus life & hostel | `#/campus` — infrastructure, facilities grid, hostel info (hostel email click-to-mail), transportation, student activities, image gallery |
| Scholarships | `#/scholarships` — framework categories, procedure, documents, enquiry form; policies marked “to be verified” |
| Contact & location | `#/contact` — verified address, embedded Google Map, click-to-call department numbers, click-to-email, office timings, enquiry form |
| Admin panel | `#/admin` — secure login (`aaa`/`aaa` seeded, hashed, changeable, logout provided) · dashboard with 7 counters (total, today, new, pending, approved, rejected) + **analytics** (7-day trend chart, status donut, department bars) · Student Applications table (ID, name, email, mobile, department, course, date, status) with **View / Approve / Reject / Mark as Pending / Download Documents / Download Application PDF / Delete (with confirmation)** · complete student profile popup (personal, academic, course, contact, documents with secure viewing + zoom) · filters (name, Application ID, mobile, department, course, status, date range) · enquiry management, announcements + “Admission Open” ribbon control, content manager, site settings, staff accounts, CSV export, profile |
| Live updates | While the admin is logged in, the database is polled every 15 s: new submissions raise an instant “New application …” notification, bump the counters and refresh the open view (polling-based; swap to WebSockets on the backend for production) |
| Extras | Notification bell, WhatsApp-ready config (hidden until a verified number is set), email-notification hooks, SEO meta + JSON-LD, accessibility (skip link, ARIA, focus rings, reduced-motion), loading animation, global error handling, dark/light mode |

---

## 3. Data storage (demo database)

| Data | Store | Key |
|---|---|---|
| Settings, school/placement/scholarship content, announcements, FAQs, testimonials | Browser `localStorage` | `adypu_store` |
| Admission applications | **IndexedDB** `adypu_portal_db` → `applications` store (indexed by ID, email, mobile, school, status, date) — or the configured REST API | — |
| Uploaded documents (photo, marksheets, ID) | **IndexedDB** (`adypu_files`) | `app:<ID>::<field>` |
| Enquiries (contact + scholarship forms) | `localStorage` | `adypu_enquiries` |
| Admin & staff accounts (salted SHA-256) | `localStorage` | `adypu_admin`, `adypu_staff` |
| Student accounts | `localStorage` | `adypu_users` |
| Sessions (admin/student) | `sessionStorage` (tab-scoped) | `adypu_session` |
| Unsubmitted application drafts | `localStorage` + IndexedDB | `adypu_draft`, `draft:*` |

**Applications are never kept in localStorage** and never in temporary frontend state. Every submitted form is written straight into the IndexedDB database (or the REST API when configured) and appears in the admin panel immediately; the dashboard auto-refreshes via **15-second polling** and raises a toast + counter update the moment a new application arrives. Legacy `localStorage` application records are auto-migrated to IndexedDB on first load.

To reset the demo environment: DevTools console → `localStorage.clear(); sessionStorage.clear(); indexedDB.deleteDatabase('adypu_files'); location.reload();`

---

## 4. Demo vs verified information — the honesty policy

The portal **never invents university facts**. Three labelling systems are used and can be toggled (Admin → Site Settings → “Show verify/demo badges”):

- **Verified (from official inputs):** address, Google Maps link, `info@adypu.edu.in` (general + hostel), all six department phone numbers, office and admissions timings, the six schools themselves.
- **`DEMO` badges:** placement statistics, recruiter categories, testimonials, success stories — clearly marked sample content.
- **“To be verified” badges:** programme names, durations, eligibility, scholarship categories, fees (fees are not published at all — visitors are directed to the admissions office).

**WhatsApp:** the button is intentionally hidden until a verified number is entered in Admin → Site Settings. No number is claimed to be WhatsApp-enabled.

---

## 5. Production integration guide (REST API contract)

The single-file build keeps all data access behind small helper functions (`getApps/saveApps`, `getEnquiries/saveEnquiries`, `Auth.*`, `Files.*`, `Notify.*`, `Chat`). To move to a real backend, replace those helpers with `fetch` calls to the endpoints below (the UI code does not need to change).

### Suggested stack
React/Next.js or plain server-rendered pages · Node.js + Express (or Next.js API routes) · MongoDB (Mongoose) or PostgreSQL (Prisma) · JWT or session cookies · bcrypt/argon2 password hashing · Multer + S3/local storage for uploads · Nodemailer for SMTP.

### Endpoints

| Method | Endpoint | Purpose | Request | Response |
|---|---|---|---|---|
| POST | `/api/applications` | Submit application (multipart) | Form fields + files | `{ id, status:"Submitted" }` |
| GET | `/api/applications/:id?contact=` | Track application | — | `{ status, statusHistory[] }` |
| GET | `/api/admin/applications?status=&school=&q=` | List/filter (auth) | — | `Application[]` |
| PATCH | `/api/admin/applications/:id/status` | Update status (auth) | `{ status, note }` | `{ ok }` |
| GET | `/api/admin/applications/export.csv` | CSV export (auth) | — | `text/csv` |
| POST | `/api/enquiries` | Contact/scholarship enquiry | `{ type, name, email, phone, message, school }` | `{ ok }` |
| GET/PATCH/DELETE | `/api/admin/enquiries…` | Enquiry management (auth) | — | — |
| POST | `/api/auth/admin/login` | Staff login | `{ username, password }` | `{ token, role }` |
| GET | `/api/admin/stats` | Dashboard counters + analytics (auth) | — | `{ totals, byDay[], byStatus[], bySchool[] }` |
| POST | `/api/auth/student/register` / `login` | Student auth | `{ name?, email, password }` | `{ token }` |
| GET/POST/DELETE | `/api/admin/announcements…` | Announcements CRUD (auth) | `{ title, body, active }` | — |
| GET/PUT | `/api/admin/settings`, `/api/admin/content/*` | Settings & content (auth) | JSON | — |
| POST | `/notify` (backend-to-backend) | Email notifications | `{ kind, subject, to, message }` | — |
| POST | `/api/chat` | AI chat proxy | `{ message, history[] }` | `{ reply }` |

### Suggested MongoDB schemas

```js
Application: { _id, appId (unique, indexed), fullName, dob, gender, email, mobile,
  address, marks10, marks12, awaiting12, prevQual, passYear, board,
  school, course, academicYear, docs: [{ field, fileName, fileUrl, mime, size }],
  status: enum["Submitted","Under Review","Approved","Rejected"],
  statusHistory: [{ status, note, at, by }], createdAt, updatedAt }

Enquiry:      { _id, type: "contact"|"scholarship", name, email, phone, school, message,
                status: "New"|"Read"|"Resolved", createdAt }

User:         { _id, role: "super"|"staff"|"student", name, email, username?,
                passwordHash (bcrypt), appIds: [], createdAt }

Announcement: { _id, title, body, active, demo?, date }

Settings:     { admissionOpen, admissionOpenText, whatsapp, emailEndpoint, showVerifyBadges }

Content:      { schools: [...], placement: {...}, scholarship: {...}, faqs: [...], campus: {...} }
```

### AI chatbot integration (keys never in frontend)
Set **Admin → Site Settings → REST API base URL** to point all application storage at your server database (GET/POST/PATCH/DELETE on `/api/applications` & `/api/admin/applications`, Authorization header from the login session). Leave it empty to use the local IndexedDB database.

Set **Admin → Site Settings → AI API endpoint** to your backend proxy. The portal sends `POST { message, history[] }` and renders `{ reply }`. Your proxy holds the actual LLM provider key in its environment (e.g. OpenAI/DeepSeek/Zhipu API key) and should be system-prompted with the same verified facts used by the built-in knowledge base, so the assistant keeps the “never invent” behaviour. Until an endpoint is configured, the built-in knowledge-base engine answers locally.

### Email notifications
Set **Admin → Site Settings → Email notification endpoint**. The portal POSTs `{ kind, subject, to, message }` on new applications, status changes and enquiries. Your backend should perform SMTP/provider sending (Nodemailer + SMTP credentials in environment variables).

---

## 6. Security notes

- **Client-side demo auth:** the bundled SHA-256 salted hashing and session handling are appropriate for an offline demo/college project. For production, move all auth to the backend (bcrypt/argon2, HTTP-only cookies, CSRF tokens, rate limiting) — the endpoints above are the contract.
- **Upload validation:** file type (JPG/PNG/PDF) and size (≤ 5 MB) are validated client-side and files are stored separately from application records. Production must re-validate server-side (magic-number check, malware scan, access control on downloads).
- **Personal data:** applicant PII is never rendered on public pages; only staff console views expose it after authentication.
- **No secrets in the file:** there are no API keys and no backdoor accounts. The initial demo credentials (`aaa`/`aaa`) are seeded **only as a salted SHA-256 hash** — the plaintext exists solely in this README, and the password can (and should) be changed after the first login.
- **“Download Application PDF”** produces a genuine, standards-compliant PDF file (built by an in-file PDF writer — no external library), verified to parse correctly.
- **“Download Documents”** streams every uploaded document of an application as individual files with safe names.

---

## 7. Customising

- **Look & feel:** CSS variables at the top of the file (`--navy-800`, `--gold-500`, `--grad-royal`, fonts) — change once, applies everywhere. Dark-mode overrides sit directly below.
- **Content:** Admin → Content Manager edits schools, programmes, placement figures and scholarship framework live. Admin → Announcements publishes updates and controls the “Admission Open” ribbon.
- **Verified contacts:** the `CFG` object near the top of the `<script>` section holds all official phone numbers, email, address and map links in one place.
- **Source parts:** the readable build parts live in `scripts/parts/` (01-head … 12-3d-boot) and are concatenated with `cat` in filename order — edit a part, re-concatenate, done.

---

## 8. Verified university information used in this portal

- **University:** Ajeenkya D Y Patil University (ADYPU)
- **Address:** D Y Patil Knowledge City Road, Via Lohgaon, Airport Road, Charholi Budruk, Pune, Maharashtra 412105, India
- **Maps:** https://www.google.com/maps/place/Ajeenkya+DY+Patil+University/@18.6228667,73.9111481,716m/
- **Email (general + hostel):** info@adypu.edu.in
- **Department contacts:** Management & Design +91-8956487916 · Engineering +91-8956487911, +91-9175067360 · Law +91-9175069861, +91-9028954966 · Liberal Arts +91-9823263300 · Hotel Management +91-7906285013
- **Timings:** University office Mon–Fri 9:30 AM – 5:30 PM IST · Admissions office Mon–Sat 9:30 AM – 6:30 PM IST, Sun 9:30 AM – 5:30 PM IST

*Everything else in the portal is either portal-functionality content (safe by construction) or explicitly labelled demo / to-be-verified.*
