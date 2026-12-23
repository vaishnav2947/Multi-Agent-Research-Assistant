# Multi-Agent Research Assistant

Answers questions from your own .txt/.md files with four cooperating agents:

1. **Planner** (LLM): turns the question into up to 3 search queries.
2. **Researcher** (code, no LLM): finds matching paragraphs with BM25.
3. **Writer** (LLM): answers from those paragraphs and cites them.
4. **Critic** (code + LLM): rejects missing or unknown citations and unsupported claims,
   sending the draft back to the Writer at most twice.

## Run

Needs Python 3.9+ and any OpenAI-compatible chat API (a hosted provider or a local Ollama).

    export LLM_BASE_URL=...   # the provider's OpenAI-compatible base URL
    export LLM_MODEL=...      # a model that provider offers
    export LLM_API_KEY=...    # not needed for local Ollama
    python main.py "How does Kubernetes help with containers?" docs

## Test (no API key needed)

    python -m unittest -v

## Layout

    main.py               command-line entry point
    assistant/pipeline.py runs the agents and the revision loop
    assistant/planner.py  question -> search queries
    assistant/retrieval.py document loading and BM25
    assistant/researcher.py gathers matching paragraphs
    assistant/writer.py   drafts the cited answer
    assistant/critic.py   checks the draft
    assistant/llm.py      chat API client
    tests/                unit tests with a fake model

## Limitations

- Keyword search only, so it can miss paragraphs that use different words.
- Reads .txt and .md files only.
- The LLM check in the Critic can still be wrong.
"# Multi-Agent-Research-Assistant" 
