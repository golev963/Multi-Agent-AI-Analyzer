# 🤖 Multi-Agent AI Analyzer

Local **Multi-Agent AI Research & Website Analysis System** powered by **Ollama, LangChain, ChromaDB and Streamlit**.

This project demonstrates how to build a **multi-agent AI architecture** where specialized agents collaborate to analyze websites or research topics and produce structured reports.

The system runs **fully locally** using Ollama — no paid APIs required.

---

# 🚀 Features

• Multi-Agent Architecture  
• Website Analysis  
• Topic Research System  
• Vector Database Knowledge Retrieval  
• Structured AI Reports  
• Local LLM via Ollama  
• Streamlit UI  

The system can analyze:

- Websites
- Business models
- Market positioning
- AI ecosystems
- Research topics

Example queries:

```
https://stripe.com
Who are Stripe's target customers?
Analyze the AI agent ecosystem
https://vercel.com
```

---

# 🧠 Multi-Agent Architecture

The system uses multiple specialized AI agents that collaborate through an orchestrator.

```
User Input
   │
   ▼
Orchestrator Agent
   │
   ├── Research Agent
   │       Scrapes website or collects topic data
   │
   ├── Retrieval Agent
   │       Stores and retrieves knowledge using ChromaDB
   │
   ├── Analyst Agent
   │       Analyzes data and extracts insights
   │
   └── Writer Agent
           Generates the final structured report
```

Pipeline flow:

```
User Query
   ↓
Website Scraping / Topic Research
   ↓
Vector Storage (ChromaDB)
   ↓
Context Retrieval
   ↓
AI Analysis
   ↓
Final Report Generation
```

---

# 🧱 Tech Stack

Python  
Ollama  
LangChain  
ChromaDB  
Streamlit  
BeautifulSoup  
Requests  
Pydantic  

Local LLM Models Supported:

```
qwen2.5
llama3
deepseek
codegemma
```

Recommended model:

```
qwen2.5:latest
```

---

# 📂 Project Structure

```
multi-agent-ai-analyzer
│
├── agents
│   ├── orchestrator.py
│   ├── research_agent.py
│   ├── retrieval_agent.py
│   ├── analyst_agent.py
│   └── writer_agent.py
│
├── tools
│   ├── web_scraper.py
│   └── vector_store.py
│
├── models
│   └── ollama_client.py
│
├── vector_db
│
├── app.py
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation

Clone the repository:

```
git clone https://github.com/yourusername/multi-agent-ai-analyzer.git

cd multi-agent-ai-analyzer
```

Create virtual environment:

```
python -m venv venv
```

Activate environment:

Windows

```
venv\Scripts\activate
```

Mac / Linux

```
source venv/bin/activate
```

Install dependencies:

```
pip install -r requirements.txt
```

---

# 🦙 Install Ollama

Download Ollama:

https://ollama.com

After installation run:

```
ollama serve
```

Pull the recommended model:

```
ollama pull qwen2.5
```

Optional models:

```
ollama pull llama3
ollama pull nomic-embed-text
```

Check installed models:

```
ollama list
```

---

# ▶️ Running the Project

Start the Streamlit app:

```
streamlit run app.py
```

Open browser:

```
http://localhost:8501
```

---

# 🔎 Example Usage

Website analysis:

```
https://stripe.com
```

AI ecosystem research:

```
Analyze the AI agent ecosystem
```

Startup analysis:

```
https://notion.so
Who are their target customers?
```

---

# 📊 Example Output

Example generated report:

```
Company Overview
Stripe is a financial infrastructure platform designed for online businesses.

Business Model
Stripe operates as a payment infrastructure provider offering APIs for developers.

Target Market
Startups, SaaS companies, e-commerce platforms and marketplaces.

Competitive Advantages
Developer-first APIs
Global payment infrastructure
Strong ecosystem integrations

Potential Risks
Competition from PayPal, Adyen and Square.
```

---

# 🧩 Agent Roles

### Orchestrator Agent

Coordinates all agents and defines task workflow.

Responsibilities:

- Understand user query
- Break task into steps
- Route tasks between agents

---

### Research Agent

Responsible for collecting data.

Capabilities:

- Website scraping
- Topic research
- Data extraction

---

### Retrieval Agent

Handles vector database operations.

Capabilities:

- Embedding generation
- Vector search
- Knowledge retrieval

---

### Analyst Agent

Analyzes collected information.

Capabilities:

- Identify business models
- Extract key insights
- Detect opportunities and risks

---

### Writer Agent

Produces the final structured report.

Capabilities:

- Summarization
- Report generation
- Structured output formatting

---

# 🧪 Example Multi-Agent Workflow

User input:

```
https://vercel.com
```

System execution:

```
[Orchestrator] Planning tasks
[Research Agent] Scraping website
[Retrieval Agent] Storing knowledge
[Analyst Agent] Extracting insights
[Writer Agent] Generating final report
```

Output:

```
Full business analysis report
```

---

# 🧠 Why This Project Matters

This project demonstrates key skills required for **AI / LLM Automation Engineer roles**:

- Multi-Agent AI systems
- LLM orchestration
- RAG architecture
- Vector databases
- Local LLM deployment
- AI automation pipelines

---

# 📸 Screenshots

Add screenshots of the UI here.

Example:

```
/assets/interface.png
/assets/report-example.png
```

---

# 🛠 Future Improvements

Planned upgrades:

- Autonomous web research
- Multi-page website crawling
- PDF report export
- Knowledge graph memory
- Long-term agent memory
- Multi-agent parallel execution

---

# 🤝 Contributing

Contributions are welcome.

Feel free to open issues or submit pull requests.

---

# 📜 License

MIT License

---

# ⭐ Support

If you like this project, consider giving it a ⭐ on GitHub.

---

# 👨‍💻 Author

Built as an **AI Engineering portfolio project** demonstrating multi-agent LLM systems using local models.