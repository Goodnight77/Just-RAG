
<div align="center">
<img src="assets/dexter.jpeg" alt="Just RAG" height="300" width="440">

<h1>Just RAG Tutorials</h1>

<p>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
  <a href="https://github.com/Goodnight77/Just-RAG/commits/main"><img src="https://img.shields.io/github/last-commit/Goodnight77/Just-RAG" alt="GitHub last commit"></a>
  <a href="https://github.com/Goodnight77/Just-RAG/stargazers"><img src="https://img.shields.io/github/stars/Goodnight77/Just-RAG?style=social" alt="GitHub stars"></a>
  <a href="https://discord.gg/qdrant"><img src="https://img.shields.io/badge/Discord-Qdrant%20Community-blueviolet" alt="Discord"></a>
  <a href="https://github.com/langchain-ai/langchain"><img src="https://img.shields.io/badge/LangChain-GitHub-000?logo=github" alt="LangChain GitHub"></a>
</p>

<p>
    Hands-on Retrieval-Augmented Generation (RAG) tutorials with <a href="https://qdrant.tech/">Qdrant</a>, from a first vector search to agentic RAG, plus a RAG interview prep guide.
</p>

<div align="center">
  <h3>
    <a href="#start-here">Start here</a> |
    <a href="#projects">Projects</a> |
    <a href="#rag-interview-prep">Interview prep</a> |
    <a href="#articles">Articles</a> |
    <a href="#contributing">Contributing</a>
  </h3>
</div>

</div>

---

## Start here

1. **New to vector search?** Run the [AINS Qdrant talk notebook](AINS_qdrant_talk) to see collections, embeddings and search end to end.
2. **Want a working app?** Build the [Docling + Qdrant PDF chatbot](Docling-Qdrant-RAG), a small, readable Python project.
3. **Ready for more?** Try the [Agentic RAG notebook](Agentic-Qdrant-RAG), where a LangGraph agent decides when and how to retrieve.
4. **Interviewing?** Jump to [RAG interview prep](rag-interview-prep).

Python projects install with [uv](https://docs.astral.sh/uv/): `uv venv && uv pip install -r requirements.txt`.

## Projects

| Project | Level | What it does | Stack | Run |
|---|---|---|---|---|
| [AINS_qdrant_talk](AINS_qdrant_talk) | Beginner | Workshop notebook: Qdrant basics, embeddings, first RAG chain | Qdrant, LangChain, Groq | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Goodnight77/Just-RAG/blob/main/AINS_qdrant_talk/Qdrant_talk.ipynb) |
| [Docling-Qdrant-RAG](Docling-Qdrant-RAG) | Beginner | CLI chatbot that answers questions about your PDFs | Qdrant, Docling, FastEmbed, Gemini | `uv run python main.py` |
| [Ask-your-websites](Ask-your-websites) | Intermediate | Q&A over web pages (Qdrant docs as the example) | Qdrant, LangChain, OpenAI | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Goodnight77/Just-RAG/blob/main/Ask-your-websites/ask_your_websites_with_qdrant.ipynb) |
| [Bolt-RAG-with-Groq-and-Qdrant](Bolt-RAG-with-Groq-and-Qdrant) | Intermediate | Streamlit PDF chat with multiple sessions | Qdrant, Groq, Cohere, LangChain, Streamlit | `uv run streamlit run main.py` |
| [Agentic-Qdrant-RAG](Agentic-Qdrant-RAG) | Advanced | Agentic RAG over PDFs, including figures via vision | Qdrant, LangGraph, OpenAI GPT-4o, pypdfium2 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Goodnight77/Just-RAG/blob/main/Agentic-Qdrant-RAG/Agentic_PDF_RAG.ipynb) |

## RAG interview prep

[rag-interview-prep](rag-interview-prep) covers the RAG part of ML/AI engineering interviews:

- [Q&A by pipeline stage](rag-interview-prep/qa-by-stage.md): chunking, embeddings, indexing, retrieval, reranking, generation, evaluation
- [System design scenarios](rag-interview-prep/system-design-scenarios.md): "design a RAG system for X" with answer sketches
- [Debug scenarios](rag-interview-prep/debug-scenarios.md): diagnose a broken RAG system
- [Cheat sheets](rag-interview-prep/cheatsheets.md): chunking strategies, vector DBs, rerankers, distance metrics

<p align="center"><img src="assets/rag-interview-prep/pipeline-overview.png" alt="RAG pipeline overview" width="700"></p>

## Related Repository

- [rag-skills](https://github.com/Goodnight77/rag-skills): A companion repository focused on practical RAG skills, reusable patterns, and hands-on building blocks for retrieval-augmented generation workflows.

## Articles

- [Why Qdrant Will Be Your Favorite Vector Database](https://medium.com/@mohammedarbinsibi/why-qdrant-will-be-your-favorite-vector-database-setup-in-10-minutes-bc0a79651a14)

- [How Qdrant Makes Finding Needles in Haystacks Actually Fun](https://medium.com/@mohammedarbinsibi/vector-search-how-qdrant-makes-finding-needles-in-haystacks-actually-fun-96413694b2a8)

- [Building a Smart Document Chatbot using Docling Qdrant](https://medium.com/@mohammedarbinsibi/building-a-smart-document-chatbot-using-docling-qdrant-that-actually-knows-your-pdfs-743267898fe0)
- [How I Built an Agentic RAG System with Qdrant](https://medium.com/@mohammedarbinsibi/how-i-built-an-agentic-rag-system-with-qdrant-to-chat-with-any-pdf-4f680e93397e)


## Roadmap

- Reranking (cross-encoders, Cohere Rerank)
- Hybrid search in Qdrant: dense + sparse/BM25 with RRF fusion
- RAG evaluation (Ragas / DeepEval) on the existing projects
- Fully local RAG with Ollama
- Advanced chunking, including [Chonkie](https://github.com/chonkie-inc/chonkie)

Want one of these sooner? Open an issue.

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to contribute to this project.

## Acknowledgments

Special thanks to the wonderful open source community and [Qdrant](https://qdrant.tech/) for making these tutorials possible.

> For questions or support, connect with [Mohamed Arbi Nsibi](https://www.linkedin.com/in/mohammed-arbi-nsibi-584a43241/) on LinkedIn.


<!-- 
## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Goodnight77/Just-RAG&type=Timeline)](https://www.star-history.com/#Goodnight77/Just-RAG&Timeline)
-->

