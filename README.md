<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1F3A,50:14506B,100:1FA187&height=180&section=header&text=Yugal%20Sonparate&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=Backend%20services%20and%20AI%20that%20does%20something%20useful&descSize=17&descAlignY=60" alt="Yugal Sonparate: backend services and AI that does something useful" />

<p align="center">
  <a href="https://www.linkedin.com/in/yugal-sonparate"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/u/yugal_081/"><img src="https://img.shields.io/badge/LeetCode-250%2B%20solved-FFA116?style=for-the-badge&logo=leetcode&logoColor=white" alt="LeetCode, 250+ solved" /></a>
  <img src="https://img.shields.io/badge/Open%20to-Backend%20%2F%20AI%20roles-1FA187?style=for-the-badge" alt="Open to backend and AI roles" />
</p>

Hi, I'm Yugal, a B.Tech student from Nagpur. I like problems where a backend has to deal with something messy: hours of video, files too big to send in one go, or a sales call that needs an answer right now.

- 🔧 **Working on:** a CRM, a WhatsApp sales bot and a live sales-call tool as a Backend Developer Intern at **MechHelp**, TBI RCOEM
- 🎥 **Building:** a search engine for CCTV footage, with a Spring Boot API and a Python AI service
- 📚 **Learning:** LangChain, LlamaIndex, vector databases and microservices
- 🎓 **Studying:** Electronics and Computer Science at Ramdeobaba University, class of 2028

## 🚀 Things I've built

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎥 <a href="https://github.com/Yugal810/videorag">Video RAG</a></h3>
      <p>Type "woman in a red jacket" and jump to the moment she appears in your CCTV footage. A team project that runs on an ordinary laptop, so footage stays private.</p>
      <p><code>Java</code> <code>Spring Boot</code> <code>Python</code> <code>FastAPI</code> <code>CLIP</code> <code>YOLOX</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>☁️ <a href="https://github.com/Yugal810/CloudNest">CloudNest</a></h3>
      <p>A cloud drive that cuts files into 1 MB chunks, spreads them across storage nodes on S3 and rebuilds them on download. Has private accounts and share links that expire.</p>
      <p><code>React</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>AWS S3</code> <code>JWT</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎙️ <a href="https://github.com/Yugal810/Think">Think</a></h3>
      <p>Hold a key and talk to your Windows PC in English or Hinglish. It reads the screen, works one step at a time and asks before it acts.</p>
      <p><code>Python</code> <code>PySide6</code> <code>Whisper</code> <code>LLM APIs</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>🛰️ <a href="https://github.com/Yugal810/Stowage-Management-System">Space Station Stowage</a></h3>
      <p>Decides where cargo should go on a space station, how to get it back out, and what to send home as waste.</p>
      <p><code>Python</code> <code>FastAPI</code> <code>SQLAlchemy</code> <code>NumPy</code></p>
    </td>
  </tr>
</table>

<details>
<summary><b>How Video RAG finds a moment</b></summary>

```mermaid
flowchart LR
    V[CCTV video] --> M[Keep frames with movement]
    M --> Y[YOLOX finds people, vehicles, bags]
    Y --> C[CLIP turns each one into a vector]
    C --> D[(Index)]
    U[Your search] --> J[Spring Boot API]
    J --> P[Python AI service]
    D --> P
    P --> R[Timestamps and playback]
```

</details>

## 🧰 Toolbox

**Languages**

![Java](https://img.shields.io/badge/Java-E76F00?logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-025E8C)

**Backend and web**

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-404D59?logo=express&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white)

**Data and cloud**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white) ![AWS S3](https://img.shields.io/badge/AWS%20S3-569A31) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

**AI**

![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-005CED?logo=onnx&logoColor=white) ![CLIP](https://img.shields.io/badge/CLIP-image%20search-444444) ![YOLOX](https://img.shields.io/badge/YOLOX-object%20detection-444444) ![Whisper](https://img.shields.io/badge/Whisper-speech%20to%20text-444444)

## 🏆 Milestones

- 🛰️ **Top 10** in the National Space Hackathon organized by IIT Delhi
- ☁️ [Oracle Cloud Infrastructure 2025 Certified AI Foundations Associate](https://catalog-education.oracle.com/pls/certview/sharebadge?id=5CC4DC54023B97D2B8C545BFD0675125608CEF576B42609EDACE7329F3906D7C)
- ☕ [Java: Linear Data Structures and Trees](https://coursera.org/share/77db768ff25faa7f425e716cd3bb6856), Coursera

<p align="center">
  <a href="https://leetcode.com/u/yugal_081/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://leetcard.jacoblin.cool/yugal_081?theme=dark&font=Nunito" />
      <img src="https://leetcard.jacoblin.cool/yugal_081?theme=light&font=Nunito" alt="LeetCode problems solved" />
    </picture>
  </a>
</p>

<p align="center">Building something with a hard backend problem in it? <a href="https://www.linkedin.com/in/yugal-sonparate">Say hi on LinkedIn.</a></p>
