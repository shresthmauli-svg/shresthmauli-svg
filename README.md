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

### 4. [Digital Twin Dashboard – Steel Strip Inspection](https://github.com/shresthmauli-svg/digital-twin-steel-strip-inspection)
An interactive **Steel Mill Shape & Flatness Analyzer Dashboard** built with Python, Streamlit, Plotly, NumPy, and Pandas.
- **Core Capabilities:** Deterministic Coil ID (`SHA-256`) synthetic surface waveform simulation across an `80 × 100` mesh, synchronized 3D surface (`go.Surface`) and 2D contour (`go.Heatmap`) visualization, interactive transverse and longitudinal cross-section slicing, vectorized strip flatness index (`I-Units`) calculation, threshold-based anomaly alerting (`Peak Height Rz`, `Mean μ`, `Std Dev σ`, `Max Strain`), and CSV elevation export (`coil_defect_map.csv`).

### 5. [Industrial Surface Anomaly Detector](https://github.com/shresthmauli-svg/industrial-surface-anomaly-detector)
A machine learning and computer vision inspection dashboard built with **Python, TensorFlow/Keras, OpenCV, and Streamlit** on the MVTec AD Hazelnut surface benchmark.
- **Core Capabilities:** MobileNetV2 transfer-learning binary anomaly classifier (`anomaly_detector_improved.h5`) with dynamic sensitivity threshold & 5-tier severity scoring, `Conv_1` Grad-CAM visual attention heatmaps, and lightweight U-Net pixel-level defect segmentation (`unet_segmenter.h5`) with contour localization.

---

## Technical Skills

- **Languages:** JavaScript (ES6+), Python, SQL
- **Backend Development:** Node.js, Express, REST API Design, JWT Authentication, Role-Based Access Control (RBAC), Request Validation (Zod, express-validator), Offline Synchronization & Idempotency
- **Frontend & Visualization:** React, Vite, Tailwind CSS, React Router, HTML/CSS, Streamlit, Plotly, Matplotlib
- **Databases & Data Processing:** PostgreSQL (schema migrations, transactions, indexing), SQLite (`better-sqlite3`, relational constraints), NumPy, Pandas
- **AI / ML & Computer Vision:** TensorFlow, Keras (`MobileNetV2` transfer learning, U-Net segmentation), Grad-CAM explainability, OpenCV, scikit-learn; Property Prediction Through Machine Learning & Industrial Steel-Strip Analysis *(Tata Steel Limited internship)*
- **Tools & Testing:** Git, GitHub, GitHub Actions CI, Jest, Supertest, `pg-mem`, Helmet, `express-rate-limit`

---

## Areas of Interest

Software Engineering • Backend Development • Full-Stack Development • Artificial Intelligence & Machine Learning • Practical & Industrial Software Systems

---

## Contact

- **GitHub:** [github.com/shresthmauli-svg](https://github.com/shresthmauli-svg)
