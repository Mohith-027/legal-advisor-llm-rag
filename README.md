# Legal Advisor Chatbot | LLM + RAG
Academic Indian-law question-answering prototype.

The later RAG notebook ingests local PDFs, chunks text, embeds it with all-MiniLM-L6-v2, indexes it using FAISS, retrieves context and calls a Groq-hosted Mistral SABA 24B model, with a Gradio interface. The earlier experimental notebook explores Mistral 7B dataset formatting and quantized fine-tuning setup.

## Run
Install dependencies; supply authorized legal PDFs (ipc.pdf, crpc.pdf, constitution.pdf in the notebook's configured directory). Set GROQ_API_KEY via environment or Colab Secrets before running. For the earlier experiment, set HF_TOKEN securely if required and supply authorized datasets. The historical model ID and library interfaces may need updating to work with current services.

Hardcoded credentials and stored outputs removed; personal example queries and simulated evaluation cells omitted; the notebook uses the newly built in-memory vector index rather than loading a serialized index. The prompt now acknowledges insufficient context. No legal accuracy or latency claims are made because the recovered scores were simulated or not independently verified. The code has not been executed or validated with current provider APIs. Educational only, not legal advice; verify current legal provisions.
