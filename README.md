# 📸 Snap Attendance

**Snap Attendance** is an AI-powered attendance management system that allows teachers to mark student attendance using **face recognition** or **voice recognition**.

The application is built with **Python and Streamlit**, with **Supabase** used as the backend database. It provides separate workflows for teachers and students, automated biometric enrollment, subject management, and attendance tracking.

---

## ✨ Features

### 🤖 AI-Based Attendance

* 📷 **Face Recognition Attendance**

  * Capture a student's photo.
  * Detect and recognize the enrolled student.
  * Automatically record attendance.

* 🎙️ **Voice Recognition Attendance**

  * Record the student's voice.
  * Generate voice embeddings using a speaker recognition model.
  * Identify the enrolled student.
  * Automatically mark attendance.

### 👨‍🏫 Teacher Features

* Create and manage subjects.
* Enroll students using biometric data.
* Add student photos.
* Automatically enroll students.
* Mark attendance using face recognition.
* Mark attendance using voice recognition.
* View attendance results.
* Share subjects with students.

### 👨‍🎓 Student Features

* View enrolled subjects.
* Access attendance information.
* Manage student-related information.

### 🗄️ Database

* Supabase-powered backend.
* Store student information.
* Store subject information.
* Store attendance records.
* Store biometric enrollment data.

### 🎨 User Interface

* Built with Streamlit.
* Separate Teacher and Student screens.
* Reusable UI components.
* Dialog-based workflows for different operations.

---

# 🧠 AI / ML Pipelines

Snap Attendance uses two independent biometric recognition pipelines.

## 📷 Face Recognition Pipeline

```text
                    Input Image
                         │
                         ▼
                  Face Detection
                         │
                         ▼
                Face Feature Extraction
                         │
                         ▼
                   Face Embedding
                         │
                         ▼
                SVM Classification
                         │
                         ▼
                 Student Identity
                         │
                         ▼
                Mark Attendance
```

### Technologies

* **dlib**
* **face_recognition_models**
* **NumPy**
* **Scikit-learn**
* **SVM (Support Vector Machine)**

The face pipeline processes facial information and uses an **SVM classifier** to identify enrolled students.

---

## 🎙️ Voice Recognition Pipeline

```text
                    Voice Recording
                           │
                           ▼
                    Audio Preprocessing
                           │
                           ▼
                     Voice Encoder
                           │
                           ▼
                   Voice Embedding
                           │
                           ▼
                  Speaker Recognition
                           │
                           ▼
                   Student Identity
                           │
                           ▼
                  Mark Attendance
```

### Technologies

* **Resemblyzer**
* **VoiceEncoder**
* **Librosa**
* **NumPy**

The voice pipeline converts a student's speech into a speaker embedding and uses it for student identification.

---

# 🏗️ Project Architecture

```text
Snap Attendance
│
├── .streamlit/
│   └── secrets.toml
│
├── src/
│   │
│   ├── components/
│   │   ├── dialog_add_photo.py
│   │   ├── dialog_attendance_results.py
│   │   ├── dialog_auto_enroll.py
│   │   ├── dialog_create_subject.py
│   │   ├── dialog_enroll.py
│   │   ├── dialog_share_subject.py
│   │   ├── dialog_voice_attendance.py
│   │   ├── footer.py
│   │   ├── header.py
│   │   └── subject_card.py
│   │
│   ├── database/
│   │   ├── config.py
│   │   └── db.py
│   │
│   ├── pipelines/
│   │   ├── face_pipeline.py
│   │   └── voice_pipeline.py
│   │
│   ├── screens/
│   │   ├── home_screen.py
│   │   ├── student_screen.py
│   │   └── teacher_screen.py
│   │
│   └── ui/
│       └── base_layout.py
│
├── app.py
├── requirements.txt
└── .gitignore
```

---

# 🛠️ Tech Stack

