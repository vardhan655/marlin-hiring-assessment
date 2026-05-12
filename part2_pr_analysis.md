# Part 2: Pull Request Analysis

**Repository Used:** MetaGPT (https://github.com/FoundationAgents/MetaGPT)

### PR 1: #1116 — Register tools from a path
**Link:** https://github.com/FoundationAgents/MetaGPT/pull/1116
**Merged:** March 27, 2024

* **PR Summary :** [With PR #1116, MetaGPT has added a new path-based automatic tool registration feature to the Tool System (tool registry). In the past, when adding new Python functions or classes as agent tools to the Tool System, developers had to manually register each one of these functions or classes. As the number of tools grew, this process became tedious for developers. To address this problem, the new PR now allows for passing a file path directly into the Tool System's Tool Registry. The Tool Registry will then read the provided file and parse all public functions and classes within the file using Python’s built-in Abstract Syntax Tree (AST) capabilities, registering each function/class as a tool automatically.

A new class, `CodeVisitor`, will traverse the AST and extract the following from the file's contents: function names, argument signatures, type annotations, and docstrings. The extracted values will then be used to create a structured schema for each tool being registered in the Tool Registry. This method avoids any need for dynamic imports (since it utilizes only static imports at run time), making the registration process safer, faster, and independent of the environment in which it was run. In addition, the `jieba` tokenizer dependency has been removed from the project scope, further minimizing the project's required dependencies.]
* **Technical Changes:**
 - [`metagpt/tools/tool_convert.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/tools/tool_convert.py) — adds `import ast`, modifies `convert_code_to_tool_schema()` to use AST parsing
- [`metagpt/tools/tool_recommend.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/tools/tool_recommend.py) — updated tool recommendation logic
- [`metagpt/tools/tool_registry.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/tools/tool_registry.py) — extended to accept a file path and auto-register all functions
- [`requirements.txt`](https://github.com/FoundationAgents/MetaGPT/blob/main/requirements.txt) — dependency update
- [`tests/metagpt/tools/test_tool_convert.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/tests/metagpt/tools/test_tool_convert.py) — new AST-based test cases
* **Implementation Approach :** [A `CodeVisitor` class has been added to `tool_convert.py`, which is a subclass of Python's `ast.NodeVisitor`. When `register_tools_from_path()` is called with a file path, the source file is read as a string and passed to `ast.parse()`, returning a complete abstract syntax tree. Once the tree is built, the `CodeVisitor` will visit all `FunctionDef` and `ClassDef` nodes in the tree while automatically ignoring private members (names starting with `_`) and import statements. 

For every valid node found, the `CodeVisitor` extracts the name of the function, argument names including any type annotations, return type, and the docstring via `ast.get_docstring()`. Each of these will be combined into a schema dictionary that conforms to MetaGPT's existing tool schema structure, so that downstream consumers like `CodeInterpreter` do not require any changes. 

One of the major design implications of this solution is that it parses the source code statically rather than dynamically importing modules. Using `importlib` to import modules at runtime would run top-level module code, which could have unintended side effects, delay the registration of tools, and fail on imports in a restricted environment. Paths used in the AST will only read the portion of the source code that creates the nodes being visited without executing anything making it both lightweight and safe. As a result of not executing any code, there is no longer a dependency on `jieba` (Chinese tokenizer), which was replaced with a simple `text.split()` in `tool_recommend.py`.]
* **Potential Impact :** [This modification will assist all MetaGPT agents that utilize tool discovery functionality, especially those with the `CodeInterpreter` role. Developers can now utilize a single call to register an entire file of tools, making it simple to eliminate repetitive boilerplate code, thus simplifying maintenance of large tool libraries. Additionally, eliminating the `jieba` tool will reduce both the size of the installation, as well as eliminate a non-trivial dependency. It should also be noted that the caller needs to validate the provided file path prior to passing it along to the registry because parsing untrusted files could expose the agent to unwanted tool schemas.]

### PR 2: #1172 — Make RAG embedding configurable and add gpt-4-turbo in token_counter
**Link:** https://github.com/FoundationAgents/MetaGPT/pull/1172
**Merged:** April 10, 2024

* **PR Summary :** [With the introduction of PR#1172, the RAG embedding layer in MetaGPT can now be entirely configured; it also adds support for gpt-4-turbo in the token counter. Prior to this change, RAG embeddings were tightly coupled to the configuration of the LLM; therefore you couldn't configure a provider or model independently of the LLM. This PR adds, in the config file, a dedicated embedding: section that will allow you to use the following API types: OpenAI, Azure, Gemini, and Ollama; it includes the ability to configure fields for api key, base url, model name, and batch size. There is also a new EmbeddingConfig Pydantic model and an EmbeddingType enum that formalize the embedding configuration. This change is fully backward compatible; if the embedding section is not set and if the LLM is set to OpenAI or Azure, you'll fall back to use the LLM configuration automatically. Pricing for gpt-4-turbo and a limit of 128k tokens has also been added to the token counter.]
* **Technical Changes:**
  - [`metagpt/configs/embedding_config.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/configs/embedding_config.py) — new EmbeddingConfig dataclass (api_type, base_url, api_key, model)
- [`metagpt/config2.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/config2.py) — adds `embedding` field to global Config
- [`config/config2.example.yaml`](https://github.com/FoundationAgents/MetaGPT/blob/main/config/config2.example.yaml) — new RAG embedding section in example config
- [`metagpt/rag/factories/embedding.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/rag/factories/embedding.py) — factory logic to pick embedder by api_type
- [`metagpt/rag/factories/base.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/rag/factories/base.py) — base factory refactoring
- [`metagpt/rag/factories/llm.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/rag/factories/llm.py) — minor related changes
- [`metagpt/rag/schema.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/rag/schema.py) — schema updates
- [`metagpt/utils/token_counter.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/utils/token_counter.py) — adds gpt-4-turbo token window (128k)
- [`metagpt/utils/async_helper.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/utils/async_helper.py) — async utility tweaks
- [`setup.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/setup.py) — dependency additions
- [`examples/rag_pipeline.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/examples/rag_pipeline.py) — updated usage example
- [`tests/metagpt/rag/factories/test_embedding.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/tests/metagpt/rag/factories/test_embedding.py) — new embedding factory tests
* **Implementation Approach :** [This update makes a clear distinction between LLM configuration and embedding configuration. The new `EmbeddingConfig` Pydantic model located at `metagpt/configs/embedding_config.py` uses an `EmbeddingType` enum to support embedding providers such as OpenAI, Azure, Gemini and Ollama. The `EmbeddingConfig` model is then included in the `metagpt/config2.py` `Config2` class as an optional field named `embedding`, and an example configuration for the `embedding` fields including `api_type`, `api_key`, `base_url`, `model`, and `embed_batch_size` has been provided in the example config file located at `config2.example.yaml`.

The `RAGEmbeddingFactory` class located at `metagpt/rag/factories/embedding.py` has been modified to derive the embedding type from the new configuration, however, if there is no specific embedding configuration and the LLM api type is either OpenAI or Azure then it will intelligently revert back to the LLM configuration to ensure that existing clients maintain backwards compatibility.

The new features in the token counter file `token_counter.py` include three separate pricing schemes based on the type of token (based on the gpt-4-turbo token pricing) as well as a maximum of 128,000 tokens, which allows the user to accurately estimate the cost of running large context pipelines. The example provided in `rag_pipeline.py` has been modified to demonstrate using the new embedding configuration section, and test cases for all supported embedding types are provided in `test_embedding.py`.]
* **Potential Impact :** [This PR substantially increases flexibility for teams leveraging the RAG 
pipeline of MetaGPT in production. Users will have the ability to run a less 
expensive or domain-specific embedding model (i.e. Ollama locally or 
Gemini via API) separate from their primary LLM which decreases cost and 
latency. The backward-compatible fallback will ensure existing 
deployments are not impacted. The addition of gpt-4-turbo as a 
token count means cost will be tracked correctly for users who adopt 
newer OpenAI models that have large context windows.]
