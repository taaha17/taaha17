# Taha Asif

Student Research Engineer at the [Centre for Assistive Technology Rhine-Ruhr (ZAT)](https://zat.nrw/) until Dec 2026 · B.Sc. Infotronic Systems Engineering at [Rhine-Waal University of Applied Sciences](https://www.hochschule-rhein-waal.de/)

I build desktop and web software, real-time sensor pipelines, and local AI tools that keep user data private on the machine.

[**bytaha.me**](https://bytaha.me) · [**CV (EN)**](https://bytaha.me/Taha_Asif_CV_EN.pdf) · [**CV (DE)**](https://bytaha.me/Taha_Asif_Lebenslauf.pdf) · [**LinkedIn**](https://www.linkedin.com/in/taha-asif17/) · [tahasif.1701@gmail.com](mailto:tahasif.1701@gmail.com)

---

## Publication

**[ADHD by Design: Expert Co-Design and Prototype Development Towards a Pro-Adaptive Reading Support System](https://doi.org/10.18420/muc2026-mci-ws107-312)**  
H. Ashfaque, **T. Asif**, A. F. Krause, N. Wild-Wall, C. Ressel, K. Kannen · *Mensch und Computer 2026 (GI Digital Library)* · [`doi:10.18420/muc2026-mci-ws107-312`](https://doi.org/10.18420/muc2026-mci-ws107-312)

## Selected Work

### ADHD Reading Assistant · *ZAT Rhine-Ruhr* *(Private repo · [2-min demo](https://bytaha.me/adhd-demo.mp4) · [paper](https://doi.org/10.18420/muc2026-mci-ws107-312))*
Desktop reading app for adults with ADHD in Python and PySide6/Qt. Automatically adjusts visual reading aids across five support levels based on reading speed and session time, streams live Tobii eye-tracking over Lab Streaming Layer, runs read-aloud audio in a separate background text-to-speech service, and parses PDFs/EPUBs offline for local LLM assistance. Accompanies our MuC 2026 paper (co-design SUS score **88.50**, N = 5).  
`Python` · `PySide6/Qt` · `Tobii Eye-Tracking` · `Lab Streaming Layer` · `Ollama` · `ChromaDB` · `Docling`

### HexiLexi — AI Vocabulary Companion · *Project Lead & Lead Dev* *(Private repo · [live on STREEN](https://streen-app.ais-lab.de/) · [report PDF](https://bytaha.me/hexilexi-paper.pdf) · [poster PDF](https://bytaha.me/hexilexi-poster.pdf))*
German vocabulary learning module in React and TypeScript for 8-to-10-year-olds inside Rhine-Waal's live STREEN classroom platform. Splits slow 30–45 s prompts into a two-step local Ollama (Gemma 3:12b) pipeline with browser-side typo-tolerant grading, German voice input, and request queuing. Tested across 4 classroom sessions in 2 primary schools (N = 38).  
`React` · `TypeScript` · `Ollama (Gemma 3:12b)` · `Ant Design`

### [Movella DOT → LSL Pipeline](https://github.com/taaha17/movella-dot-lsl-pipeline) · *Open-Source Maintainer*
Streams 16 channels per sensor at 30 Hz from Movella Xsens DOT wearable motion sensors over Bluetooth Low Energy into Lab Streaming Layer, with live dashboards, a 3D browser viewer, and Ubuntu/Windows setup guides.  
`Python` · `BLE` · `Lab Streaming Layer` · `NumPy` · `uv`

### [Zero — Local RAG Academic Advisor](https://github.com/taaha17/hsrw-rag-chatbot)
Offline chatbot that answers students' timetable and module questions from 109 pages of university PDFs. It routes each question to timetable data parsed from the PDFs or to hybrid keyword (BM25) and vector (ChromaDB) search, answered by Llama 3.2 on Ollama. Routing accuracy rose from 70% to 90% on a 40-question blind test set; 71 pytest tests, Ruff and a Docker build run in GitHub Actions CI.  
`Python` · `LangChain` · `ChromaDB` · `Ollama` · `BM25` · `Gradio` · `pytest` · `Docker` · `GitHub Actions`

### [GamesLedger — Full-Stack Game Library](https://github.com/taaha17/games-ledger)
Game library and review app: search any game through the IGDB API, track it with one of four statuses, rate, review and favorite it, and share a public profile whose stats (status counts, average rating, top genres) are computed in SQL. A validated REST API with filtering, sorting and pagination checks every write against the signed-in user. 48 tests, 20 of them against real PostgreSQL, plus lint, typecheck, build and a Docker smoke test in GitHub Actions CI.  
`TypeScript` · `Next.js` · `React` · `PostgreSQL` · `Prisma` · `Clerk` · `zod` · `Vitest` · `Docker`

## Stack

| Area | Tools |
|---|---|
| **Programming** | Python, TypeScript, JavaScript, SQL, Java |
| **AI & Search** | Ollama, RAG, ChromaDB, LangChain, BM25, Docling, PyMuPDF4LLM |
| **Web & Data** | React, Next.js, PostgreSQL, Prisma, Gradio, Tailwind CSS, Ant Design |
| **Desktop & Sensors** | PySide6/Qt, Pygame, Tobii Eye-Tracking, Lab Streaming Layer (LSL), BLE |
| **Testing & Tools** | pytest, Vitest, GitHub Actions, Docker, Git, Linux (Ubuntu), uv |
