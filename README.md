# Amity CGPA & SGPA Studio

A modern, Apple-inspired **Liquid Glass** SGPA and CGPA calculator built for **Amity University** students, featuring a built-in **Amizone result screenshot scanner**, trajectory analytics, and print-ready academic reports.

🔗 **Live App:** https://nuweshhh.github.io/amity-cgpa-calculator/

## Features
- **Apple Liquid Glass UI (Light & Dark Mode):** Layered translucent surfaces with specular highlights, smooth theme switching, and an adaptive blurred wallpaper backdrop.
- **Amity 10-Point Grading Scale & Rules:** Calculates SGPA and CGPA using `A+ (10)` through `F (0)`, keeping failed (`F`) credits in the denominator, displaying **Back Paper** badges per semester, and excluding mandatory non-credit (`*`) courses—complete with a collapsible grading scale and formula reference card.
- **Unified Add Semester Flow (Manual or OCR Scan):**
  - **Add Manually:** Enter grades course-by-course or input total SGPA and credits directly.
  - **Amizone Screenshot Scanner (OCR):** Drag-and-drop, paste (`Ctrl+V`), or upload multiple Amizone result screenshots at once. Automatically strips desktop sidebar noise, normalizes course codes, cross-checks grades against Grade Points (`GP`), merges duplicate rows across overlapping screenshots, and lets you review/edit rows before importing.
- **SGPA & CGPA Trajectory Chart:** Interactive SVG visualization tracking semester-by-semester SGPA bars alongside your cumulative CGPA trend.
- **Target CGPA Planner:** Computes the exact SGPA and credit points needed in your upcoming semester to hit your target CGPA.
- **Print / Save as PDF & JSON Backup:**
  - **Print Report:** Generates a clean, light-mode academic report expanding all semesters, courses, back papers, the trajectory chart, and the target planner.
  - **Export & Import Raw Data:** Download your complete semester history as a dated `.json` backup and restore it anytime.
- **100% Private & Client-Side:** All OCR scanning (via Tesseract.js) and data persistence (`localStorage`) run locally in your browser—your screenshots and grades are never uploaded to any server.

## How to Scan Amizone Results on Mobile
1. Open **Amizone** in Chrome (**⋮ → Desktop site**) or Safari (**aA → Request Desktop Website**).
2. Go to **Examination → Exam Result** and select your semester.
3. Take **1–3 screenshots** and upload them together under **+ Add Semester → Scan Amizone Screenshot**.
