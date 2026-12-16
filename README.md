# Hi, I'm Shresth Mauli

I am a **B.Tech Computer Science and Engineering** student at **Heritage Institute of Technology, Kolkata** (expected graduation: **April 2028**). I enjoy building reliable backend systems, full-stack web applications, and practical software solutions spanning software engineering, databases, and applied machine learning.

---

## Education

- **B.Tech in Computer Science and Engineering**  
  Heritage Institute of Technology, Kolkata *(Expected Graduation: April 2028)*

---

## Internship Experience

**Tata Steel Limited** — *Process Simulation & Analytics*  
*Jamshedpur | 28 May 2026 – 23 July 2026*
- Worked on **Property Prediction Through Machine Learning** and **industrial steel-strip analysis** within the Process Simulation & Analytics function.

---

## Featured Projects

### 1. [Legal Metrology Compliance API](https://github.com/shresthmauli-svg/legal-metrology-compliance-api)
A Node.js, Express, and PostgreSQL backend API built for Legal Metrology inspection and compliance workflows.
- **Core Capabilities:** JWT authentication and role-based access control (`INSPECTOR`, `OFFICIAL`, `ADMIN`), offline inspection batch synchronization with SHA-256 idempotency and optimistic concurrency control, per-item database transactions, GPS-tagged visit sessions, barcode/normalized product matching, report-data aggregation, and stored-event violation analytics.
- **Engineering Highlights:** Strict Zod request validation, Helmet security headers, login rate limiting, deterministic SQL migrations (`001`–`006`), `43` passing integration tests using Jest/Supertest/`pg-mem`, and GitHub Actions CI.

### 2. [Hostel Management Database](https://github.com/shresthmauli-svg/-hostel-management-database) *(Archived)*
A full-stack hostel student and room allocation management application built with **Node.js, Express, SQLite (`better-sqlite3`), and React**.
- **Database Design & SQL:** Relational schema enforcing `PRAGMA foreign_keys = ON` across `rooms` (room number, capacity/occupancy checks, floor, room type, status, amenities) and `students` (unique student/email identifiers, emergency contact details, status, `roomNumber` foreign key to `rooms(id)` with `ON DELETE SET NULL`), supported by indexed queries (`idx_students_*`, `idx_rooms_*`), dynamic SQL filtering/pagination, and occupancy rate calculations.

### 3. [Splay Tree Visualizer](https://github.com/shresthmauli-svg/splay-tree-project-1) *(Archived)*
A full-stack **Top-Down Splay Tree** and **LRU Cache** visualization tool built with Node.js/Express, React, D3.js, and Tailwind CSS.
- **Attribution & My Contributions:** The core repository, top-down splay tree backend, D3 visualization, and LRU cache demo were authored by **Zyforaa** (`31a4c5e`). My contributions (`82ac880`, `3c92d75`) focus on adding the interactive **Code Implementation** reference panel (`CodeImplementation.jsx`), integrating it into the React UI and styling, and cleaning up documentation.

---

## Upcoming Project *(In Planning)*

### Digital Twin Dashboard – Steel Strip Inspection
- **Focus:** An upcoming portfolio project building on my Tata Steel internship experience in industrial steel-strip analysis.
- **Planned Scope:** Exploring 3D steel-strip visualization, 2D contour analysis, transverse and longitudinal slicing, flatness analysis, and anomaly visualization. *(Planned — repository not yet created.)*

---

## Technical Skills

- **Languages:** JavaScript (ES6+), SQL
- **Backend Development:** Node.js, Express, REST API Design, JWT Authentication, Role-Based Access Control (RBAC), Request Validation (Zod, express-validator), Offline Synchronization & Idempotency
- **Frontend Development:** React, Vite, Tailwind CSS, React Router, HTML/CSS *(via project implementations and team forks)*
- **Databases:** PostgreSQL (schema migrations, transactions, indexing), SQLite (`better-sqlite3`, relational constraints)
- **AI / ML & Analytics:** Property Prediction Through Machine Learning, Industrial Steel-Strip Analysis *(from Tata Steel Limited internship)*
- **Tools & Testing:** Git, GitHub, GitHub Actions CI, Jest, Supertest, `pg-mem`, Helmet, `express-rate-limit`

---

## Areas of Interest

Software Engineering • Backend Development • Full-Stack Development • Artificial Intelligence & Machine Learning • Practical & Industrial Software Systems

---

## Contact

- **GitHub:** [github.com/shresthmauli-svg](https://github.com/shresthmauli-svg)
