# Awesome Local Semantic Search

A curated list of open source tools for searching your own files and documents by meaning, on your own machine.

Ordinary file search matches words: if you search for "refund policy", it finds files that contain those exact words. Semantic search matches meaning instead. Each file is split into passages, a small machine learning model (an embedding model) turns every passage into a list of numbers that describes what it is about, and a search for "how do customers get their money back" then finds the passages whose numbers are closest, even if they share no words with the query. Doing this locally means the files, the index and the model all stay on your laptop or server, with no cloud service reading your documents. A working setup usually has four parts: something that reads files and extracts their text, an embedding model, an index that stores the vectors, and an app or command-line tool to search them. This list collects open source projects for each of those parts, plus complete apps that put them together.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" or "(maintained by the list authors' affiliates)" are related to the maintainers of this list; see [Disclosure](#disclosure).

## Contents

- [Desktop and personal search apps](#desktop-and-personal-search-apps)
- [Command-line and code search tools](#command-line-and-code-search-tools)
- [Embedded vector indexes and stores](#embedded-vector-indexes-and-stores)
- [Local embedding models and runtimes](#local-embedding-models-and-runtimes)
- [Document parsing and text extraction](#document-parsing-and-text-extraction)
- [Retrieval libraries and frameworks](#retrieval-libraries-and-frameworks)
- [Related lists](#related-lists)

## Desktop and personal search apps

- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) - Desktop and self-hosted app for chatting with and searching your documents using local or remote models and a built-in vector store.
- [Clowd](https://github.com/local-llm-net/clowd) - CPU-first desktop app for small local language models, with document question answering and citations (maintained by the list authors' affiliates).
- [GPT4All](https://github.com/nomic-ai/gpt4all) - Desktop app for running language models locally, with LocalDocs for asking questions about folders of your own files.
- [Khoj](https://github.com/khoj-ai/khoj) - Self-hostable assistant that indexes your notes and documents (Markdown, Org, PDF and more) for semantic search and chat.
- [Kotaemon](https://github.com/Cinnamon/kotaemon) - Web interface for chatting with your documents, supporting local models through Ollama and hybrid retrieval.
- [LocalGPT](https://github.com/PromtEngineer/localGPT) - Application for asking questions about your documents on your own device, with no data leaving the machine.
- [PrivateGPT](https://github.com/zylon-ai/private-gpt) - API and interface for ingesting documents and querying them with local models.
- [Queryable](https://github.com/mazzzystar/Queryable) - iOS app that searches the photos on your phone by text description, running a CLIP model on the device.

## Command-line and code search tools

- [ck](https://github.com/BeaconBay/ck) - Command-line tool for semantic and hybrid (BM25 plus embeddings) search over code and text, built to run locally.
- [grepai](https://github.com/yoanbernabeu/grepai) - Command-line tool that indexes a codebase locally and searches it by meaning, with call-graph lookups for coding agents.
- [LEANN](https://github.com/StarTrail-org/LEANN) - Vector index and retrieval tool designed to need little storage, for running retrieval over personal data on a laptop.
- [LLM](https://github.com/simonw/llm) - Command-line tool and Python library for language models whose `embed-multi` and `similar` commands build and query local embedding collections in SQLite.
- [QMD](https://github.com/tobi/qmd) - On-device search engine for Markdown notes and documents that combines BM25, vector search and re-ranking with local GGUF models.
- [SeaGOAT](https://github.com/kantord/SeaGOAT) - Local-first semantic code search engine that runs as a server and answers queries from a command-line client.
- [SemTools](https://github.com/run-llama/semtools) - Command-line tools for document parsing and semantic search; search runs locally, while parsing uses the LlamaParse API by default.
- [StrataFS](https://github.com/neul-labs/stratafs) - Local hybrid search server (BM25, vector and metadata) that watches directories and serves results over HTTP and the Model Context Protocol (maintained by the list authors).
- [VectorCode](https://github.com/Davidyz/VectorCode) - Code repository indexing tool that gives coding assistants and editors semantic search over a local project.

## Embedded vector indexes and stores

- [Chroma](https://github.com/chroma-core/chroma) - Vector database that can run in-process with local persistence, often used for prototyping document search.
- [DuckDB VSS](https://github.com/duckdb/duckdb-vss) - DuckDB extension that adds HNSW indexes for vector similarity search inside the embedded DuckDB database.
- [Faiss](https://github.com/facebookresearch/faiss) - Library for efficient similarity search and clustering of dense vectors, with CPU and GPU implementations.
- [LanceDB](https://github.com/lancedb/lancedb) - Embedded retrieval library that stores vectors and data in files on disk and supports vector, full-text and hybrid search.
- [Memista](https://github.com/Skelf-Research/memista) - Rust vector search library that combines SQLite for metadata with USearch for similarity search (maintained by the list authors' affiliates).
- [Milvus Lite](https://github.com/milvus-io/milvus-lite) - Lightweight version of the Milvus vector database that runs inside a Python process and stores data in a local file.
- [sqlite-vec](https://github.com/asg017/sqlite-vec) - SQLite extension for storing and searching vectors, small enough to run anywhere SQLite runs.
- [Tantivy](https://github.com/quickwit-oss/tantivy) - Full-text search engine library in Rust, commonly used for the keyword half of hybrid search.
- [USearch](https://github.com/unum-cloud/USearch) - Single-file vector search engine with bindings for many languages and support for memory-mapped indexes on disk.

## Local embedding models and runtimes

- [EmbedCache](https://github.com/Skelf-Research/embedcache) - Rust library and REST service that generates text embeddings locally and caches the results (maintained by the list authors' affiliates).
- [FastEmbed](https://github.com/qdrant/fastembed) - Python library for generating text and image embeddings locally with ONNX Runtime, without PyTorch.
- [FastEmbed-rs](https://github.com/anush008/fastembed-rs) - Rust library for generating embeddings and reranking locally with ONNX models.
- [Infinity](https://github.com/michaelfeil/infinity) - Server that runs embedding and reranking models behind a REST API on your own hardware.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - C/C++ inference engine for GGUF models whose server and tools can produce embeddings on CPUs and consumer GPUs.
- [Model2Vec](https://github.com/MinishLab/model2vec) - Library for small static embedding models that run quickly on a CPU.
- [Ollama](https://github.com/ollama/ollama) - Tool for running models locally that serves an embeddings endpoint for supported embedding models.
- [Sentence Transformers](https://github.com/huggingface/sentence-transformers) - Python library for computing text embeddings and reranking scores with thousands of pretrained models.
- [Text Embeddings Inference](https://github.com/huggingface/text-embeddings-inference) - Server for running open embedding and reranking models on your own CPU or GPU.

## Document parsing and text extraction

- [Apache Tika](https://github.com/apache/tika) - Toolkit that detects file types and extracts text and metadata from over a thousand formats.
- [Docling](https://github.com/docling-project/docling) - Library and command-line tool that converts PDFs, Office files and other documents into structured text for retrieval.
- [Marker](https://github.com/datalab-to/marker) - Tool that converts PDFs and other documents to Markdown and JSON, including tables and equations.
- [MarkItDown](https://github.com/microsoft/markitdown) - Python tool for converting files and Office documents to Markdown.
- [PyMuPDF](https://github.com/pymupdf/PyMuPDF) - Python library for extracting text, images and layout from PDFs and other document formats.
- [Unstructured](https://github.com/Unstructured-IO/unstructured) - Library that partitions documents of many formats into elements ready for chunking and embedding.

## Retrieval libraries and frameworks

- [haiku.rag](https://github.com/ggozad/haiku.rag) - Question answering over your own documents with citations, using an embedded LanceDB database and models through Ollama by default.
- [LlamaIndex](https://github.com/run-llama/llama_index) - Framework for loading, indexing and querying documents, with integrations for local embedding models and vector stores.
- [LocalRecall](https://github.com/mudler/LocalRecall) - REST API and web interface for managing knowledge bases of files in local vector stores, without a GPU or cloud service.
- [txtai](https://github.com/neuml/txtai) - All-in-one embeddings database and framework for semantic search and language model workflows that runs locally.

## Related lists

- [Awesome Agent Memory](https://github.com/Skelf-Research/awesome-agent-memory) - Curated list of memory stores and retrieval tools for AI agents (maintained by the list authors' affiliates).
- [Awesome Embedding Infrastructure](https://github.com/Skelf-Research/awesome-embedding-infrastructure) - Curated list of tools for generating, serving and storing embeddings (maintained by the list authors' affiliates).
- [Awesome Local LLM Servers](https://github.com/local-llm-net/awesome-local-llm-servers) - Curated list of servers for running language models locally (maintained by the list authors' affiliates).
- [Awesome Selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) - Large list of software you can host yourself, including search engines and document management.
- [Awesome Semantic Search](https://github.com/Agrover112/awesome-semantic-search) - Curated list of resources on semantic search and semantic similarity in general.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by neul-labs, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by organisations run by the same people (Skelf Research and local-llm-net). All of them are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
