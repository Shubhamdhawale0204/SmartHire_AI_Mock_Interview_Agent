# SmartHire AI Mock Interview Agent

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![Ollama](https://img.shields.io/badge/LLM-Ollama%20%7C%20Llama3-black)
![Status](https://img.shields.io/badge/Interface-CLI%20Text--Based-success)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

A text-based **AI Mock Interview Agent** powered by a local **Llama 3** model through **Ollama**. It conducts full or topic-wise technical interviews, evaluates answers using structured prompt engineering, extracts numerical scores, tracks interview history in memory, and automatically generates timestamped performance reports—completely offline with no API keys required.

---

## Features

- **Two Interview Modes:** Choose between a **Full Interview** across all topics or a **Topic-wise Interview**.
- **Local LLM Evaluation:** Uses **Ollama (`llama3`)** to evaluate every answer on technical correctness, missing points, improved phrasing, and practical interview tips.
- **Automated Score Extraction:** Parses numerical scores (`0–10`) from LLM feedback to compute total and average performance.
- **Interview Memory:** Stores every question, answer, evaluation, and score in session history (`self.history`).
- **Automated Report Generation:** Saves a detailed, timestamped `.txt` interview report inside the `reports/` folder with overall performance grading and question-by-question analysis.
- **Graceful Error Handling:** Detects when Ollama or `llama3` is unavailable and provides clear troubleshooting steps.

---

## Topics Covered

| # | Topic | Sample Focus |
| :-: | :--- | :--- |
| 1 | Python | List vs. tuple vs. set |
| 2 | OOP | Four pillars of Object-Oriented Programming |
| 3 | Machine Learning | Supervised vs. unsupervised learning |
| 4 | Deep Learning | Role of activation functions in neural networks |
| 5 | Transformer | Self-attention mechanism |
| 6 | LLM | Large Language Models |
| 7 | RAG | Retrieval-Augmented Generation |
| 8 | AI Agent | AI Agents vs. chatbots |

---

## Architecture Flow

```mermaid
flowchart TD
    A[Start main.py & Enter Student Name] --> B{Select Interview Mode}
    B -->|1| C[Full Interview - All Topics]
    B -->|2| D[Topic-wise Interview]
    C --> E[Load Question from questions.py]
    D --> E
    E --> F[Accept Student Text Answer]
    F --> G[Build Structured Evaluation Prompt]
    G --> H["Send Prompt to Local Llama 3 (Ollama API)"]
    H --> I[Extract Score 0-10 & Save to History]
    I --> J{Continue?}
    J -->|Yes| E
    J -->|No / Completed| K[Generate Final Performance Report]
    K --> L["Save Timestamped Report to reports/"]
```

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Language | Python 3.9+ |
| Local LLM Runtime | Ollama (`llama3`) |
| HTTP Client | `requests` |
| Standard Libraries | `os`, `datetime` |

---

## Prerequisites

1. **Python 3.9+** installed on your machine.
2. **[Ollama](https://ollama.com/)** installed locally.
3. Download the `llama3` model:
   ```bash
   ollama pull llama3
   ```

---

## Installation & Usage

### 1. Clone the repository
```bash
git clone https://github.com/Shubhamdhawale0204/SmartHire_AI_Mock_Interview_Agent.git
cd SmartHire_AI_Mock_Interview_Agent
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Start Ollama with Llama 3
Make sure Ollama is running (in a separate terminal if needed):
```bash
ollama run llama3
```

### 4. Run the AI Mock Interview Agent
```bash
python3 main.py
```

Enter your name, choose **Full Interview** or **Topic-wise Interview**, answer each question, and review your generated report saved in `reports/`.

---

## Project Structure

```text
SmartHire_AI_Mock_Interview_Agent/
├── main.py              # CLI entry point, menu, and interview loop
├── interview_agent.py   # MockInterviewAgent class (prompting, scoring, history, summary)
├── llm_engine.py        # Ollama API integration for local Llama 3 inference
├── questions.py         # Question bank organized by technical topic
├── report_generator.py  # Saves timestamped interview reports to reports/
├── requirements.txt     # Python dependencies (requests)
├── .gitignore           # Excludes caches and generated reports
├── LICENSE              # MIT License
└── README.md            # Project documentation
```

---

## Future Enhancements

- Add dynamic follow-up questions based on previous answers.
- Expand the question bank with difficulty levels (Easy / Medium / Hard).
- Export interview reports to PDF or JSON in addition to `.txt`.
- Add a Streamlit or web UI option and voice input/output support.

---

## Author

**Shubham Sachin Dhawale**
Date: 29/10/2026

## License

This project is licensed under the [MIT License](LICENSE).
