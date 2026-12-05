<img src="https://github.com/farida596/farida596/blob/main/blue-violet-masthead.webp?raw=true" width="1200" alt="Farida Mohamed · Applied AI &amp; Machine Learning" />

I’m a Computer & Communication Engineering student at **Alexandria National University** (2028). I work on Python projects in applied machine learning, NLP, and LLM agents, with an emphasis on evaluating how models behave.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-2959C5?style=flat-square)](https://www.linkedin.com/in/farida-mohamed-5a68b4315/) [![All repositories](https://img.shields.io/badge/All%20repositories-6344B9?style=flat-square)](https://github.com/farida596?tab=repositories)

## Selected work

**[SmartSpend](https://github.com/farida596/smartspend-ai-agent)** · LLM agents & evaluation  
A personal-finance assistant that calls Python tools to analyze transactions, review budgets, and flag anomalies. The repo compares single-agent, supervisor, and swarm architectures against the same 11 prompts and records tool use and latency.

**[DistilBERT Sentiment Classification](https://github.com/farida596/sentiment-analysis-transformers)** · NLP & transfer learning  
Fine-tuned DistilBERT on SST-2 for binary sentiment classification with Hugging Face Transformers. The notebook follows the workflow from tokenization through evaluation.

**[FlyRank ML Internship](https://github.com/farida596/flyrank-ml-internship)** · Search & ranking  
Internship notebooks covering feature audits, baseline scoring, model training, and validation for content opportunity ranking.

### Inside SmartSpend

```mermaid
flowchart TD
    question["Finance question"] --> agent["Single agent · Supervisor · Swarm"]
    agent --> tools["Shared Python finance tools"]
    tools --> answer["Model writes the answer"]
    classDef inputOutput fill:#172757,stroke:#6c92ff,color:#eef2ff,stroke-width:2px;
    classDef orchestration fill:#382365,stroke:#a48aff,color:#f1ecff,stroke-width:2px;
    classDef computation fill:#242e70,stroke:#859aff,color:#eef2ff,stroke-width:2px;
    class question,answer inputOutput;
    class agent orchestration;
    class tools computation;
    linkStyle default stroke:#787dff,stroke-width:2px;
```

The orchestration changes across the three experiments. Each uses the same finance functions to calculate results.

## Experience

- **NTI, NLP Track** · Built text-processing and evaluation workflows, developed a chatbot, and deployed interactive prototypes with Streamlit.
- **FlyRank, Machine Learning Track** · Engineered features and compared models for scoring content opportunities.
- **CIB, Generative AI Intern** · Explored generative AI applications for banking and financial-services workflows.

**Tools** · Python, SQL, pandas, scikit-learn, PyTorch, Hugging Face Transformers, LangGraph, Streamlit
