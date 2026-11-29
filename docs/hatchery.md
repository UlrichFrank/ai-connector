ai-connector runs AI models on your own machines and hands them to other applications through one server: the
**server** (console, sign-in, queue, APIs for other apps) and **workers** — Macs, Linux and Windows PCs — that dial
out to it and run the models. It brings mlxlab, vboard-ai and docscan-ai together.

- An OpenAI-compatible API for chat and embeddings, plus TEI's `/embed` and Laya's classifier — each application gets its own client token
- Chat on MLX with tools, image, video, speech and music generation on Apple silicon
- Embedder and classifier in pure Go on every platform
- Finds Ollama, LM Studio, llama.cpp and vLLM on the worker and offers their models
- Claude Code as a long-running agent, on the workers you enrolled and with your own subscription
- vboard's local AI (classify, group by theme, the board chat) without vboard-ai: through the server, or standalone with `ai-connector vboard`

Start a worker on your machine and your models serve vboard, Hatchery and your own applications. The open models run
on the workers; only Claude Code sends data out, to Anthropic.
