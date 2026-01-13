import spacy
from PyPDF2 import PdfReader
nlp = spacy.load("en_core_web_sm")
def extract_resume_text(pdf_path):
    reader = PdfReader(pdf_path)
    text = ""
    for page in reader.pages:
        text += page.extract_text()
    return text.lower()
def extract_keywords(text):
    doc = nlp(text)
    keywords = set()
    for token in doc:
        if token.pos_ in ["NOUN", "PROPN"] and not token.is_stop:
            keywords.add(token.text.lower())
    return keywords

def review_resume(resume_text, job_description):
    resume_keywords = extract_keywords(resume_text)
    job_keywords = extract_keywords(job_description)

    matched = resume_keywords.intersection(job_keywords)
    missing = job_keywords - resume_keywords

    match_percentage = (len(matched) / len(job_keywords)) * 100 if job_keywords else 0

    print("\n📊 Resume Review Report")
    print("----------------------------")
    print(f"Keyword Match: {match_percentage:.2f}%")
    print("\n✅ Matched Skills:")
    print(", ".join(matched) if matched else "None")

    print("\n❌ Missing Skills:")
    print(", ".join(missing) if missing else "None")

    print("\n💡 Suggestions:")
    if match_percentage < 60:
        print("- Add more job-specific skills")
        print("- Customize your resume for this role")
    else:
        print("- Your resume is well aligned with the job role")
resume_text = extract_resume_text("resume.pdf")
job_description = """
Looking for a Python developer with experience in machine learning,
data analysis, SQL, and problem-solving skills.
"""
review_resume(resume_text, job_description)
