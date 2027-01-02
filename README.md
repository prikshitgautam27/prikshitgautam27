<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0099ff,50:8b5cf6,100:06b6d4&height=140&section=header&animation=fadeIn&fontColor=ffffff&fontSize=40&text=Prikshit%20Gautam&desc=Data%20Analyst%20Intern%20%40%20Innovaccer&descSize=18&descAlignY=75" width="100%"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&pause=1000&color=0099FF&center=true&vCenter=true&random=false&width=650&height=60&lines=Data+Analyst+Intern+%40+Innovaccer;Python+%26+SQL+for+Data+Analysis;Data+Visualization+%26+BI;NLP+%26+Time-Series+Systems;Adobe+Hackathon+Top+3.5%25)](https://git.io/typing-svg)

<br>

[![Portfolio](https://img.shields.io/badge/Portfolio-gautam--prikshit.is--a.dev-0099ff?style=for-the-badge&logo=vercel&logoColor=white)](https://gautam-prikshit.is-a.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Prikshit_Gautam-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prikshitgautam2026)
[![Email](https://img.shields.io/badge/Gmail-pgautamlinkedin-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pgautamlinkedin@gmail.com)
[![Medium](https://img.shields.io/badge/Medium-@prikshitgautam27-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@prikshitgautam27)
[![Profile Views](https://komarev.com/ghpvc/?username=prikshitgautam27&style=for-the-badge&color=0099ff&label=Profile+Views)](https://github.com/prikshitgautam27)

</div>

---

<div align="center">
<a href="#about-me">About</a> •
<a href="#experience">Experience</a> •
<a href="#projects">Projects</a> •
<a href="#achievements">Achievements</a> •
<a href="#tech-stack">Tech Stack</a> •
<a href="#github-stats">Stats</a>
</div>

---

## About Me

<img align="right" src="https://user-images.githubusercontent.com/74038190/212284158-e840e285-664b-44d7-b79b-e264b5e54825.gif" width="320">

```python
class PrikshitGautam:
    def __init__(self):
        self.name = "Prikshit Gautam"
        self.role = "Data Analyst Intern"
        self.organization = "Innovaccer"
        self.education = "B.E. Electronics & Computer Engineering"
        self.college = "Thapar Institute of Engineering & Technology"
        self.cgpa = 8.56
        self.location = "Patiala, Punjab, India"

    def interests(self) -> list:
        return [
            "Data analysis and storytelling",
            "SQL and Python analytics",
            "Dashboards and data visualization",
            "Healthcare and business intelligence",
            "Time-series forecasting",
            "NLP and applied AI",
        ]


me = PrikshitGautam()
print(f"{me.name} — {me.role} @ {me.organization}")
```

<br clear="right"/>

## Experience

<details open>
<summary><b>📊 Data Analyst Intern — Innovaccer | 2027</b></summary>
<br/>

Starting my journey as a **Data Analyst Intern at Innovaccer**, with a focus on SQL, Python, data analysis, visualization, and turning complex data into clear, decision-ready insights.

**Focus:** Data analysis · SQL · Python · Visualization · Business insights
</details>

<br/>

<details>
<summary><b>🔬 Undergraduate Research Assistant — TIET, Patiala | Aug 2024 – May 2025</b></summary>
<br/>

**Project:** 5G IP Latency Predictor using Deep Sequential Methods · [Code](https://github.com/gourav-prateek-sharma/5G-delay-Timeseries-Precapstone) · [Live](https://forcasting-5g.vercel.app/)

- Engineered a hybrid **LSTM** forecasting model on **40,000+ 5G packet traces** from the KTH Expeca testbed
- Achieved **94.68% latency tracking accuracy** with **R² = 0.91** and isolated RLC frame alignment bottlenecks
- Slashed multi-step prediction variance by **45%** over autoregressive baselines and co-authored a peer-reviewed journal submission
- Compressed model memory footprint by **82%** (450 MB → 80 MB) using tf2onnx
- Deployed a Flask REST API processing 3,470-packet payloads in **2.5 seconds** through an O(N) inference pipeline

**Stack:** Python · PyTorch · Keras · Statistical Analysis · ONNX Runtime · Flask
</details>

<br/>

<details>
<summary><b>🚦 Summer Project Intern — TIET Experiential Learning Centre | Jun 2025 – Jul 2025</b></summary>
<br/>

- Led development of an automated animal-hazard visual recognition module using **YOLOv8**, OpenCV, and **SUMO/TraCI**
- Narrowed an 80-class detector to 2 safety-critical classes to identify road-blocking hazards
- Integrated traffic components and validated system logic before a panel of **10+ faculty reviewers**

**Stack:** Python · YOLOv8 · OpenCV · SUMO/TraCI
</details>

## Projects

<div align="center">

| Project | Tech Stack | Key Highlights | Links |
|:---|:---|:---|:---|
| **Healthcare Assistant (MediQuery)** | LangChain · FAISS · Groq LPU · Streamlit | 759-page source · 7,470 chunks · 40 ms retrieval · <1.2 s response | [Code](https://github.com/prikshitgautam27/AI_powered_healthcare) · [Live](https://pgautam-healthcare-limited.streamlit.app/) |
| **AI-RoadIntelligence** | YOLOv8 · OpenCV · SUMO · SightEngine | 80% compute reduction · 20 s alert threshold · 60 s green-phase extension | [Code](https://github.com/prathamhanda/AI-RoadIntelligence) |
| **5G Latency Predictor** | PyTorch · LSTM · Keras · Flask | 94.68% tracking · R² 0.91 · 40K+ traces | [Code](https://github.com/gourav-prateek-sharma/5G-delay-Timeseries-Precapstone) · [Live](https://forcasting-5g.vercel.app/) |

</div>

<details>
<summary>📌 Click for project deep-dives</summary>
<br/>

**Healthcare Assistant Chatbot (MediQuery)**
- Built a healthcare RAG pipeline by parsing a 759-page encyclopedia into 7,470 chunks with PyMuPDF and RecursiveCharacterTextSplitter
- Embedded text with `all-MiniLM-L6-v2` and L2 normalization for 40 ms CPU vector retrieval across 3.1 million characters
- Delivered fact-grounded medical explanations in under 1.2 seconds using Llama-3.1-8B-Instant through Groq LPUs
- Selected for the Power Accelerator Program co-sponsored by Microsoft & SAP via Edunet Foundation

**AI-RoadIntelligence and Management System**
- Narrowed an 80-class YOLOv8 detector to 2 safety-critical classes for large road-blocking hazards
- Built frame sampling that runs inference every 5th frame, reducing compute overhead by 80% with automated CSV logging
- Integrated detections with a SUMO/TraCI controller using a 20-second presence threshold and 60-second green-phase extension

</details>

## Achievements

- **Adobe Hackathon:** Top 3.5% globally — rank 4,029 out of 115,000 teams
- **Flipkart GRiD 8.0:** National semi-finalist — top 2% of 165,000+ participants
- **Microsoft:** 6 trophies and 24 badges through Azure AI Fundamentals
- **Stanford University:** Selected for Probability for AI
- **Data Structures & Algorithms:** Solved 500+ problems across LeetCode, NeetCode, and GeeksforGeeks
- **Udemy:** Completed Complete Data Science and Machine Learning under Krish Naik
- Deployed 7 live Generative AI and ML applications

## Tech Stack

<div align="center">

**Data & Analytics**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)

**AI / ML**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD500?style=for-the-badge&logo=huggingface&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)

**Developer Tools**
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

## GitHub Stats

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=prikshitgautam27&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true&rank_icon=github"/>
<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=prikshitgautam27&layout=compact&theme=tokyonight&hide_border=true&langs_count=8"/>

[![GitHub Streak](https://github-readme-streak-stats.herokuapp.com/?user=prikshitgautam27&theme=tokyonight&hide_border=true&date_format=M%20j%5B%2C%20Y%5D)](https://github.com/prikshitgautam27)

[![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=prikshitgautam27&theme=tokyo-night&hide_border=true&area=true&area_color=0099ff&line=0099ff&point=ffffff&radius=8)](https://github.com/prikshitgautam27)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/prikshitgautam27/prikshitgautam27/output/github-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/prikshitgautam27/prikshitgautam27/output/github-snake.svg"/>
  <img alt="Snake animation" src="https://raw.githubusercontent.com/prikshitgautam27/prikshitgautam27/output/github-snake.svg"/>
</picture>

</div>

## Currently

<div align="center">

| Status |
|:---:|
| 💼 Starting my **Data Analyst Intern** journey at **Innovaccer** |
| 🔭 Exploring **SQL, Python analytics, dashboards and healthcare data** |
| 🌱 Strengthening **statistics, data visualization and business intelligence** |
| 💬 Ask me about **NLP · RAG · Time Series · Python · SQL** |
| ⚡ Fun fact: **My portfolio has an AI chatbot that answers questions about me** |

</div>

## Let's Connect

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit_Now-0099ff?style=for-the-badge&logo=vercel)](https://gautam-prikshit.is-a.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/prikshitgautam2026)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github)](https://github.com/prikshitgautam27)
[![Medium](https://img.shields.io/badge/Medium-Follow-000000?style=for-the-badge&logo=medium)](https://medium.com/@prikshitgautam27)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail)](mailto:pgautamlinkedin@gmail.com)

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8b5cf6,50:0099ff,100:06b6d4&height=120&section=footer&animation=fadeIn" width="100%"/>

</div>
