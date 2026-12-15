# Amity CGPA & SGPA Studio

A fast, browser-based SGPA and CGPA calculator built for **Amity University** students, featuring an **Amizone result screenshot scanner**.

🔗 **Live App:** https://nuweshhh.github.io/amity-cgpa-calculator/

## Features
- **Amity 10-Point Grading Scale:** Calculates SGPA and CGPA using `A+ (10)` through `F (0)`, keeping failed (`F`) credits in the denominator and excluding mandatory non-credit (`*`) courses.
- **Amizone Screenshot Scanner (OCR):** Upload 1 or more Amizone result screenshots to auto-fill course titles, credits (`ACU`), and grades (`Go`), with `ACU × GP = CP` cross-checking to catch OCR typos and auto-deduplication across overlapping screenshots.
- **Target CGPA Planner & Trajectory Chart:** Visualize semester-by-semester SGPA/CGPA trends and calculate the SGPA needed next semester to reach your target CGPA.
- **Private & Client-Side:** All OCR scanning (via Tesseract.js) and grade calculations run locally in your browser—your screenshots and marks are never sent to any server.

## How to Scan Amizone Results on Mobile
1. Open **Amizone** in Chrome or Safari and switch to **Desktop site**.
2. Go to **Examination → Exam Result** and select your semester.
3. Take 1 screenshot (or 2–3 if your subject list is long) and upload them together in the app.
