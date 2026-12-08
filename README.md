# SLIIT CS & CSE GPA Calculator

An unofficial, single-page GPA calculator for **BSc (Hons) Computer Science** and **BSc (Hons) Computer Systems Engineering** students. No backend: everything runs in the browser and is saved in `localStorage`.

## Features

- **Semester GPA**: pick a semester and the modules and credits for that programme are prefilled. Choose a grade, or type marks (0–100) and the grade is chosen for you. Non-GPA and repeat (capped at C / 2.0) toggles, a Dean's List badge, and failed-credit tracking.
- **Custom GPA**: add or remove any number of modules with their name, credits and result.
- **CGPA & WGPA**: enter past semester GPAs, choose the semester to calculate up to, and get CGPA, the 10 / 20 / 30 / 40 weighted GPA (normalised while in progress), the class of degree, and the average GPA needed in the remaining years for a target class.
- Export / import your data as JSON, and print or save as PDF.

## Grade scale

| Grade | Marks | Points |
|---|---|---|
| A+ | 90–100 | 4.0 |
| A | 80–89 | 4.0 |
| A- | 75–79 | 3.7 |
| B+ | 70–74 | 3.3 |
| B | 65–69 | 3.0 |
| B- | 60–64 | 2.7 |
| C+ | 55–59 | 2.3 |
| C | 45–54 | 2.0 |
| C- | 40–44 | 1.7 |
| D+ | 35–39 | 1.3 |
| D | 30–34 | 1.0 |
| E | 0–29 | 0.0 |

Module lists come from the faculty programme brochures; electives change from year to year. This is not an official tool. Always check your results against the official academic regulations.