| Category            | Technologies                  |
| ------------------- | ----------------------------- |
| Language            | Python                        |
| Framework           | Streamlit                     |
| Database            | Supabase                      |
| Face Recognition    | dlib, face_recognition_models |
| Machine Learning    | Scikit-learn, SVM             |
| Numerical Computing | NumPy                         |
| Voice Recognition   | Resemblyzer, VoiceEncoder     |
| Audio Processing    | Librosa                       |
| Version Control     | Git, GitHub                   |

---

# 📂 Core Modules

### `src/pipelines/`

Contains the core AI/ML pipelines.

```text
face_pipeline.py
voice_pipeline.py
```

Responsible for face and speaker recognition.

### `src/database/`

Handles database configuration and communication with Supabase.

```text
config.py
db.py
```

### `src/components/`

Contains reusable Streamlit components and dialogs for application workflows such as:

* Student enrollment
* Photo addition
* Automatic enrollment
* Subject creation
* Voice attendance
* Attendance results
* Subject sharing

### `src/screens/`

Contains the major application screens:

```text
home_screen.py
student_screen.py
teacher_screen.py
```

### `src/ui/`

Contains shared UI and layout functionality.

---

# ⚙️ Installation

## 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/Snap-Attendance.git

cd Snap-Attendance
```

## 2. Create a Virtual Environment

### Windows

```bash
python -m venv venv
```

Activate it:

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
```

```bash
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🔐 Environment Configuration

The project uses **Streamlit Secrets** for sensitive configuration.

Create:

```text
.streamlit/secrets.toml
```

and configure your Supabase credentials.

Example:

```toml
[supabase]
url = "YOUR_SUPABASE_URL"
key = "YOUR_SUPABASE_KEY"
```

> ⚠️ Never commit your actual `secrets.toml` file or API keys to GitHub.

Make sure `.streamlit/secrets.toml` is included in `.gitignore`.

---

# ▶️ Run the Application

Start the Streamlit application with:

```bash
streamlit run app.py
```

After starting the application, Streamlit will provide a local URL where you can access **Snap Attendance**.

---

# 🔄 Attendance Workflow

## Face Attendance

```text
Teacher
   │
   ▼
Select Subject
   │
   ▼
Capture Student Photo
   │
   ▼
Face Recognition Pipeline
   │
   ▼
Student Identified
   │
   ▼
Attendance Recorded
   │
   ▼
Supabase
```

## Voice Attendance

```text
Teacher
   │
   ▼
Select Subject
   │
   ▼
Record Student Voice
   │
   ▼
Voice Recognition Pipeline
   │
   ▼
Student Identified
   │
   ▼
Attendance Recorded
   │
   ▼
Supabase
```

---

# 🎯 Use Cases

Snap Attendance can be used for:

* 🏫 Schools
* 🎓 Colleges and Universities
* 📚 Coaching / Training Institutes
* 👨‍🏫 Classroom Attendance
* 🏢 Training Programs

---

# 🔮 Future Improvements

* [ ] Real-time camera-based attendance
* [ ] Liveness detection / anti-spoofing
* [ ] Improved speaker verification
* [ ] Attendance analytics dashboard
* [ ] Attendance reports and CSV/Excel export
* [ ] Role-based authentication
* [ ] Cloud deployment
* [ ] Improved recognition accuracy
* [ ] Mobile-friendly interface
* [ ] Attendance notifications

---

# 🔒 Security

The application should follow secure practices when handling biometric and database information.

* Keep Supabase credentials in Streamlit Secrets.
* Never expose API keys in source code.
* Do not commit `.streamlit/secrets.toml`.
* Restrict database access using appropriate Supabase security policies.
* Handle biometric data only for authorized attendance purposes.

---

# 📌 Project Highlights

* **Dual biometric attendance:** Face + Voice
* **AI-powered student identification**
* **Automated attendance recording**
* **Modular Python architecture**
* **Streamlit-based web interface**
* **Supabase cloud database**
* **Separate teacher and student workflows**
* **Reusable component-based design**
