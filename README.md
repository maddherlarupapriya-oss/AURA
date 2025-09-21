# RecruiterAI: Automated Resume Relevance Checker

## Problem Statement

Recruiters and placement teams spend **hours manually screening resumes**, leading to:

* Delayed shortlisting.
* Inconsistent evaluations.
* Overload on placement staff.

With companies expecting **fast and accurate shortlists**, there’s a need for an **AI-powered system** that can **automatically evaluate resumes against job descriptions**.

---

## Our Solution

RecruiterAI is an **AI-powered recruitment platform** that:

* Accepts **Job Descriptions (JD)** and **Resumes (PDF/DOCX)**.
* Uses **keyword + semantic matching** to generate a **Relevance Score (0–100)**.
* Labels candidates as **High / Medium / Low fit**.
* Provides a **dashboard** with analytics and insights.
* Gives **feedback** on missing skills/projects.

---

## Key Features

* OTP-based Login (Email).
* Upload **JD** via text/file.
* Upload **Resumes** (drag & drop, batch upload).
* **AI Matching**: skills check + semantic similarity.
* Candidate Detail View → Resume preview + AI insights.
* **Analytics Dashboard** with match distribution + KPIs.
* Export reports (PDF/Excel).

---

## Tech Stack

* **Frontend**: React, TailwindCSS, Recharts
* **Backend**: FastAPI / Flask (Python)
* **NLP & AI**: spaCy, LangChain, OpenAI/Gemini LLMs, FAISS/Chroma
* **Database**: PostgreSQL / SQLite
* **File Parsing**: PyMuPDF, python-docx

---

## Installation & Setup

### 1. Clone Repo

```bash
git clone https://github.com/your-username/recruiterai.git
cd recruiterai
```

### 2. Backend Setup

```bash
cd backend
pip install -r requirements.txt
uvicorn app:main --reload
```

### 3. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## Usage

1. **Login** with email OTP.
2. **Upload JD** (paste text or upload file).
3. **Upload Resumes** (PDF/DOCX).
4. View **Relevance Score + Feedback** for each candidate.
5. Check **Analytics Dashboard** for overall hiring insights.

---

## Screenshots

### Dashboard

<img width="1365" height="685" alt="image" src="https://github.com/user-attachments/assets/321e5d00-0fc7-4523-bf28-030d6d459a76" />

## Job Description Upload
<img width="1365" height="685" alt="image" src="https://github.com/user-attachments/assets/43844945-0d61-47c1-bacb-c152cbc1c9be" />

## Resume Upload 
<img width="1365" height="688" alt="image" src="https://github.com/user-attachments/assets/b00ecb9b-87fd-4f73-afa4-112f96a1fc64" />

### Matching Candidates
<img width="1365" height="686" alt="image" src="https://github.com/user-attachments/assets/71122797-09ac-4df7-a43b-a9ebb8d54f3e" />

### Analytics
<img width="1363" height="688" alt="image" src="https://github.com/user-attachments/assets/6c551744-ec8c-4617-95cf-50d45f791483" />

---

## What’s Next

* Integrate with Applicant Tracking Systems (ATS).
* Add bias reduction with resume anonymization.
* Multi-language support.
