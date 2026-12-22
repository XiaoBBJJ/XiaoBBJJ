![Juncheng Yang — Applied AI, backend development and test automation](./header.png)

I'm **Juncheng Yang**, an MSc student in Cybersecurity at **City University of Hong Kong**. I build Python applications and test what happens when inputs, permissions or external services break assumptions.

**Open to internships** in Hong Kong and Shenzhen · Software engineering, applied AI and test automation

## Technical skills

| Area | Tools and experience |
| :--- | :--- |
| **Programming** | C · C++ · Python · SQL |
| **Backend & data** | FastAPI · REST APIs · PostgreSQL · SQLite |
| **Testing** | Python unittest · FastAPI TestClient · Mocking service failures · Access control checks |
| **Deployment & tools** | Git · Linux basics · Docker Compose · AWS EC2 |
| **AI applications** | LLM API integration · Python plugins · Conversation context management |
| **AI-assisted development** | Codex · Claude · DeepSeek Harness · Antigravity |

## Selected projects

### [Indoor Finder System ↗](https://github.com/XiaoBBJJ/Indoor_Finder_System) · Undergraduate capstone

I built a demo that locates keys and cups in photos and webcam feeds. I collected and labelled **360 images** and trained a YOLOv5s detector. The [project notes](https://github.com/XiaoBBJJ/Indoor_Finder_System#readme) explain when the photo demo falls back to simulated results and how to check that the model actually ran.

`YOLOv5s`  `OpenCV`  `Gradio`  `LabelImg`

### Xiaoxi · Personal project

I built a QQ assistant with Python plugins and a language model API. When the assistant confuses two people, I trace the conversation history and check which context the plugin passed to the model. One design goal is to keep private chats separate from group conversations.

`Python`  `AstrBot`  `NapCat`  `LLM APIs`

### SecureMed · Coursework

A web app that connects patients to a course-provided diagnosis service. The API tests check two failure cases: a patient requesting someone else's record, and an upstream failure that should leave no incomplete diagnosis in the database.

`FastAPI`  `PostgreSQL`  `Docker Compose`  `unittest`
