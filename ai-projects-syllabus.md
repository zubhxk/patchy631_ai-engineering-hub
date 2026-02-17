# AI Learning-by-Doing Projects Syllabus

A structured, practical syllabus that maps the 93+ projects in the AI Engineering Hub into a progressive learning curriculum. Each module builds on the previous one, taking you from foundational concepts to production-grade AI systems.

---

## How to Use This Syllabus

- **Prerequisites** are listed per module. Complete them before starting.
- **Projects** within each module are ordered from simpler to more complex.
- **Capstone Projects** at the end of each module integrate the skills learned.
- **Estimated scope** is provided per project: `S` (small, 1-2 files), `M` (medium, 3-5 files), `L` (large, full application).

---

## Syllabus Overview

| Module | Topic | Projects | Level |
|--------|-------|----------|-------|
| 0 | Environment Setup & Tooling | 2 | Prerequisite |
| 1 | LLM Interfaces & Chat UIs | 7 | Beginner |
| 2 | Vision, OCR & Multimodal Basics | 6 | Beginner |
| 3 | RAG Fundamentals | 6 | Beginner |
| 4 | Advanced RAG Techniques | 7 | Intermediate |
| 5 | Multimodal RAG | 4 | Intermediate |
| 6 | Voice & Audio AI | 5 | Intermediate |
| 7 | AI Agents & Workflows | 8 | Intermediate |
| 8 | Multi-Agent Systems | 7 | Intermediate-Advanced |
| 9 | MCP (Model Context Protocol) | 10 | Intermediate-Advanced |
| 10 | Memory & Persistent Agents | 5 | Advanced |
| 11 | Model Evaluation & Comparison | 8 | Intermediate-Advanced |
| 12 | Fine-Tuning & Model Development | 3 | Advanced |
| 13 | Context Engineering | 2 | Advanced |
| 14 | Production Systems & Full-Stack AI | 4 | Advanced |

**Total: 84 curated projects across 15 modules**

---

## Module 0: Environment Setup & Tooling

> Get your local development environment ready for AI engineering.

### Prerequisites
- Python 3.10+
- Basic command-line familiarity

### Key Skills
- Python package management with `uv` and `pip`
- Running local LLMs with Ollama
- Working with Jupyter notebooks
- Streamlit basics for rapid UI prototyping

### Setup Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 0.1 | AI Engineering Roadmap | [ai-engineering-roadmap/](./ai-engineering-roadmap) | S | Orientation: full learning path, resources, and recommended external courses |
| 0.2 | HuggingFace Skills | [hugging-face-skills/](./hugging-face-skills) | M | HuggingFace ecosystem: Datasets, Model Trainer, Evaluation, CLI tools |

### Tooling Checklist
- [ ] Install Python 3.10+ and `uv` package manager
- [ ] Install and test Ollama with at least one model (`llama3.2`, `deepseek-r1`)
- [ ] Install Streamlit and run a hello-world app
- [ ] Set up API keys: OpenAI, Anthropic, Groq (free tiers available)
- [ ] Install Docker (required for several intermediate/advanced projects)

---

## Module 1: LLM Interfaces & Chat UIs

> Build your first AI applications — local chat interfaces with visible reasoning.

### Prerequisites
- Module 0 completed
- Ollama installed with at least one model

### Key Skills
- LLM API integration (OpenAI-compatible, Ollama)
- Streamlit and Chainlit for chat UIs
- Streaming responses
- Reasoning/thinking chain visualization

### Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 1.1 | Local ChatGPT (Llama) | [local-chatgpt/](./local-chatgpt) | S | Streamlit chat UI + Ollama integration, multimodal with Llama 3.2 Vision |
| 1.2 | Local ChatGPT (DeepSeek) | [local-chatgpt with DeepSeek/](./local-chatgpt%20with%20DeepSeek) | S | Chainlit UI framework + DeepSeek-R1 reasoning model |
| 1.3 | Local ChatGPT (Gemma 3) | [local-chatgpt with Gemma 3/](./local-chatgpt%20with%20Gemma%203) | S | Different model families, Gemma 3 capabilities |
| 1.4 | DeepSeek Thinking UI | [deepseek-thinking-ui/](./deepseek-thinking-ui) | S | Visible reasoning chains, chain-of-thought visualization |
| 1.5 | Qwen3 Thinking UI | [qwen3-thinking-ui/](./qwen3-thinking-ui) | S | Qwen3 model family, thinking mode toggle |
| 1.6 | GPT-OSS Thinking UI | [gpt-oss-thinking-ui/](./gpt-oss-thinking-ui) | S | OpenAI open-source model integration |
| 1.7 | Streaming AI Chatbot | [streaming-ai-chatbot/](./streaming-ai-chatbot) | M | Motia framework (TypeScript), real-time streaming architecture |

### Module 1 Checkpoint
After completing this module, you should be able to:
- Stand up a local chat interface with any LLM in under 30 minutes
- Swap between model providers (Ollama, OpenAI, Groq) with minimal code changes
- Implement streaming responses and reasoning visualization

---

## Module 2: Vision, OCR & Multimodal Basics

> Use vision-language models for real-world document and image understanding.

### Prerequisites
- Module 1 completed (comfortable with Streamlit + LLM APIs)

### Key Skills
- Vision-language models (VLMs)
- OCR pipelines
- Structured output extraction
- Image generation

### Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 2.1 | Llama OCR | [llama-ocr/](./llama-ocr) | S | Local OCR with Llama 3.2 Vision, Streamlit file upload |
| 2.2 | LaTeX OCR with Llama | [LaTeX-OCR-with-Llama/](./LaTeX-OCR-with-Llama) | S | Specialized OCR: equation images to LaTeX code |
| 2.3 | Gemma-3 OCR | [gemma3-ocr/](./gemma3-ocr) | S | Structured text extraction with different VLM |
| 2.4 | Qwen 2.5 VL OCR | [qwen-2.5VL-ocr/](./qwen-2.5VL-ocr) | S | Qwen VL model family, multimodal text extraction |
| 2.5 | Image Generation (Janus-Pro) | [imagegen-janus-pro/](./imagegen-janus-pro) | S | Local image generation with DeepSeek Janus-Pro 7B |
| 2.6 | Video RAG with Gemini | [video-rag-gemini/](./video-rag-gemini) | M | Video understanding, Gemini API, multimodal prompting |

### Module 2 Checkpoint
After completing this module, you should be able to:
- Build OCR applications using multiple VLM providers
- Extract structured data from documents and images
- Understand trade-offs between different vision-language models

---

## Module 3: RAG Fundamentals

> Master the core pattern of Retrieval-Augmented Generation.

### Prerequisites
- Module 1 completed
- Basic understanding of embeddings (vectors that represent text meaning)

### Key Skills
- Document ingestion and chunking
- Embedding models and vector databases
- Retrieval pipelines with LlamaIndex
- RAG evaluation basics

### Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 3.1 | Simple RAG Workflow | [simple-rag-workflow/](./simple-rag-workflow) | S | Core RAG with LlamaIndex + Ollama, includes evaluation notebook |
| 3.2 | Document Chat RAG | [document-chat-rag/](./document-chat-rag) | S | Chat with PDFs, self-hosted vector DB |
| 3.3 | GitHub RAG | [github-rag/](./github-rag) | S | RAG over code repositories, local + remote variants |
| 3.4 | ModernBERT RAG | [modernbert-rag/](./modernbert-rag) | S | Modern embedding models (ModernBERT) |
| 3.5 | Fastest RAG Stack | [fastest-rag-stack/](./fastest-rag-stack) | S | High-speed RAG: SambaNova + LlamaIndex + Qdrant |
| 3.6 | Llama 4 RAG | [llama-4-rag/](./llama-4-rag) | S | Latest model integration, LlamaIndex workflows |

