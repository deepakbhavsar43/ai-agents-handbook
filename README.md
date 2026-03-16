# LangChain vs. LangGraph vs. Deep Agents

## Overview

This repository contains tutorials and examples showcasing three key frameworks for building AI applications with Large Language Models (LLMs). Here's how they compare:

---

## 1. LangChain

**What it is:** A framework for building applications with LLMs through composable, reusable components.

### Key Features
- **Chains & Prompts:** Easily compose prompts, models, and output parsers into reusable pipelines.
- **Agents:** Built-in agent framework for reasoning and tool use.
- **Memory:** Simple conversation memory management and context tracking.
- **Integrations:** Extensive integrations with LLM providers (OpenAI, Anthropic, Hugging Face, etc.).
- **Observability:** Works seamlessly with LangSmith for tracing and debugging.

### Best For
- Quick prototyping of LLM applications
- Building RAG (Retrieval-Augmented Generation) pipelines
- Simple chatbots and Q&A systems
- Teams wanting rich ecosystem of community tools

### Example Use Case
```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are helpful."),
    ("user", "{input}")
])
model = ChatOpenAI()
chain = prompt | model
chain.invoke({"input": "What is LangChain?"})
```

---

## 2. LangGraph

**What it is:** A framework for building stateful, multi-actor applications using LLMs. Built on top of LangChain, it excels at workflows with explicit control flow.

### Key Features
- **State Machines:** Define workflows as explicit state graphs with nodes and edges.
- **Deterministic Control:** Unlike agents, you control exactly how the workflow progresses.
- **Cycles & Loops:** Native support for iterative refinement, loops, and complex decision trees.
- **Checkpointing:** Built-in persistence of execution state for resumable workflows.
- **Tool Calling:** Structured tool integration with automatic validation.
- **Human-in-the-Loop:** Pause execution and wait for human feedback at any step.

### Best For
- Complex multi-step workflows
- Applications requiring explicit control and determinism
- Agentic loops with iterative refinement
- Production systems needing state persistence and resumability
- Teams building sophisticated LLM applications

### Example Use Case
```python
from langgraph.graph import StateGraph
from langchain_openai import ChatOpenAI

# Define a state graph
graph = StateGraph(State)
graph.add_node("retrieve", retrieve_docs)
graph.add_node("answer", generate_answer)
graph.add_edge("retrieve", "answer")
graph.set_entry_point("retrieve")

# Compile and run
runnable = graph.compile()
result = runnable.invoke({"question": "What is LangGraph?"})
```

---

## 3. Deep Agents

**What it is:** An emerging framework focused on building deeply intelligent, self-improving agents that reason, learn, and adapt over time.

### Key Features
- **Deep Reasoning:** Support for complex multi-step reasoning and reflection.
- **Self-Improvement:** Agents that learn from outcomes and refine strategies.
- **Dynamic Tool Discovery:** Automatically discover and compose available tools.
- **Context Awareness:** Rich understanding of domain-specific knowledge and constraints.
- **Scalable Reasoning:** Handle complex problems requiring extended thought.

### Best For
- Research and advanced AI applications
- Problems requiring deep reasoning and multi-step planning
- Autonomous agents that improve over time
- Complex problem-solving with minimal human guidance
- Innovation-focused teams exploring agent frontiers

---

## Side-by-Side Comparison

| Feature | LangChain | LangGraph | Deep Agents |
|---------|-----------|-----------|------------|
| **Ease of Use** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Control Flow** | Implicit (composable) | Explicit (graph-based) | Reasoning-based |
| **State Management** | Basic memory | Full checkpointing | Learning & adaptation |
| **Tool Integration** | Built-in | Native with validation | Dynamic discovery |
| **Production Ready** | ✅ Yes | ✅ Yes | 🔄 Emerging |
| **Learning Curve** | Low | Medium | High |
| **Best for Prototypes** | ✅ Yes | Limited | No |
| **Best for Production** | ✅ Yes | ✅ Yes | 🔄 Partial |

---

## When to Use Each

### Use **LangChain** if:
- You're building a simple chatbot or RAG system
- You need quick prototyping and MVP development
- You want to leverage a large ecosystem of integrations
- Your workflow is primarily linear with minimal branching

### Use **LangGraph** if:
- Your workflow has complex, multi-branching logic
- You need explicit control over execution paths
- You require state persistence and resumability
- You're building production systems that need reliability
- You have iterative loops or approval workflows

### Use **Deep Agents** if:
- You're exploring advanced agent research
- Your problem requires genuine multi-step reasoning
- You want agents that improve and adapt dynamically
- You're in a research or innovation-focused setting
- You have domain expertise to guide agent development

---

## In This Repository

### LangChain Tutorials (`langchain/` folder)

**LangSmith Tracing & Observability:**
- `langchain-tracing.ipynb` - Basics of enabling LangSmith tracing with environment variables
- `langchain-metadata-and-tag-tracing.ipynb` - Attaching metadata and tags at model, chain, and invocation levels
- `langchain-tracing-rag-tutorial.ipynb` - End-to-end RAG pipeline with trace instrumentation
- `interoperablity_between_langchain_langsmith.ipynb` - Integration patterns between LangChain and LangSmith

<!-- **Example Applications:**
- `app.py` - Simple LangChain application example
- `huggingface_model.py` - Local LLM setup using Hugging Face transformers with LangChain wrapper -->

### LangGraph Tutorials (Coming Soon)

Coming soon: Examples demonstrating state graphs, multi-step workflows, and deterministic control flow.

---

## Getting Started

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure your environment:**
   - Set up your Azure OpenAI credentials in a `.env` file:
     ```
     AZURE_OPENAI_API_KEY=<your-key>
     AZURE_OPENAI_ENDPOINT=<your-endpoint>
     AZURE_OPENAI_API_VERSION=2024-02-01
     AZURE_OPENAI_DEPLOYMENT=<your-deployment>
     ```
   - (Optional) Enable LangSmith tracing:
     ```
     LANGCHAIN_TRACING_V2=true
     LANGCHAIN_API_KEY=<your-langsmith-key>
     LANGCHAIN_PROJECT=<project-name>
     ```

3. **Run examples:**
   - Jupyter notebooks: Open notebooks in the `langchain/` folder
   - Python scripts: `python app.py` or `python huggingface_model.py`

---

Each tutorial demonstrates real-world patterns, best practices, and observability techniques for production-grade LLM applications.
