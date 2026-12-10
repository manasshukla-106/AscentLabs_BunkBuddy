# Bunk Buddy — Attendance Calculator

**AscentLabs_BunkBuddy** is a responsive web application designed for students to calculate attendance percentages, manage safe bunks, and track multiple subjects with individual status cards and validation.

---

## 🌟 What It Does

- **Single Subject Attendance**: Calculates current attendance percentage, safe bunks to maintain 75% attendance, or consecutive classes needed for recovery.
- **Multiple Subjects Tracker**: Add per-subject attendance records (Name, Total Classes, Attended Classes) with real-time per-field validation.
- **Visual Feedback**: Dynamic circular progress meter, status badges (Safe Zone vs. Recovery Zone), and aligned subject cards.
- **Field Validation**: Inline error messages for empty fields, whole-number checks, and validation ensuring attended classes do not exceed total classes.

---

## 🚀 How to Run It

1. Clone or download the repository:
   ```bash
   git clone https://github.com/manasshukla-106/AscentLabs_BunkBuddy.git
   cd AscentLabs_BunkBuddy
   ```

2. Open `index_levelup.html` directly in any web browser.

3. Alternatively, launch a local web server:
   ```bash
   npx http-server -p 3001
   ```
   Navigate to `http://localhost:3001/index_levelup.html`.

---

## 📊 Sample Output

### Single Subject Result
- **Input**: Total: 50 | Attended: 40
- **Output**: 80% Attendance — **SAFE ZONE** — *Can safely bunk 2 more classes.*

### Multiple Subjects Card View
- **Maths** (18 / 30 classes): `60% Attendance` — ● Attend 5 more classes in a row
- **PHY** (13 / 25 classes): `52% Attendance` — ● Attend 6 more classes in a row
