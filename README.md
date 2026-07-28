# 📄 ATS Resume Analyzer

An AI-powered web application that analyzes resumes against job descriptions and provides an ATS (Applicant Tracking System) compatibility score. The application extracts information from PDF resumes, compares skills with the job description, identifies missing keywords, and suggests improvements to increase the chances of passing ATS screening.

---

## 🚀 Features

- 📄 Upload Resume in PDF format
- 💼 Paste Job Description
- 📊 Calculate ATS Compatibility Score
- ✅ Detect Matching Skills
- ❌ Identify Missing Skills
- 📧 Extract Contact Information
- 🎓 Detect Educational Qualification
- 💡 Generate Resume Improvement Suggestions
- ⚡ Fast and User-Friendly Interface

---

## 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- Python
- Flask
- Flask-CORS

### Libraries
- PyPDF2
- Regular Expressions (Regex)

---

## 📂 Project Structure

```text
ATS-Score/
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│
├── frontend/
│   ├── index.html
│
├── screenshots/
│
└── README.md
```

---

## ⚙️ How It Works

1. Upload your resume in PDF format.
2. Paste the job description.
3. The application extracts text from the resume.
4. Skills are identified using predefined keywords.
5. Resume skills are compared with job description skills.
6. The system calculates an ATS score based on:
   - Skill Matching
   - Educational Qualification
   - Contact Information
7. The final result displays:
   - ATS Score
   - Matched Skills
   - Missing Skills
   - Resume Recommendations

---

## 📊 ATS Scoring Criteria

| Criteria | Weight |
|----------|--------|
| Skill Match | 60% |
| Educational Qualification | 20% |
| Contact Information | 10% |
| Resume Completeness | 10% |

---

## 📸 Application Screenshots

### Home Page

> Add screenshot here

```markdown
![Home](screenshots/home.png)
```

### Analysis Result

> Add screenshot here

```markdown
![Result](screenshots/result.png)
```

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/PriyaUppalanchu/ATS-Score.git
```

### Navigate to Project

```bash
cd ATS-Score
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Backend

```bash
python app.py
```

Backend runs on:

```
http://localhost:5000
```

Open the frontend (`index.html`) in your browser and upload a resume to start analyzing.

---

## 📈 Sample Output

The application provides:

- ATS Compatibility Score
- Matched Skills
- Missing Skills
- Resume Recommendations

Example:

```
ATS Score: 78%

Matched Skills
✔ Python
✔ SQL
✔ HTML

Missing Skills
✘ Docker
✘ Kubernetes

Recommendation
Add missing skills such as Docker and Kubernetes to improve your ATS score.
```

---

## 🎯 Skills Demonstrated

- Python Programming
- Flask REST API Development
- Resume Parsing
- PDF Text Extraction
- Regular Expressions (Regex)
- Data Processing
- Frontend Development
- Client-Server Communication

---

## 🔮 Future Enhancements

- 🤖 AI-powered semantic resume matching
- 📄 DOCX resume support
- 📊 Resume formatting analysis
- 🧠 Dynamic skill extraction using NLP
- 📈 Resume score history
- ☁ Cloud deployment
- 🌍 Multi-language support

---

## 👩‍💻 Author

**U. Naga Vamsi Priya**

- 💼 LinkedIn: https://linkedin.com/in/priyauppalanchu
- 💻 GitHub: https://github.com/PriyaUppalanchu
- 📧 Email: uppalanchupriya@gmail.com

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!<img width="1283" height="959" alt="Screenshot 2026-01-20 101917" src="https://github.com/user-attachments/assets/b5e16c45-0347-462e-9950-9c878d6fb737" />
