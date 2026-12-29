# School Result Management System

Django web app for managing schools, education boards, exams, subjects, courses, student profiles, and grades.

## Project Structure

```text
School-Result/
├── results/           # School, Board, Exam, Course, StudentInfo, Grade
├── users/             # CustomUser authentication
├── school/            # Django project config
├── templates/
├── manage.py
└── requirements.txt
```

## Database Design

```mermaid
erDiagram
    CustomUser ||--o| UserModel : "profile"
    CustomUser ||--o| StudentInfo : "student"
    CustomUser ||--o| School : "school_account"
    Board ||--o{ School : "oversees"
    Board ||--o{ StudentInfo : "registers"
    Board ||--o{ Exam : "conducts"
    School ||--o{ StudentInfo : "enrolls"
    Subjects_of_class ||--o{ Course : "groups"
    Course ||--o{ StudentInfo : "dept"
    Exam ||--o{ StudentInfo : "exam"
```

## Running Locally

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

---

Built by **Md Shamsuzzaman (Rafi)** | [asyncrafi.github.io](https://asyncrafi.github.io/) | [LinkedIn](https://www.linkedin.com/in/asyncrafi)
