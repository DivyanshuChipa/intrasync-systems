# 🏫 IntraSchool: Offline Smart Campus & Teacher Verification System

## 1. Executive Summary & Problem Statement
In many government and semi-government rural/semi-urban schools, teacher absenteeism and proxy attendance are chronic issues. Conventional biometric machines fail because:
- Teachers punch attendance in the morning and leave premises shortly after.
- Fingerprint scanners suffer from proxy spoofing, hardware failures, or lack of power/internet.
- Rural schools frequently lack stable external internet connections.

**IntraSchool** solves this by turning the existing **IntraChat LAN Architecture** into a tamper-proof, local-network-only **Teacher Tracking, Attendance Surveillance, and Campus Management System** that works 100% offline without needing active internet.

---

## 2. Core Technological Architecture
*Based on the IntraChat core engine with specialized organizational modules.*

```
[Teacher Android App]
        │
        ├── (1. School Wi-Fi / BSSID Lockdown)
        ├── (2. Periodic 2-Hour Liveness / Biometric Prompts)
        ├── (3. Internal Staff Chat & Circular Announcements)
        └── (4. Student Marks & Class Attendance Entry)
        │
        ▼ (Local Wi-Fi Network / LAN)
[IntraSchool Principal Hub / Raspberry Pi Server]
        │
        ├── SQLite/FastAPI Automated Presence Verifier
        ├── AI Face Match & Liveness Audit Engine
        ├── Local SMB/File Sharing (Syllabus, Question Papers, Books)
        └── End-of-Day PDF/Excel Attendance Report Generator
```

---

## 3. Anti-Absenteeism & Verification Mechanisms

### A. Network & BSSID Lockdown (Campus Fence)
- The app only communicates with the school's local router (validated via Router MAC/BSSID and static LAN subnet).
- If a teacher steps out of the school perimeter, the connection drops. The server automatically timestamps: *"Teacher disconnected from School LAN at 11:42 AM"*.

### B. Periodic Liveness Challenge (The "2-Hour Check-in")
- To prevent teachers from leaving their phone in the staffroom:
  1. The server triggers a random presence prompt every 1.5 to 2 hours.
  2. The teacher has 5 minutes to acknowledge via **Liveness Verification** (front camera video prompt or biometric face/fingerprint check).
  3. Server verifies real human presence and records GPS + Wi-Fi signal strength at that exact moment.
  4. If missed, the system flags the period as an unauthorized absence.

---

## 4. Academic & Administrative Utilities

### A. Staff Communication & Instant Circulars
- Replaces unorganized WhatsApp groups with an internal, distraction-free staff communication channel.
- Principal / Headmaster can broadcast urgent notices, exam duties, and schedule changes directly to all staff screens.

### B. Student Records & Marksheets
- Teachers record daily student attendance and test marks straight from the app into the local server database.
- Integrated AI assistant (Lumir) can query records offline:
  - *"Lumir, Class 7th attendance summary for this week."*
  - *"Lumir, generate merit list for mid-term exams."*

### C. Offline Educational Resource Hub (SMB Network Drive)
- School server hosts NCERT digital textbooks, pedagogical videos, model question papers, and audiobooks.
- Teachers and smart classrooms can stream or download educational content with zero buffering and zero internet data cost.

---

## 5. Development Roadmap (When Forking IntraChat)
1. **Phase 1: Admin & User Roles**
   - Add roles: `Principal / Admin`, `Senior Teacher`, `Staff`.
2. **Phase 2: Wi-Fi Geofence & Check-In Service**
   - Background service on Android listening for School Wi-Fi SSID/BSSID.
   - Server-side ping monitor and disconnect logger.
3. **Phase 3: Periodic Face Challenge**
   - Camera module with 3-second blink/smile liveness check.
4. **Phase 4: Academic Modules**
   - Student roster database, marksheet entry, and report card exporter.
