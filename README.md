```markdown
# 🤖 Agentic Research Suite

A **multi-agent autonomous research system** powered by **OpenAI’s latest Agent SDK**.  
This suite simulates a complete, end-to-end research pipeline — from planning intelligent searches to conducting deep web research, synthesizing structured long-form reports, and sending final outputs via email — **all automatically**.

---

## 🚀 Overview

**Agentic Research Suite** is designed to automate the process of research and reporting using AI agents.  
It orchestrates multiple specialized agents to handle different stages of the research workflow, allowing fully autonomous, hands-free knowledge generation.

### Core Workflow
1. **Planner Agent** – Defines multiple purposeful search queries using structured Pydantic outputs.  
2. **Search Agent** – Conducts optimized web searches via OpenAI’s WebSearchTool.  
3. **Writer Agent** – Synthesizes and formats long-form markdown research reports.  
4. **Email Agent** – Sends final HTML-formatted reports using SendGrid.  
5. **Research Manager** – Orchestrates communication and task flow across all agents.

---

## 🧩 Features

- 🔍 **Search Agent:** Performs low-context, cost-efficient web searches using `WebSearchTool`.  
- 🧠 **Planner Agent:** Creates structured and focused search strategies using `Pydantic` models.  
- ✍️ **Writer Agent:** Generates detailed, structured markdown reports with summaries and suggested follow-up topics.  
- 📧 **Email Agent:** Formats and sends reports via **SendGrid**, supporting HTML output.  
- 🪄 **Research Manager:** Coordinates the workflow between agents, enabling customizable pipelines.  

---

## 🗂️ File Structure

```

├── deep_research.py       # Main orchestrator to plan, search, write, and email reports
├── planner_agent.py       # Agent for generating structured search plans
├── search_agent.py        # Agent for conducting optimized web searches
├── writer_agent.py        # Agent for creating markdown-based research reports
├── email_agent.py         # Agent for formatting and sending HTML emails
├── research_manager.py    # Optional research coordinator for UI or workflow logic
├── requirements.txt       # Python dependencies

````

---

## ⚙️ Installation

### Prerequisites
- Python 3.10 or later  
- OpenAI API Key  
- SendGrid API Key (for email functionality)

### Setup

```bash
# Clone the repository
git clone https://github.com/<your-username>/agentic-research-suite.git
cd agentic-research-suite

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate  # (Linux/Mac)
venv\Scripts\activate     # (Windows)

# Install dependencies
pip install -r requirements.txt
````

### Environment Variables

Create a `.env` file in the project root and add your credentials:

```bash
OPENAI_API_KEY=your_openai_api_key
SENDGRID_API_KEY=your_sendgrid_api_key
EMAIL_SENDER=your_email@example.com
EMAIL_RECEIVER=recipient@example.com
```

---

## ▶️ Usage

Run the autonomous research pipeline:

```bash
python deep_research.py
```

You can configure topics, agent parameters, or reporting details directly in the `deep_research.py` or `research_manager.py` files.

The system will:

1. Plan and generate relevant search queries
2. Perform web searches
3. Synthesize a full markdown report
4. Email the results to the specified address

---

## 💼 Commercial Impact

**Agentic Research Suite** can power a range of real-world applications:

* 📊 Business intelligence and competitive analysis
* 🔎 Trend detection and market research
* 🎓 Academic literature summarization
* 🧩 Automated content creation pipelines
* 📰 News aggregation and synthesis systems

---

## 🧠 Tech Stack

* **OpenAI Agent SDK** – Multi-agent orchestration
* **Pydantic** – Structured output validation
* **SendGrid** – Email automation
* **Python 3.10+** – Core language
* **Markdown + HTML** – Report formatting

---

## 🤝 Contributing

Contributions are welcome!
If you’d like to enhance agents, add integrations, or improve automation, please fork the repository and submit a pull request.

---

## 🪪 License

This project is licensed under the **MIT License** – see the [LICENSE](./LICENSE) file for details.

---

## 🌐 Author

**Muhammad Rafay Ali**
AI Engineer | Machine Learning & Autonomous Systems Developer
📧 [m.rafayali@outlook.com](mailto:m.rafayali@outlook.com)
🔗 [GitHub](https://github.com/m-rafayali) • [LinkedIn](https://linkedin.com/in/m-rafayali) • [Hugging Face](https://huggingface.co/m-rafayali)
