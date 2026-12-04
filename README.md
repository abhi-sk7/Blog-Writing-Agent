# ✍️ Blog Writing Agent

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![LangGraph](https://img.shields.io/badge/LangGraph-Agent%20Workflow-green)
![Tavily](https://img.shields.io/badge/Search-Tavily-orange)
![Status](https://img.shields.io/badge/Status-Learning%20Project-lightgrey)

An **agentic AI workflow** that takes a topic and produces a researched, well-structured blog post. The project is built incrementally: from a single-prompt writer, to an improved-prompt version, to a **research-backed agent** that searches the web with Tavily, and finally an **image-enabled** blog generator with a separate backend and frontend.

> **📌 Credits:** This project is based on the Blog Writing Agent tutorial by [CampusX](https://github.com/campusx-official/blog-writing-agent). I used it as a learning base to understand agent design with LangGraph. My own changes are documented in [What I Added](#-what-i-added).

---

## 📑 Table of Contents

1. [Overview](#-overview)
2. [Features](#-features)
3. [Architecture](#-architecture)
4. [Project Evolution](#-project-evolution)
5. [Project Structure](#-project-structure)
6. [Tech Stack](#-tech-stack)
7. [Setup and Installation](#-setup-and-installation)
8. [Usage](#-usage)
9. [Example Output](#-example-output)
10. [What I Added](#-what-i-added)
11. [Key Learnings](#-key-learnings)
12. [Limitations](#-limitations)
13. [Future Improvements](#-future-improvements)
14. [Acknowledgements](#-acknowledgements)

---

## 🔍 Overview

Writing a good blog needs planning, research and structure. A plain LLM prompt often produces generic or outdated content. This agent breaks the task into steps so that each step does one job well:

- **Plan** the outline for the topic
- **Research** current information from the web
- **Write** each section using the research
- **Refine** and format the final post
- **Illustrate** the post with images (optional)

## ✨ Features

- 📝 Generates a complete blog post from a single topic
- 🎯 Improved prompting for clear structure, tone and flow
- 🌐 Live web research using **Tavily** to ground content in real information
- 🖼️ Image support for blog posts
- 🧩 Modular design: agent logic (`bwa_backend.py`) is separate from the UI (`bwa_frontend.py`)
- 📓 Step-by-step notebooks that show how the agent improves at each stage

## 🏗️ Architecture

The agent is modelled as a graph of steps using **LangGraph**. Each node does one task and passes shared state to the next.

```mermaid
flowchart LR
    A[User Topic] --> B[Plan Outline]
    B --> C[Web Research<br/>Tavily]
    C --> D[Write Sections]
    D --> E[Review and Refine]
    E --> F{Add Images?}
    F -- Yes --> G[Generate / Insert Images]
    F -- No --> H[Final Blog Post]
    G --> H
```

> Note: update node names to match the exact nodes in `bwa_backend.py`.

## 📈 Project Evolution

The notebooks show how the agent was built up in stages:

| Stage | File | What changes |
|---|---|---|
| 1 | `1_bwa_basic.ipynb` | Basic blog writer with a single LLM prompt |
| 2 | `2_bwa_improved_prompting.ipynb` | Better prompts for structure, tone and quality |
| 3 | `3_bwa_research.ipynb` | Adds web research using Tavily |
| 4 | `4_bwa_research_fine_tuned.ipynb` | Refines research flow and output quality |
| 5 | `5_bwa_image.ipynb` | Adds image support to the blog |
| Final | `bwa_backend.py` + `bwa_frontend.py` | Production-style split of logic and UI |

## 📂 Project Structure

```
Blog-Writing-Agent/
│
├── 1_bwa_basic.ipynb                 # Stage 1: basic writer
├── 2_bwa_improved_prompting.ipynb    # Stage 2: improved prompts
├── 3_bwa_research.ipynb              # Stage 3: web research added
├── 4_bwa_research_fine_tuned.ipynb   # Stage 4: refined research flow
├── 5_bwa_image.ipynb                 # Stage 5: image support
├── tavily_test.ipynb                 # Tavily API quick test
│
├── bwa_backend.py                    # Final agent logic (LangGraph workflow)
├── bwa_frontend.py                   # Frontend UI
│
├── requirements.txt                  # Dependencies (add this)
├── .env.example                      # Sample environment variables (add this)
└── README.md
```

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| Agent Framework | LangGraph, LangChain |
| LLM | `<add: Gemini / OpenAI / other>` |
| Web Search | Tavily API |
| Frontend | `<add: Streamlit / Gradio>` |
| Notebooks | Jupyter |

## ⚙️ Setup and Installation

### Prerequisites
- Python 3.10 or higher
- An LLM API key
- A Tavily API key (free tier available at [tavily.com](https://tavily.com))

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/abhi-sk7/Blog-Writing-Agent.git
cd Blog-Writing-Agent
```

**2. Create a virtual environment**
```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file in the project root:
```
LLM_API_KEY=your_llm_api_key
TAVILY_API_KEY=your_tavily_api_key
```
> ⚠️ Never commit your `.env` file. Add it to `.gitignore`.

## ▶️ Usage

**Run the notebooks (to learn step by step):**
```bash
jupyter notebook
```
Open the notebooks in order, from `1_bwa_basic.ipynb` to `5_bwa_image.ipynb`.

**Run the full app:**
```bash
streamlit run bwa_frontend.py
```
> Change the command if your frontend uses a different framework.

Then enter a topic (for example, *"Introduction to RAG for beginners"*) and the agent generates the blog post.

## 🖼️ Example Output

| Input Topic | Output |
|---|---|
| `<e.g. Introduction to RAG>` | `<link or screenshot of generated blog>` |

`<Add a screenshot or GIF of the app here: ![Demo](assets/demo.png)>`

## 🚀 What I Added

> Fill this with your real changes. This is the most important section for recruiters.

- [ ] `<e.g. Replaced the LLM with Gemini and made the provider configurable>`
- [ ] `<e.g. Added Docker support for one-command setup>`
- [ ] `<e.g. Added a FastAPI endpoint to generate blogs via REST>`
- [ ] `<e.g. Added evaluation: scored output quality on 10 test topics>`
- [ ] `<e.g. Added error handling, retries and logging>`

## 🧠 Key Learnings

- Designing **stateful agent workflows** with LangGraph (state, nodes, edges)
- **Prompt engineering**: improving output quality through iterative prompt design
- Integrating **external tools** (web search) into an LLM pipeline
- Reducing outdated or hallucinated content by grounding in research
- Separating **agent logic from UI** for cleaner, reusable code

## ⚠️ Limitations

- Output quality depends on the LLM and search results
- Facts should be reviewed before publishing
- Image generation may need extra API credits
- Currently a single-user local app

## 🔮 Future Improvements

- [ ] Automatic fact-checking of generated content
- [ ] Support for multiple blog styles, tones and lengths
- [ ] SEO keyword and meta-description generation
- [ ] Export to Markdown / PDF / Word
- [ ] Docker and cloud deployment
- [ ] Evaluation framework for blog quality

## 🙏 Acknowledgements

- Original tutorial and base code: [CampusX](https://github.com/campusx-official/blog-writing-agent)
- [LangGraph](https://github.com/langchain-ai/langgraph) and [LangChain](https://github.com/langchain-ai/langchain)
- [Tavily](https://tavily.com) for the search API

## 📄 License

Add a license (for example MIT) only if the original repository permits reuse.

---

⭐ If you found this useful, consider starring the repo.
