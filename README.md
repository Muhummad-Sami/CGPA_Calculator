# 🎓 CGPA / SGPA Calculator

A simple and interactive **CGPA & SGPA Calculator** built using **HTML, CSS, and JavaScript**.  
This project is designed for students (especially Superior University system) to calculate semester GPA and cumulative CGPA easily.

---

## 🚀 Features

- 📚 Add multiple semesters
- ➕ Add unlimited subjects per semester
- 🎯 Calculate SGPA (Semester GPA)
- 🧮 Calculate CGPA (Cumulative GPA)
- 📊 Credit hour-based calculation system
- 🎓 Grade-based GPA mapping (A, A-, B+, etc.)
- ⚠️ Input validation & error handling
- 💻 Fully responsive and lightweight (no frameworks)

---

## 🧮 Grading Scale

| Grade | Grade Points |
|------|-------------|
| A    | 4.0 |
| A-   | 3.7 |
| B+   | 3.3 |
| B    | 3.0 |
| B-   | 2.7 |
| C+   | 2.3 |
| C    | 2.0 |
| C-   | 1.7 |
| D+   | 1.3 |
| D    | 1.0 |
| F    | 0.0 |

---

## 📐 Formula Used

### SGPA (Semester GPA)
\[
SGPA = \frac{\sum (Credit\ Hours \times Grade\ Points)}{\sum Credit\ Hours}
\]

### CGPA (Cumulative GPA)
\[
CGPA = \frac{\text{Total Grade Points of all semesters}}{\text{Total Credit Hours of all semesters}}
\]

---

## 🛠️ Tech Stack

- HTML5
- CSS3
- JavaScript (Vanilla JS)

---

## 📂 Project Structure
cgpa-calculator/
│
├── index.html # Main file (HTML + CSS + JS in single file)
└── README.md # Project documentation


---

## ▶️ How to Run

1. Download or clone the repository
2. Open index.html in any browser
3. Start entering:
   - Subject name
   - Credit hours
   - Grades
4. Click:
   - ➕ Add Semester
   - 📊 Calculate CGPA

---

## 📌 Example Usage

### Semester 1
- OOP → 3 Credit Hours → A
- DLD → 4 Credit Hours → B+
- Calculus → 3 Credit Hours → B

### Output
- SGPA: 3.30 (approx)
- CGPA: 3.30 (if single semester)

---

## ⚠️ Validation Rules

- Credit hours must be greater than 0
- Invalid or empty inputs are ignored
- Only valid grades are accepted (A–F scale)

---

## 📈 Future Improvements

- 🎨 Modern UI dashboard
- 🔐 Login system for students
- ☁️ Database integration (MongoDB/Firebase)
- 📄 Download transcript as PDF
- 📱 Mobile app version

---

## 👨‍💻 Author

- Developed by: *Muhammad Sami Abid*
- Purpose: University Project / Learning JavaScript

---

## 📜 License

This project is open-source and free to use for educational purposes.
