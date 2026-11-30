
<div align="center">

# Hi, I'm Utkarsh Choudhary 👋

### Research Fellow at CVIT, IIIT Hyderabad

**Computer Vision · Vision-Language Models · Multimodal AI · LLMs**

<img src="https://user-images.githubusercontent.com/74038190/212741999-016fddbd-617a-4448-8042-0ecf907aea25.gif" width="700"/>

</div>

---

<div align="center">

![GitHub followers](https://img.shields.io/github/followers/Darwingamer01?label=Followers&style=social)
![GitHub stars](https://img.shields.io/github/stars/Darwingamer01?style=social)
![Profile Views](https://komarev.com/ghpvc/?username=Darwingamer01&label=Profile+Views&color=0e75b6)

</div>

---

## About

I'm a Research Fellow at **CVIT, IIIT Hyderabad**, working under **Prof. C. V. Jawahar**.

My current work is in Computer Vision and Vision-Language Models. I work on visual question answering, evaluate different models, fine-tune them for specific tasks, and study how reliably they understand images and videos. I also work with road-scene data, combining visual information with sources such as GPS and motion sensors.

Before joining CVIT, I was a Software Developer Intern at **PGAGI**, where I worked on web applications, backend services, and AI-based search features. I also worked as a Front-End Intern at **Healthy Enough**.

Outside research, I build projects around AI infrastructure, information retrieval, and software development.

---

## What I Work With

<div align="center">

<img src="https://skillicons.dev/icons?i=python,cpp,js,ts,react,nextjs,nodejs,fastapi,docker,postgres,mongodb,redis,git,github,linux"/>

<br/><br/>

<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge"/>
<img src="https://img.shields.io/badge/FAISS-00599C?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Qdrant-EF5B25?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Weaviate-00C7B7?style=for-the-badge"/>
<img src="https://img.shields.io/badge/vLLM-111111?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Ollama-111111?style=for-the-badge"/>

</div>

---

## Current Research

At CVIT, I work on evaluating and adapting vision-language models for visual question answering, with a focus on road-scene understanding.

Some of the work I've been involved in:

- Tested four vision-language models across open-ended, multiple-choice, multi-hop, and hybrid question-answering formats.
- Worked with six datasets containing more than 7,000 images.
- Validated 18,263 question-answer pairs across 3,984 frames using model-based checks and human review.
- Built a 985-node knowledge graph and connected it to a retrieval system. In pilot tests, this reduced the measured hallucination rate from 81.4% to 15%.
- Evaluated four VLMs and fine-tuned three using QLoRA. On a test set of 379 frames, accuracy improved from 75% to 93%, while the measured hallucination rate dropped from 28% to 8%.
- Worked on a pipeline that combines video, GPS, motion sensor data, and estimated scene depth to study road conditions and potential collision risks.
- Built a web dashboard using React, Fastify, and Leaflet to review videos and question-answering results.

**Areas of interest:** Computer Vision, Deep Learning, Vision-Language Models, Visual Question Answering, Multimodal Learning, LLMs, and Information Retrieval.

---

## Experience

### Research Fellow | CVIT, IIIT Hyderabad
**June 2026 – Present**

Working under Prof. C. V. Jawahar on Computer Vision and Vision-Language Models.

- Building and evaluating visual question-answering pipelines.
- Testing and fine-tuning vision-language models on road-scene datasets.
- Working with image and video datasets, question-answer pairs, and model evaluation.
- Exploring ways to use external knowledge to improve the reliability of model responses.
- Working with video, GPS, and motion sensor data for road-scene analysis.

### Software Developer Intern | PGAGI
**September 2025 – May 2026**

Worked on client projects and the Toingg platform.

- Built web application features using React, Next.js, TypeScript, and Python.
- Developed backend services and APIs using FastAPI, Node.js, and Express.
- Worked on document search and retrieval features for AI-based applications.
- Reduced Largest Contentful Paint from 7.8 seconds to 1.2 seconds and improved the Lighthouse score from 74 to 96.
- Worked on backend improvements, deployment automation, and code reviews.

**Technologies:** Python, FastAPI, Node.js, React, Next.js, TypeScript, PostgreSQL.

### Front-End Intern | Healthy Enough
**May 2025 – August 2025**

- Improved existing React components and website performance.
- Used lazy loading and other frontend improvements to raise the Lighthouse score from 72 to 96.
- Worked on responsive layouts, deployment automation, and monitoring.

**Technologies:** React, JavaScript, Tailwind CSS, CI/CD.

---

## Featured Projects

### InfraCore | AI Infrastructure Engine

A project exploring the components behind retrieval, model inference, evaluation, and multimodal AI applications.

**[GitHub Repository](https://github.com/Darwingamer01/InfraCore-Deep-AI-Infrastructure-Engine)**

- Hybrid search using dense retrieval, BM25, and Reciprocal Rank Fusion.
- Support for Qdrant, pgvector, and Weaviate.
- RAG pipelines and ReAct-based agents.
- Model inference using Ollama and vLLM.
- Multimodal retrieval using CLIP and BLIP.
- Monitoring with Prometheus.
- Automated tests with Pytest.

**Benchmarking:** Tested Qdrant retrieval on 100,000 synthetic vectors. Recall@10 increased from 19.8% to 99.6% by changing the search configuration, with a corresponding reduction in queries per second.

**Technologies:** Python, FastAPI, Qdrant, pgvector, Weaviate, Docker, Ollama, vLLM, Prometheus.

---

### Plagiarism Similarity Detection

A plagiarism detection application that uses text embeddings and vector search to find similar content, including paraphrased text.

**[Live Demo](https://www.plagiarism-detector.in/) · [GitHub Repository](https://github.com/Darwingamer01/Plagiarism-Similarity-Detection-)**

- Text similarity using Sentence Transformers.
- FAISS for vector search.
- DistilBERT, KeyBERT, and DistilBART for text processing.
- FastAPI backend with a React and TypeScript frontend.
- Tested on a small document set, with 99.2% accuracy on verbatim matches and 87.4% on paraphrased matches.

**Technologies:** React, TypeScript, Python, FastAPI, FAISS, PostgreSQL, Redis, Docker.

---

### IntelAI | Multimodal AI Assistant

A conversational assistant built using the Gemini API, with support for text and image inputs.

**[GitHub Repository](https://github.com/Darwingamer01/intelai)**

- Text and image-based conversations.
- Gemini API integration.
- Conversational memory.
- Chat interface built with Next.js.

**Technologies:** Next.js, TypeScript, Gemini API, Tailwind CSS.

---

### MeetPro | Video Conferencing

A video conferencing and collaboration application with real-time messaging.

**[Live Demo](https://meetpro-siser-pratap.vercel.app/) · [GitHub Repository](https://github.com/Darwingamer01/meetPro)**

- Video conferencing and real-time communication.
- WebSocket-based messaging.
- User authentication.
- Backend built with Node.js and Express.

**Technologies:** Next.js, Node.js, Express, Socket.IO, Docker.

---

### Other Projects

- **[Personalized Content Dashboard](https://github.com/Darwingamer01/personalized-content-dashboard)** · [Live Demo](https://personalized-content-dashboard-2st6oax61.vercel.app/)
- **[Libro – Book Management System](https://github.com/Darwingamer01/libro-book-management-)**
- **[Restaurant Management System](https://github.com/Darwingamer01/Restaurant-MERN)**
- **[Cafe Management System](https://github.com/Darwingamer01/Cafe-Management-System)**

---

## GitHub Activity

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Darwingamer01&theme=tokyonight"/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Darwingamer01&theme=tokyo-night&hide_border=true"/>

</div>

---

## Connect

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.utkarsh-choudhary.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/utkarsh-choudhary-999965289/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Darwingamer01)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:utkarsh11980@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1rlys7wYYYH1vXRDGx6oPpo9aFk7rObcY/view?usp=sharing)

</div>

---

<div align="center">

**Research · Engineering · Open Source**

</div>
