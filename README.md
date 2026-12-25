# Task 3: Resume / Candidate Screening System

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-TF--IDF%20%26%20Cosine%20Similarity-F7931E?logo=scikit-learn&logoColor=white)
![NLTK](https://img.shields.io/badge/NLP-NLTK-green)

**Internship:** Future Interns — Machine Learning Track (`FUTURE_ML_03`)  
**Author:** Mahesh Yadav (`maheshyadav938099-wq`)

---

## 📌 Project Overview
Recruiters often receive hundreds of resumes for a single opening, making manual screening slow and prone to inconsistency. This project builds an automated **NLP & Machine Learning Resume Screening System** that parses raw resumes, extracts required technical skills, computes similarity against a target **Job Description (JD)**, ranks candidates by overall role fit, and highlights **missing skills (skill gaps)** for every applicant.

---

## 📊 Dataset
- **Name:** Updated Resume Dataset (`UpdatedResumeDataSet.csv`)
- **Source:** Kaggle — `jillanisofttech`
- **Contents:** Raw resume text categorized across multiple technical and business job roles (e.g., Data Science, Python Developer, Java Developer, DevOps, HR).

---

## 🛠️ Tech Stack & Libraries
- **Language:** Python
- **Environment:** Jupyter Lab
- **NLP & Text Processing:** NLTK (`stopwords`, `WordNetLemmatizer`), Regex (`re`)
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning & Ranking:** Scikit-learn (`TfidfVectorizer`, `cosine_similarity`)

---

## ⚙️ Methodology & Workflow
1. **Data Cleaning & Deduplication**
   - Dropped null and duplicate resume records to ensure fair candidate ranking.
   - Assigned unique `Candidate_ID` tags (`CAND_001`, `CAND_002`, etc.) for clear tracking.
2. **NLP Resume Preprocessing**
   - Removed URLs, `RT`/`cc` artifacts, hashtags, mentions, and unwanted punctuation while preserving tech-specific tokens (`+`, `#`, `.` for languages like `C++`, `C#`, and `Node.js`).
   - Lowercased text, tokenized, removed English stopwords, and applied lemmatization via `WordNetLemmatizer`.
3. **Skill Extraction & Skill-Gap Analysis**
   - Matched each resume against the required skills parsed from the target Job Description (e.g., Python, Machine Learning, SQL, Pandas, NumPy, Scikit-learn, NLP, Deep Learning, Flask, Git, Power BI).
   - Identified exact **Matched Skills**, **Missing Skills**, and computed `Skill_Match_%`.
4. **TF-IDF Vectorization & Cosine Similarity**
   - Transformed cleaned resumes and the cleaned Job Description into numerical vectors using `TfidfVectorizer(max_features=5000, ngram_range=(1, 2))`.
   - Computed **Cosine Similarity** (`TFIDF_Score_%`) to measure overall contextual fit.
5. **Hybrid Candidate Ranking Formula**
   - Combined structured skill matching and unstructured text similarity into a weighted final score:
     $$\text{Final Fit Score} = 0.6 \times \text{Skill Match (\%)} + 0.4 \times \text{TF-IDF Similarity (\%)}$$
   - Sorted all candidates from highest to lowest fit and exported the ranked table to `ranked_candidates_output.csv`.

---

## 📉 Visual Outputs

### Top 10 Ranked Candidates
![Top 10 Ranked Candidates](top_10_candidates.png)

### Most Common Skill Gaps (Top 20 Candidates)
![Skill Gaps Among Top 20 Candidates](skill_gaps_top20.png)

---

## 💡 Key Business & HR Insights
- **Faster Shortlisting:** Automatically surfaces the top-matching candidates with transparent scoring rather than relying on manual keyword scanning.
- **Actionable Skill-Gap Visibility:** Recruiters and hiring managers can immediately see which required skills are missing among top applicants (e.g., specific frameworks or cloud/BI tools) to guide technical interview questions or upskilling.
- **Adaptable to Any Role:** Updating the `job_description` and `required_skills` list lets teams instantly re-screen the entire candidate pool for a different opening.

---

## 📂 Repository Structure
```text
FUTURE_ML_03/
├── task3_resume_screening.ipynb    # Complete NLP pipeline, ranking & visualization notebook
├── top_10_candidates.png           # Bar chart of top 10 ranked candidates
├── skill_gaps_top20.png            # Most common missing skills among top 20 candidates
├── ranked_candidates_output.csv    # Full ranked candidate table with matched/missing skills
└── README.md                       # Project documentation
```

---

## 🚀 How to Run Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/maheshyadav938099-wq/FUTURE_ML_03.git
   cd FUTURE_ML_03
   ```
2. Install required packages:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn nltk jupyterlab
   ```
3. Place `UpdatedResumeDataSet.csv` inside the folder.
4. Launch Jupyter Lab and run all cells in `task3_resume_screening.ipynb`:
   ```bash
   jupyter lab
   ```

---

## 🔮 Future Improvements
- Add PDF/DOCX resume upload and parsing using `PyPDF2` or `pdfplumber`.
- Upgrade keyword/TF-IDF matching to semantic embeddings using **Sentence-Transformers (`all-MiniLM-L6-v2`)**.
- Build an interactive **Streamlit** dashboard for HR teams to paste a JD and view ranked candidates in real time.

---

*Built as part of the **Future Interns Machine Learning Internship**.*