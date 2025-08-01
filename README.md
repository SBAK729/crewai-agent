# 🧠 TheMarketingCrew – AI-Powered Marketing Automation with CrewAI

This project uses **CrewAI** to automate the creation and execution of a content marketing strategy using multiple AI agents and tasks. It leverages Google Gemini via `crewai`, and integrates tools like web scraping, file management, and search to generate high-quality marketing content for a specified product.

---

## 🚀 Features

- **Agent-Based Architecture**: Specialized AI agents (e.g., Head of Marketing, Blog Writer, SEO Specialist).
- **YAML-Driven Configuration**: Agents and tasks are defined in `config/agents.yaml` and `config/tasks.yaml`.
- **Content Creation Pipeline**: Includes market research, content calendar generation, post drafting, blog writing, and SEO optimization.
- **Structured Output**: Uses Pydantic models to generate structured JSON for each content piece.

---

## 📁 Project Structure

```

.
├── 5\_yaml.py                  # Main runner script
├── config/
│   ├── agents.yaml            # Agent definitions
│   └── tasks.yaml             # Task definitions
├── resources/
│   └── drafts/                # Output location for drafts
│       └── blogs/             # Blog-specific drafts
├── .env                       # Contains your environment variables (e.g., API keys)
├── README.md                  # This file

````

---

## 🧠 Agents

Each agent is defined via YAML and instantiated in Python using the CrewAI `@agent` decorator.

- **Head of Marketing**: Conducts market research and strategy.
- **Social Media Content Creator**: Drafts social content and scripts.
- **Blog Writer**: Researches and drafts blog posts.
- **SEO Specialist**: Optimizes written content for search engines.

---

## 📋 Tasks

Each task is paired with an agent and a YAML config:

- `market_research`
- `prepare_marketing_strategy`
- `create_content_calendar`
- `prepare_post_drafts`
- `prepare_scripts_for_reels`
- `content_research_for_blogs`
- `draft_blogs`
- `seo_optimization`

---

## 📦 Output Model

All content-generating tasks produce JSON output validated by this Pydantic model:

```python
class Content(BaseModel):
    content_type: str
    topic: str
    target_audience: str
    tags: List[str]
    content: str
````

---

## ✅ Prerequisites

* Python 3.8+
* API key for Gemini (`GOOGLE_API_KEY` set in `.env`)
* VS Code with Python extension (recommended)

---

## 🔧 Setup

1. **Clone the repository**

```bash
git clone <repo-url>
cd crewai-agent
```

2. **Create and activate a virtual environment**

```bash
python -m venv .venv
.venv\Scripts\activate  # on Windows
```

3. **Install dependencies**

```bash
uv pip install -r requirements.txt
```

4. **Set up `.env` file**

```env
GOOGLE_API_KEY=your_actual_api_key
```

5. **Run the crew**

```bash
python 5_yaml.py
```

---

## 📥 Example Input

```python
inputs = {
    "product_name": "AI Powered Excel Automation Tool",
    "target_audience": "Small and Medium Enterprises (SMEs)",
    "product_description": "A tool that automates repetitive tasks in Excel using AI, saving time and reducing errors.",
    "budget": "Rs. 50,000",
    "current_date": "2025-08-01"
}
```

---

## 📤 Example Output

Structured drafts and content files will be saved under:

```
resources/drafts/
resources/drafts/blogs/
```

---

## 📌 Notes

* You can modify the agents and tasks via the YAML config files in the `config/` directory.
* `output_json=Content` ensures all content-producing tasks validate against the same structure.

---

## 👨‍💻 Author

Built with 💡 using [CrewAI](https://github.com/joaomdmoura/crewai) and [Google Gemini](https://ai.google.dev/).
