![Juncheng Yang — Applied AI, backend development and test automation](./header.png)

# Hi, I'm Juncheng 👋

I'm studying for an **MSc in Cybersecurity at City University of Hong Kong**. I build software in Python and enjoy figuring out why an application gave the wrong answer.

- 🤖 **Building** · Xiaoxi, a chat assistant that keeps track of who said what in a busy conversation.
- 🌱 **Learning** · Python backend development, automated testing and how to evaluate AI responses.
- 📍 **Based in Shenzhen** · Open to software engineering, applied AI and test automation internships in **Hong Kong or Shenzhen**.

[Tech stack](#tech-stack)　·　[Featured projects](#featured-projects)　·　[Browse my capstone code ↗](https://github.com/XiaoBBJJ/Indoor_Finder_System)

## Tech stack

**Languages, backend & databases**

![C, C++, Python, FastAPI, PostgreSQL and SQLite](https://skillicons.dev/icons?i=c,cpp,py,fastapi,postgres,sqlite)

**Development & deployment**

![Linux, Docker, Git, GitHub, AWS and VS Code](https://skillicons.dev/icons?i=linux,docker,git,github,aws,vscode)

| Focus | What I've worked with |
| :--- | :--- |
| AI applications | `LLM APIs` `AstrBot` `NapCat` `Conversation context` |
| Backend & deployment | `REST APIs` `SQL` `Docker Compose` `AWS EC2` |
| Automated testing | `unittest` `FastAPI TestClient` `Mocking` `Access control` |
| AI coding tools | `Codex` `Claude` `DeepSeek Harness` `Antigravity` |

## Featured projects

### [Indoor Finder System ↗](https://github.com/XiaoBBJJ/Indoor_Finder_System)

**Undergraduate capstone**　·　`YOLOv5s` `OpenCV` `Gradio` `LabelImg`

I collected and labelled **360 images** to train a detector that finds keys and cups in photos and webcam feeds. The photo demo can display simulated results if inference fails, so I documented how to check whether the model actually ran.

[View the Python app](https://github.com/XiaoBBJJ/Indoor_Finder_System/blob/main/final_integrated_system.py) · [Read the training notes](https://github.com/XiaoBBJJ/Indoor_Finder_System#training)

### Xiaoxi

**Personal project**　·　`Python` `AstrBot` `NapCat` `LLM APIs`

What happens when two people in a QQ group share a display name? I trace which messages reach the model, use stable user IDs to distinguish speakers and give quoted messages priority when following a thread. I also work on keeping private conversations out of group replies.

### SecureMed

**Coursework**　·　`FastAPI` `PostgreSQL` `Docker Compose` `unittest`

This web app connects patients to a course-provided diagnosis service. Two API tests illustrate how I approach reliability:

- **Access control** — A signed-in patient requesting another patient's record should receive `403`.
- **Data integrity** — An invalid response from the diagnosis service should produce `502`. The test suite also checks that failed requests leave no new diagnosis records.