### Core Concepts to Master
1. **Chunking strategies** — how document splitting affects retrieval quality
2. **Embedding models** — dense vs. sparse, model selection trade-offs
3. **Vector databases** — Qdrant, Milvus, and their APIs
4. **Retrieval metrics** — precision, recall, MRR (Mean Reciprocal Rank)

### Module 3 Checkpoint
After completing this module, you should be able to:
- Build a RAG pipeline from scratch using LlamaIndex
- Choose appropriate embedding models for different use cases
- Evaluate RAG quality with basic metrics

---

## Module 4: Advanced RAG Techniques

> Go beyond basic RAG with routing, correction, trust scoring, and performance optimization.

### Prerequisites
- Module 3 completed
- Familiarity with at least one vector database

### Key Skills
- ColBERT late-interaction retrieval
- Self-correcting RAG pipelines
- Hybrid routing (RAG + SQL)
- Trust and quality scoring
- Sub-15ms retrieval optimization

### Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 4.1 | ColBERT RAG | [colbert-rag/](./colbert-rag) | S | Late-interaction retrieval for better accuracy |
| 4.2 | RAG with Dockling | [rag-with-dockling/](./rag-with-dockling) | M | RAG over Excel files, IBM Docling for document parsing |
| 4.3 | Trustworthy RAG | [trustworthy-rag/](./trustworthy-rag) | M | TLM quality scoring, confidence-aware retrieval |
| 4.4 | Fastest RAG (Milvus + Groq) | [fastest-rag-milvus-groq/](./fastest-rag-milvus-groq) | S | Performance optimization, Milvus + Groq for speed |
| 4.5 | RAG SQL Router | [rag-sql-router/](./rag-sql-router) | M | Hybrid agent: routes queries between RAG and SQL |
| 4.6 | Chat with Code | [chat-with-code/](./chat-with-code) | M | Code-specific RAG with Qwen3-Coder |
| 4.7 | Corrective RAG | [corrective-rag/](./corrective-rag) | M | Self-correcting pipelines with fallback strategies |

### Module 4 Checkpoint
After completing this module, you should be able to:
- Design RAG systems that self-correct and route intelligently
- Optimize retrieval latency for production workloads
- Implement trust scoring to filter low-quality responses

---

## Module 5: Multimodal RAG

> Extend RAG to handle images, PDFs, audio, and video alongside text.

### Prerequisites
- Module 3 completed
- Module 2 helpful but not required

### Key Skills
- CLIP embeddings for image retrieval
- Multimodal document processing
- Audio-to-text pipelines integrated with RAG
- Cross-modal retrieval strategies

### Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 5.1 | Multi-Modal RAG | [multi-modal-rag/](./multi-modal-rag) | M | CLIP embeddings + multimodal prompting (2 notebooks) |
| 5.2 | DeepSeek Multimodal RAG | [deepseek-multimodal-RAG/](./deepseek-multimodal-RAG) | M | PDF multimodal RAG with DeepSeek Janus-Pro |
| 5.3 | ColiVara Website RAG | [Colivara-deepseek-website-RAG/](./Colivara-deepseek-website-RAG) | M | Website screenshot RAG with ColiVara + DeepSeek |
| 5.4 | Multimodal RAG (AssemblyAI) | [multimodal-rag-assemblyai/](./multimodal-rag-assemblyai) | L | Audio + vector DB + CrewAI, Docker deployment |

### Module 5 Checkpoint
After completing this module, you should be able to:
- Build RAG systems that handle text, images, and audio simultaneously
- Choose the right multimodal embedding strategy for your data
- Deploy multimodal RAG with Docker

---

## Module 6: Voice & Audio AI

> Build real-time voice agents and audio analysis pipelines.

### Prerequisites
- Module 3 completed (RAG fundamentals)
- AssemblyAI API key (free tier available)

### Key Skills
- Speech-to-text (STT) and text-to-speech (TTS) pipelines
- Real-time voice interaction
- Audio analysis and summarization
- Multilingual audio processing

### Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 6.1 | Audio Analysis Toolkit | [audio-analysis-toolkit/](./audio-analysis-toolkit) | M | AssemblyAI core features: transcription, sentiment, topics |
| 6.2 | Chat with Audios | [chat-with-audios/](./chat-with-audios) | M | RAG over audio files, audio-to-text pipeline |
| 6.3 | Multilingual Meeting Notes | [multilingual-meeting-notes-generator/](./multilingual-meeting-notes-generator) | M | Language detection, automated meeting summarization |
| 6.4 | Real-time Voice Bot | [real-time-voicebot/](./real-time-voicebot) | M | Conversational voice agent (travel guide use case) |
| 6.5 | RAG Voice Agent | [rag-voice-agent/](./rag-voice-agent) | M | Real-time RAG + voice with Cartesia TTS |

### Module 6 Checkpoint
After completing this module, you should be able to:
- Build end-to-end voice interaction pipelines
- Integrate STT/TTS with RAG systems
- Handle multilingual audio inputs

---

## Module 7: AI Agents & Workflows

> Build autonomous AI agents that can plan, use tools, and execute multi-step tasks.

### Prerequisites
- Module 3 completed (RAG)
- Read: [Anthropic's Building Effective Agents](https://anthropic.com/engineering/building-effective-agents)

### Key Skills
- CrewAI agent definitions and task orchestration
- Tool creation for agents
- Workflow design patterns (sequential, hierarchical)
- Browser automation with Stagehand

### Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 7.1 | AI News Generator | [ai_news_generator/](./ai_news_generator) | S | Simple CrewAI + Cohere agent pipeline |
| 7.2 | Agentic RAG | [agentic_rag/](./agentic_rag) | M | CrewAI-based RAG with document search + web fallback |
| 7.3 | Agentic RAG (DeepSeek) | [agentic_rag_deepseek/](./agentic_rag_deepseek) | M | Enterprise agentic RAG with GroundX backend |
| 7.4 | Book Writer Flow | [book-writer-flow/](./book-writer-flow) | M | CrewAI Flows for sequential multi-step generation |
| 7.5 | Content Planner Flow | [content_planner_flow/](./content_planner_flow) | M | Content scheduling workflow + Streamlit UI |
| 7.6 | Brand Monitoring | [brand-monitoring/](./brand-monitoring) | M | Automated surveillance with CrewAI Flows |
| 7.7 | YouTube Trend Analysis | [Youtube-trend-analysis/](./Youtube-trend-analysis) | M | Web scraping (BrightData) + agent analysis |
| 7.8 | Website to API (FireCrawl) | [Website-to-API-with-FireCrawl/](./Website-to-API-with-FireCrawl) | S | Web scraping as a tool for agents |

### Module 7 Checkpoint
After completing this module, you should be able to:
- Design and implement multi-step agent workflows
- Create custom tools for agents
- Build agents that combine RAG with web search and scraping

---

## Module 8: Multi-Agent Systems

> Orchestrate multiple specialized agents that collaborate to solve complex problems.

### Prerequisites
- Module 7 completed (single-agent patterns)

### Key Skills
- Multi-agent coordination patterns
- Agent Communication Protocol (ACP) and Agent-to-Agent (A2A)
- Browser automation crews
- Full-stack agent applications (React + FastAPI + agents)

### Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 8.1 | AutoGen Stock Analyst | [autogen-stock-analyst/](./autogen-stock-analyst) | M | Microsoft AutoGen multi-agent coding + financial analysis |
| 8.2 | OpenAI Swarm + Ollama | [openai-swarm-ollama/](./openai-swarm-ollama) | M | OpenAI Swarm coordination with local models |
| 8.3 | Hotel Booking Crew | [hotel-booking-crew/](./hotel-booking-crew) | L | Multi-agent booking with DeepSeek-R1 + browser automation |
| 8.4 | Flight Booking Crew | [flight-booking-crew/](./flight-booking-crew) | L | Browser automation with Kayak + Browserbase |
| 8.5 | Agent2Agent Demo | [agent2agent-demo/](./agent2agent-demo) | M | A2A protocol: 3 agents communicating via standard protocol |
| 8.6 | ACP Code | [acp-code/](./acp-code) | M | Agent Communication Protocol with CrewAI + SmolaAgents |
| 8.7 | Stock Portfolio Analysis | [stock-portfolio-analysis-agent/](./stock-portfolio-analysis-agent) | L | Full-stack: React + CopilotKit + CrewAI + FastAPI |

### Module 8 Checkpoint
After completing this module, you should be able to:
- Design multi-agent systems with clear role separation
- Implement inter-agent communication protocols (A2A, ACP)
- Build full-stack applications with agent backends

---

## Module 9: MCP (Model Context Protocol)

> Connect AI models to external tools, databases, and APIs using the standard protocol.

### Prerequisites
- Module 7 completed (agent fundamentals)
- Docker installed (for some projects)

### Key Skills
- MCP server implementation
- MCP client integration (Cursor, Claude, custom)
- Tool exposure patterns
- Multi-MCP orchestration

### Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 9.1 | LlamaIndex MCP | [llamaindex-mcp/](./llamaindex-mcp) | M | Local MCP client + server with LlamaIndex + Ollama |
| 9.2 | Cursor Linkup MCP | [cursor_linkup_mcp/](./cursor_linkup_mcp) | M | MCP server with deep web search for Cursor IDE |
| 9.3 | MCP Agentic RAG | [mcp-agentic-rag/](./mcp-agentic-rag) | M | Expose RAG as MCP tools for Cursor |
| 9.4 | MCP Agentic RAG (Firecrawl) | [mcp-agentic-rag-firecrawl/](./mcp-agentic-rag-firecrawl) | M | Agentic RAG + web scraping via MCP |
| 9.5 | EyeLevel MCP RAG | [eyelevel-mcp-rag/](./eyelevel-mcp-rag) | M | MCP for RAG over complex documents |
| 9.6 | MCP Video RAG | [mcp-video-rag/](./mcp-video-rag) | M | Video RAG via Ragie through MCP |
| 9.7 | MCP Voice Agent | [mcp-voice-agent/](./mcp-voice-agent) | M | Voice + Firecrawl + Supabase via MCP |
| 9.8 | SDV MCP | [sdv-mcp/](./sdv-mcp) | M | Synthetic data generation orchestration via MCP |
| 9.9 | KitOps MCP | [kitops-mcp/](./kitops-mcp) | M | ML model management and packaging |
| 9.10 | Stagehand x MCP-Use | [stagehand x mcp-use/](./stagehand%20x%20mcp-use) | M | Web browser automation via MCP |

### Advanced MCP (after completing Module 10)

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 9.A | MindsDB MCP | [mindsdb-mcp/](./mindsdb-mcp) | L | Unified MCP for all data sources |
| 9.B | Graphiti MCP | [graphiti-mcp/](./graphiti-mcp) | L | Graph-based persistent memory via MCP |
| 9.C | Pixeltable MCP | [pixeltable-mcp/](./pixeltable-mcp) | L | Multimodal data orchestration via MCP + Docker |
| 9.D | Financial Analyst (DeepSeek) | [financial-analyst-deepseek/](./financial-analyst-deepseek) | L | MCP + CrewAI financial analysis crew |
| 9.E | Ultimate AI Assistant | [ultimate-ai-assitant-using-mcp/](./ultimate-ai-assitant-using-mcp) | L | Multi-MCP aggregator with Streamlit UI |

### Module 9 Checkpoint
After completing this module, you should be able to:
- Build MCP servers that expose tools to any MCP-compatible client
- Integrate MCP with RAG, voice, and browser automation
- Orchestrate multiple MCP servers in a single application

---

## Module 10: Memory & Persistent Agents

> Build agents that remember across sessions using episodic, semantic, and graph memory.

### Prerequisites
- Module 7 completed (agent fundamentals)
- Module 9 helpful (MCP patterns)

### Key Skills
- Episodic memory with Zep
- Graph-based memory with Graphiti
- Database-backed long-term memory
- Memory-augmented planning

### Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 10.1 | Zep Memory Assistant | [zep-memory-assistant/](./zep-memory-assistant) | M | AI agent with Zep episodic memory (memory.py, prompt.py) |
| 10.2 | Database Memory Agent | [database-memory-agent/](./database-memory-agent) | M | Long-term memory via database, planning with memory |
| 10.3 | Agent with MCP Memory | [agent-with-mcp-memory/](./agent-with-mcp-memory) | M | Graphiti + Opik for MCP-based persistent memory |
| 10.4 | AI Avatar Demo | [ai-avatar-demo/](./ai-avatar-demo) | L | Multi-service avatar with Zep memory (backend + frontend) |
| 10.5 | Graphiti MCP | [graphiti-mcp/](./graphiti-mcp) | L | Zep's Graphiti graph-based persistent memory via MCP |

### Module 10 Checkpoint
After completing this module, you should be able to:
- Implement episodic and semantic memory for agents
- Design memory architectures for multi-session continuity
- Choose between database, graph, and vector-based memory strategies

---

## Module 11: Model Evaluation & Comparison

> Systematically evaluate, compare, and benchmark AI models for your use cases.

### Prerequisites
- Module 3 completed (RAG, to understand evaluation in context)

### Key Skills
- RAG evaluation metrics (faithfulness, relevance, context precision)
- Opik observability and tracing
- DeepEval evaluation framework
- Head-to-head model benchmarking

### Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 11.1 | Eval and Observability | [eval-and-observability/](./eval-and-observability) | M | End-to-end RAG evaluation with CometML Opik |
| 11.2 | Llama 4 vs DeepSeek-R1 | [llama-4_vs_deepseek-r1/](./llama-4_vs_deepseek-r1) | M | Head-to-head model comparison via RAG pipeline |
| 11.3 | Qwen3 vs DeepSeek-R1 | [qwen3_vs_deepseek-r1/](./qwen3_vs_deepseek-r1) | M | Model comparison with Opik tracing |
| 11.4 | O3 vs Claude Code | [o3-vs-claude-code/](./o3-vs-claude-code) | M | OpenAI o3 vs Claude 3.7 benchmarking |
| 11.5 | Sonnet4 vs O4 | [sonnet4-vs-o4/](./sonnet4-vs-o4) | M | Code generation quality comparison |
| 11.6 | Sonnet4 vs Qwen3-Coder | [sonnet4-vs-qwen3-coder/](./sonnet4-vs-qwen3-coder) | M | Coding model comparison |
| 11.7 | Code Model Comparison | [code-model-comparison/](./code-model-comparison) | M | Frontier model code benchmark |
| 11.8 | GPT-OSS vs Qwen3 | [gpt-oss-vs-qwen3/](./gpt-oss-vs-qwen3) | M | Reasoning capability comparison |

### Module 11 Checkpoint
After completing this module, you should be able to:
- Design evaluation suites for RAG and LLM applications
- Use Opik for observability and experiment tracking
- Make data-driven model selection decisions

---

## Module 12: Fine-Tuning & Model Development

> Customize and train your own models using modern parameter-efficient techniques.

### Prerequisites
- Modules 1-3 completed
- GPU access (Colab Pro, RunPod, or local GPU with 16GB+ VRAM)
- Understanding of neural network basics

### Key Skills
- LoRA and QLoRA fine-tuning with Unsloth
- GRPO training for reasoning models
- Knowledge distillation (teacher-student)
- Deploying fine-tuned models via Ollama

### Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 12.1 | DeepSeek Fine-tuning | [DeepSeek-finetuning/](./DeepSeek-finetuning) | M | LoRA fine-tuning with Unsloth, export to Ollama |
| 12.2 | Build Reasoning Model | [Build-reasoning-model/](./Build-reasoning-model) | M | Build DeepSeek-R1-like models with GRPO training |
| 12.3 | Knowledge Distillation | [knowledge distillation/](./knowledge%20distillation) | M | Classic teacher-student distillation techniques |

### Module 12 Checkpoint
After completing this module, you should be able to:
- Fine-tune open-source LLMs on custom datasets
- Train reasoning capabilities into smaller models
- Deploy fine-tuned models locally with Ollama

---

## Module 13: Context Engineering

> Optimize how you structure and manage context for LLM applications.

### Prerequisites
- Modules 3-4 completed (RAG)
- Module 7 completed (agents)
- Module 10 helpful (memory)

### Key Skills
- Context window optimization strategies
- Multi-source context assembly
- Context-aware research pipelines

### Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 13.1 | Context Engineering Pipeline | [context-engineering-pipeline/](./context-engineering-pipeline) | M | Context window optimization techniques (notebook) |
| 13.2 | Context Engineering Workflow | [context-engineering-workflow/](./context-engineering-workflow) | L | Full research assistant: TensorLake + Zep + Milvus + CrewAI |

### Module 13 Checkpoint
After completing this module, you should be able to:
- Design context assembly strategies for complex applications
- Combine multiple data sources (documents, memory, web) into coherent context

---

## Module 14: Production Systems & Full-Stack AI

> Build and deploy complete, production-grade AI applications.

### Prerequisites
- Modules 1-9 completed
- Docker and basic DevOps knowledge
- React/Next.js basics (for full-stack projects)

### Key Skills
- Full-stack AI application architecture
- API deployment with FastAPI and LitServe
- Production RAG with citations and podcasts
- Agent-building platforms

### Projects

| # | Project | Path | Scope | What You Learn |
|---|---------|------|-------|----------------|
| 14.1 | Deploy Agentic RAG | [deploy-agentic-rag/](./deploy-agentic-rag) | M | REST API for agentic RAG with LitServe (server + client) |
| 14.2 | NotebookLM Clone | [notebook-lm-clone/](./notebook-lm-clone) | L | Full NotebookLM: RAG + citations + podcast generation (most complex project) |
| 14.3 | GroundX Document Pipeline | [groundX-doc-pipeline/](./groundX-doc-pipeline) | L | Enterprise document processing + GEval evaluation |
| 14.4 | Open Agent Builder | [open-agent-builder/](./open-agent-builder) | L | Full Next.js/Convex web UI for building agents |

### Module 14 Checkpoint
After completing this module, you should be able to:
- Deploy AI applications as production REST APIs
- Build full-stack AI products with React frontends
- Implement enterprise-grade document processing pipelines

---

## Recommended Learning Paths

### Path A: RAG Specialist (8 weeks)
For those focused on building retrieval-augmented systems:

```
Module 0 -> Module 1 (pick 2) -> Module 3 -> Module 4 -> Module 5
    -> Module 11 (pick 3) -> Module 14.1 -> Module 14.2
```

### Path B: Agent Builder (10 weeks)
For those focused on autonomous AI agent systems:

```
Module 0 -> Module 1 (pick 2) -> Module 3 (pick 3) -> Module 7
    -> Module 8 -> Module 9 (pick 5) -> Module 10 -> Module 14.4
```

### Path C: Full-Stack AI Engineer (14 weeks)
The comprehensive path covering all major areas:

```
Module 0 -> Module 1 -> Module 2 (pick 3) -> Module 3 -> Module 4 (pick 4)
    -> Module 6 (pick 2) -> Module 7 -> Module 8 (pick 4) -> Module 9 (pick 5)
    -> Module 10 (pick 3) -> Module 11 (pick 3) -> Module 12 (pick 2) -> Module 14
```

### Path D: ML Researcher (6 weeks)
For those focused on model development and evaluation:

```
Module 0 -> Module 1 (pick 1) -> Module 3 (pick 2) -> Module 11
    -> Module 12 -> Module 13
```

---

## Frameworks & Tools Reference

A quick reference for the key technologies used across this syllabus.

### Agent Frameworks
| Framework | Used In | Best For |
|-----------|---------|----------|
| **CrewAI** | Modules 7, 8, 10, 14 | Multi-agent workflows, role-based agents |
| **AutoGen** | Module 8 | Code generation, financial analysis |
| **OpenAI Swarm** | Module 8 | Lightweight multi-agent coordination |
| **Motia** | Modules 1, 8 | TypeScript workflow automation |

### RAG & Retrieval
| Tool | Used In | Best For |
|------|---------|----------|
| **LlamaIndex** | Modules 3, 4, 9 | RAG orchestration, workflows |
| **Milvus** | Modules 4, 5, 10, 13 | Production vector search |
| **Qdrant** | Module 3 | Lightweight vector search |
| **ColBERT** | Module 4 | High-accuracy late-interaction retrieval |

### LLM Providers
| Provider | Modules | Notes |
|----------|---------|-------|
| **Ollama (local)** | All modules | Free, private, no API key needed |
| **OpenAI** | 7, 8, 11 | GPT-4o, o3, o4-mini |
| **Anthropic** | 11 | Claude Sonnet, Claude Code |
| **Groq** | 3, 4 | Fastest inference API |
| **DeepSeek** | 1, 4, 7, 8, 12 | Strong reasoning, open-weights |

### Evaluation & Observability
| Tool | Used In | Best For |
|------|---------|----------|
| **Opik (CometML)** | Module 11 | Experiment tracking, model comparison |
| **DeepEval** | Modules 3, 4, 11 | RAG evaluation metrics |

### UI Frameworks
| Framework | Used In | Best For |
|-----------|---------|----------|
| **Streamlit** | All modules | Rapid prototyping (used in 26+ projects) |
| **Chainlit** | Module 1 | Chat-specific UIs |
| **React/Next.js** | Module 14 | Production frontends |

---

## Gap Analysis & Suggested Additions

The following topics are underrepresented in the current project collection and could strengthen the syllabus:

### Missing or Underrepresented Topics

| Topic | Current Coverage | Suggested Addition |
|-------|-----------------|-------------------|
| **Prompt Engineering** | Minimal (guidelines-vs-traditional-prompt only) | Dedicated module on systematic prompt design, few-shot, chain-of-thought patterns |
| **Guardrails & Safety** | Not covered | Projects on content filtering, PII detection, output validation (e.g., NeMo Guardrails, Guardrails AI) |
| **Structured Output** | Implicit in OCR projects | Dedicated projects on Pydantic-based structured extraction, function calling |
| **Caching & Cost Optimization** | Not covered | Semantic caching, prompt caching, cost monitoring dashboards |
| **Testing AI Applications** | Evaluation exists but testing is minimal | Unit testing agents, integration testing RAG pipelines, CI/CD for AI apps |
| **Embeddings Deep Dive** | Used but not taught directly | Dedicated module: training custom embeddings, benchmarking embedding models |
| **Graph RAG** | Graphiti is memory-focused | Knowledge graph construction + retrieval (e.g., Neo4j + LlamaIndex GraphRAG) |
| **Deployment & MLOps** | Only deploy-agentic-rag covers this | Docker Compose, Kubernetes, monitoring, A/B testing for AI systems |
| **Serverless AI** | Not covered | Deploy to Vercel AI SDK, AWS Lambda, Modal, Replicate |
| **Real-time & Streaming** | One streaming chatbot | Streaming RAG, real-time agent dashboards, WebSocket-based AI |

---

## Summary Statistics

| Metric | Count |
|--------|-------|
| Total modules | 15 (including Module 0) |
| Total projects mapped | 84 core + 5 advanced MCP |
| Beginner projects | 19 |
| Intermediate projects | 44 |
| Advanced projects | 26 |
| Unique frameworks covered | 12+ |
| Unique LLM providers | 7+ |
| Projects with notebooks | 46 |
| Projects with Streamlit UIs | 26+ |
| Projects with Docker support | 8+ |

---

*This syllabus is based on an analysis of the AI Engineering Hub repository conducted in February 2026. Project counts and classifications reflect the repository state at time of analysis.*
