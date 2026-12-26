<div align="center">
 
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366f1,50:8b5cf6,100:ec4899&height=220&section=header&text=Prathamesh%20Shinde&fontSize=48&fontColor=ffffff&fontAlignY=38&desc=AI/ML%20Engineer%20%C2%B7%20Computer%20Vision%20%C2%B7%20RAG%20Systems%20%C2%B7%20Edge%20AI&descSize=18&descAlignY=58&animation=fadeIn" width="100%"/>
 
<a href="https://github.com/Pratham4644">
  <img src="https://readme-typing-svg.demolab.com/?lines=AI%2FML+Intern+%40+Mysa+Technology+(Saakh);Building+AI+that+works+offline%2C+not+just+on+benchmarks;Computer+Vision+%2B+RAG+%2B+Edge+AI;Learning+Japanese+%F0%9F%87%AF%F0%9F%87%B5+%E2%80%94+JLPT+N5+bound&font=Fira+Code&center=true&width=680&height=40&color=8b5cf6&vCenter=true&size=20&pause=1800" alt="Typing SVG" />
</a>
 
<br/>
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](http://www.linkedin.com/in/prathamesh-shinde-05942b288)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Pratham4644)
[![Portfolio](https://img.shields.io/badge/Portfolio-6366f1?style=for-the-badge&logo=vercel&logoColor=white)](https://pratham4644.github.io/PrathameshAKAps/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:prathamps8666@gmail.com)
 
<img src="https://komarev.com/ghpvc/?username=Pratham4644&color=8b5cf6&style=for-the-badge&label=PROFILE+VIEWS" />
 
</div>
 
<br/>
 
## 🌌 About
 
I'm an AI/ML engineer working on **computer vision** and **retrieval-augmented generation**, currently building live-camera vision pipelines as an AI/ML intern. I care about systems that run **offline / at the edge**, because useful AI often has to work far from a cloud server.
 
I'm interested in applying object detection and vision-language models to **3D material recognition in construction**.
 
```yaml
current_role: "AI/ML Intern @ Mysa Technology Pvt. Ltd. (Saakh), Ahmedabad"
education: "B.Tech Computer Science, ADCET (2024-2027) · CGPA 7.77/10"
long_term_direction: "multimodal AI for agriculture"
philosophy: "understand every layer before abstracting it away"
currently_learning: "Japanese 🇯🇵, working toward JLPT N5"
```
 
<br/>
 
## 💼 Experience
 
**AI/ML Intern · Mysa Technology Pvt. Ltd. (Saakh), Ahmedabad** *(Sep 2026 – Present)*
 
- Deployed 5 vision models (object detection, anomaly detection, person identification, pose estimation, Granite Vision) on a single GPU-backed multi-model endpoint using IBM watsonx.ai / AWS SageMaker
- Built a FastAPI backend for live CCTV/IP camera streams (RTSP in, HLS/WebRTC out via MediaMTX) with detection overlays
- Tuned per-camera processing rates (up to 11 FPS tracking, 14 FPS pose, ~17 FPS detection) so one endpoint handles several cameras
 
**Freelance Software Developer · Buddy's Kitchen** *(Jan 2026 – Mar 2026)*
 
- Designed a QR-based mess attendance system (Node.js, Express, MySQL) for a paying client, with duplicate scans fully blocked and 1.4 s scan-to-record latency
- Added an admin dashboard with CSV/Excel reports (ExcelJS) and WhatsApp delivery of QR cards
 
**Machine Learning Intern · TechnoHacks Solutions Pvt. Ltd.** *(Jun 2025 – Jul 2025)*
 
- Built a multimodal RAG system for farmer queries on multilingual agricultural datasets (Docling, Granite Embedding, FAISS, Granite Vision + Language models)
- Compared several retrievers and reached **88% Top-3 retrieval accuracy**
 
<br/>
 
## 🚀 Projects
 
### 📖 TinyStories Language Model *(Dec 2026)*
 
- 2.8M-parameter language model built from scratch in PyTorch (4 layers, 4 attention heads, 128-token context) with an 8K-token BPE tokenizer
- Data pipeline of 2.1M TinyStories (about 467M tokens); an early run of about 600 steps on a T4 GPU cut validation loss from 9.16 to 3.78
- Served through a Streamlit story generator
 
`Python` · `PyTorch` · `Hugging Face` · `Streamlit`
 
### 🩺 MAMA · Hybrid RAG for Maternal Health *(Sep 2026)*
 
- Hybrid retrieval (BM25 + FAISS, rank fusion, reranking) over 21 PDFs (~9.6k chunks) with page-level citations
- Granite Switch safety guardrails, served through FastAPI and Docker on IBM watsonx.ai
- Correct page ranked first on **11/12** benchmark questions (MRR 0.96)
- **Known limitation:** Hit@1 of only 16.7% on 6 reworded, misspelled and Hinglish queries. This is the next thing to fix.
 
### 🌿 Vasudha · Offline RAG Agriculture Chatbot *(Mar 2026)*
 
> *No internet, no paid API, no GPU.*
 
- Offline, CPU-only advisory for wheat, cotton and sugarcane that runs on 4 GB RAM
- Pipeline: `PyMuPDF` → chunking → `SentenceTransformers` → `FAISS` → `Ollama (TinyLlama-1.1B)` streaming
- **91% Top-3 retrieval accuracy**, with OCR detection, voice input and document upload
 
### 🛰️ SentinelEdge · Offline Predictive Maintenance *(TATA Hackathon 2026)*
 
- Runs entirely on Raspberry Pi edge hardware with zero cloud dependency
- PPO reinforcement-learning agent for failure prediction, plus an on-device Phi-3 Mini LLM for maintenance recommendations
 
### ♻️ E-Waste Condition Classifier *(Apr 2026)*
 
- YOLOv8 model classifying devices in 8 categories into Usable / Better / Trash condition tiers
- Covered dataset preparation, training and Streamlit deployment
 
### 🕉️ Sanskriti-SLM *(In progress, started Aug 2026)*
 
- Small language model (target 18–20M parameters) built from scratch on Vedic, Upanishad and Puranic texts, to study how to prevent memorization on a small corpus
- Byte-level BPE tokenizer (16K vocab) implemented from scratch
 
### 🚦 Green-Signale · Smart Traffic Monitoring
 
- YOLOv8 Nano trained on a custom dataset (5 vehicle classes, 50 epochs, 640px), **87.6% mAP@0.5**
- Real-time OpenCV detection on video streams with adaptive signal control logic
 
### 🤖 AI Automation Agent
 
- Runs browser and desktop tasks from natural language commands
- Flask REST API, Streamlit dashboard and CLI (Selenium, PyAutoGUI, Gemini API)
 
<br/>
 
## 🔬 Research
 
**Dual-Site Autonomous Planetary Landing and Post-Landing Data Sharing** *(research proposal)*
 
- Reinforcement-learning mission design for two landers that touch down independently, then share compact map data to coordinate exploration
- Formulated the PPO landing problem with domain randomization, and defined Voronoi and uncoordinated baselines with data-sharing ablations
 
<br/>
 
## 📊 Model Results
 
<div align="center">
 
| Model / Task | Method | Data | Metric | Score |
|:---|:---|:---|:---:|:---:|
| 🩺 MAMA Retrieval | BM25 + FAISS + Reranking | 12 benchmark questions | MRR | **0.96** |
| 🌾 Vasudha Retrieval | SentenceTransformers + FAISS | Agri documents | Top-3 Acc. | **91%** |
| 🚦 Traffic Detector | YOLOv8 Nano | Custom traffic data | mAP@0.5 | **87.6%** |
| 🚗 Car Price Prediction | RF + GridSearchCV | Custom (8K rows) | R² / RMSE | **0.91** / ₹1.2L |
| 🏨 Hotel Booking Classifier | XGBoost + GridSearchCV | Kaggle Hotel Bookings | F1 (macro) | **0.88** |
| 👗 Fashion MNIST | CNN (TensorFlow/Keras) | Fashion MNIST (70K) | Accuracy | **93.4%** |
 
</div>
 
<br/>
 
## 🛠️ Skills
 
<div align="center">
<img src="https://skillicons.dev/icons?i=python,java,js,c,pytorch,sklearn,opencv,fastapi,nodejs,mysql,docker,kubernetes,aws,azure,git,github&theme=dark&perline=8" />
</div>
 
| Area | Tools |
|:---|:---|
| **Languages** | Python, JavaScript, Java, C, SQL |
| **GenAI / LLM** | RAG, Prompt Engineering, LangChain, LangGraph, IBM Granite (Language, Vision, Speech, Embedding, Guardian), Granite Switch, Mellea, Docling, LoRA, MCP, FAISS, BM25, Reranking, MRR, Hit@k |
| **ML** | PyTorch, NumPy, Pandas, Scikit-learn, XGBoost, StyleTTS 2, NLP, Computer Vision, COLMAP, SLAM |
| **Backend / Cloud** | FastAPI, REST APIs, Node.js, MySQL, Docker, Kubernetes, IBM watsonx.ai, watsonx.data, watsonx Orchestrate, Ollama, AWS (SageMaker, EC2, S3), Azure |
| **Fundamentals** | DSA, OOP, DBMS, Operating Systems, Computer Networks |
 
<br/>
 
## 🏆 Achievements
 
- 🥈 **1st Runner-Up**, ADCET Hackathon Season 3 (ML & Backend Developer)
- 🏛️ **Finalist**, DIPEX 2026, ABVP (ML & Backend Developer)
- 🎯 **Finalist**, Avishkar 2025, AITAM College (ML Developer)
- 🎯 **Finalist**, Hackoutsav 2026, DYP College (AI Engineer)
- 🌍 **AI/ML Research Lead**, UNESCO Youth Hackathon 2026
- 📊 Kaggle Machine Learning and Data Analysis badges
- 💻 150+ LeetCode problems solved
- 🌐 Member, Google Developer Groups on Campus and e-Yantra ADCET
 
<br/>
 
## 📈 GitHub Stats
 
<div align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=Pratham4644&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=8b5cf6&icon_color=ec4899&text_color=c9d1d9" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Pratham4644&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=8b5cf6&text_color=c9d1d9" />
</div>
 
<div align="center">
<img src="https://github-readme-streak-stats.herokuapp.com/?user=Pratham4644&theme=tokyonight&hide_border=true&background=0d1117&ring=8b5cf6&fire=ec4899&currStreakLabel=8b5cf6" />
</div>
 
<div align="center">
<img src="https://github-readme-activity-graph.vercel.app/graph?username=Pratham4644&theme=tokyo-night&hide_border=true&bg_color=0d1117&color=8b5cf6&line=ec4899&point=ffffff" width="95%"/>
</div>
 
<div align="center">
 
### 🐍 Contribution Snake
 
<img src="https://raw.githubusercontent.com/Pratham4644/Pratham4644/output/github-contribution-grid-snake-dark.svg" width="90%"/>
 
### 🧊 3D Contribution Graph
 
<img src="https://raw.githubusercontent.com/Pratham4644/Pratham4644/main/profile-3d-contrib/profile-season-animate.svg" width="90%"/>
 
</div>
 
<br/>
 
## 🔭 What's Next
 
```
├── Multimodal RAG with image + text retrieval
├── Disease detection using vision-language models
├── AI agents with structured tool use
├── Edge-deployable, local-first AI applications
└── Japanese NLP & machine translation research
```
 
<div align="center">
 
*"Build it from scratch. Understand every layer. Then make it useful."*
 
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ec4899,50:8b5cf6,100:6366f1&height=120&section=footer" width="100%"/>
 
</div>
 
