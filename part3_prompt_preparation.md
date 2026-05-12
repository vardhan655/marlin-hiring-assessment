# Part 3: Prompt Preparation

### Selected PR: #1172 — Make RAG embedding configurable and add gpt-4-turbo in token_counter
**Link:** https://github.com/FoundationAgents/MetaGPT/pull/1172

### 3.1.1 Repository Context

MetaGPT is an open-source multi-agent framework that simulates the structure and workflow of a software company using large language models. Rather than relying on a single LLM to handle an entire task end-to-end, MetaGPT assigns specialized roles — Product Manager, Architect, Software Engineer, and QA Engineer — to individual agents, each of which has its own defined set of actions, memory, and communication channels. Given a natural language requirement, these agents collaborate sequentially to produce structured outputs such as product requirement documents, system design diagrams, and executable code.

The intended users of MetaGPT are researchers and developers who want to automate or study complex, multi-step software development workflows using LLMs. It is particularly useful for teams exploring autonomous agents, LLM orchestration, and AI-assisted software planning.

The framework addresses the problem domain of autonomous software development and multi-agent coordination. Its codebase is organized into clearly separated subsystems: [`metagpt/roles/`](https://github.com/FoundationAgents/MetaGPT/tree/main/metagpt/roles) defines agent behaviors, [`metagpt/actions/`](https://github.com/FoundationAgents/MetaGPT/tree/main/metagpt/actions) contains the tasks each role can perform, [`metagpt/tools/`](https://github.com/FoundationAgents/MetaGPT/tree/main/metagpt/tools) manages tool discovery and registration, and [`metagpt/rag/`](https://github.com/FoundationAgents/MetaGPT/tree/main/metagpt/rag) handles the retrieval-augmented generation pipeline powered by LlamaIndex. Configuration is managed centrally through Pydantic models in [`metagpt/configs/`](https://github.com/FoundationAgents/MetaGPT/tree/main/metagpt/configs), and MetaGPT supports multiple LLM providers including OpenAI, Azure OpenAI, Gemini, and Ollama, making it flexible for both cloud and local deployments.


### 3.1.2 Pull Request Description

PR #1172 introduces two distinct improvements to MetaGPT. The primary change makes the RAG embedding layer independently configurable, and the secondary change adds gpt-4-turbo support to the token counter.

Before this PR, the RAG embedding configuration in MetaGPT was tightly coupled to the LLM configuration. Specifically, the `RAGEmbeddingFactory` in [`metagpt/rag/factories/embedding.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/rag/factories/embedding.py) derived the embedding provider from the same `api_type` field used for the language model. This meant that if a user was running Ollama as their LLM, the system would also attempt to use Ollama for embeddings — even if they wanted to use a different provider. There was no clean way to decouple these two concerns without modifying source code directly.

This PR resolves that by introducing a dedicated `EmbeddingConfig` Pydantic model in [`metagpt/configs/embedding_config.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/configs/embedding_config.py), which defines an `EmbeddingType` enum supporting OpenAI, Azure, Gemini, and Ollama. An optional `embedding` block is added to [`config/config2.example.yaml`](https://github.com/FoundationAgents/MetaGPT/blob/main/config/config2.example.yaml) and integrated into the main `Config2` class in [`metagpt/config2.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/config2.py). The updated `RAGEmbeddingFactory` reads from this new config to instantiate the correct embedding client, while falling back to the LLM config when no embedding section is present and the LLM provider is OpenAI or Azure — ensuring full backward compatibility.

The second change adds gpt-4-turbo's per-token pricing and a 128,000-token context window limit to [`metagpt/utils/token_counter.py`](https://github.com/FoundationAgents/MetaGPT/blob/main/metagpt/utils/token_counter.py), so cost estimation stays accurate for users running large-context pipelines with newer OpenAI models.

### 3.1.3 Acceptance Criteria
✓ When api_type is set to "ollama" in embedding config, the system should use OllamaEmbedding, not OpenAIEmbedding
✓ When no embedding section exists in config, the system should fall back to llm_config api_type without error
✓ When api_type is set to "gemini", the system should initialize GeminiEmbedding with provided api_key and model
✓ When gpt-4-turbo is used as the LLM, the system should ensure token_counter returns the correct 128,000 token context window
✓ When an unsupported api_type is passed, the system should raise a clear descriptive error, not a silent failure
✓ When rag_pipeline.py example is run with the new config format, the system should complete end-to-end without errors

### 3.1.4 Edge Cases
1. Missing required field: user sets api_type to "ollama" but omits base_url — should raise config validation error
2. Backward compatibility: existing users with no embedding section in YAML — must not crash, must silently fall back
3. Model name mismatch: user passes model "gpt-4" with api_type "ollama" — should fail with a descriptive message
4. Async context: embedding calls must work safely inside asyncio event loops used by MetaGPT agents (no event loop conflicts)

### 3.1.5 Initial Prompt 
[I am a Python developer working on MetaGPT. MetaGPT is a framework that simulates a software company. It uses agents that are powered by a type of intelligence called LLM. These agents have roles like Product Manager, Architect and Engineer.

The RAG subsystem is a part of MetaGPT. It is located in the metagpt/ directory. This subsystem uses something called LlamaIndex to retrieve documents. It also uses a factory pattern to create embedding and LLM providers. The main configuration for MetaGPT is managed using models in metagpt/configs/. This configuration is loaded from a file called config2.yaml.

My task is to make some changes to the RAG subsystem. I need to make the RAG embedding layer configurable. I also need to add something called gpt-4-turbo to the token counter.

Here are the specific tasks I need to do:

1. I need to create a Pydantic model called EmbeddingConfig. This model will be in a file called metagpt/configs/embedding_config.py. I need to define an enum called EmbeddingType with values for OpenAI, Azure, Gemini and Ollama. This model will have fields for api_type, api_key, base_url, model and embed_batch_size. The embed_batch_size will default to 100.

2. I need to add the EmbeddingConfig as a field to the main Config2 class. This class is in a file called metagpt/config2.py.

3. I need to refactor the RAGEmbeddingFactory in metagpt/rag/factories/embedding.py. This factory needs to resolve the embedding type from the EmbeddingConfig. It needs to support all four provider types with the right batch size and model configuration.

4. I need to add a block to the config2.example.yaml file. This block will be called embedding. I need to add comments to this block to explain what each field does. I also need to list the supported api_type values.

5. I need to add gpt-4-turbo to the counter in metagpt/utils/token_counter.py. The prompt cost for this will be $0.01 per 1,000 tokens. The completion cost will be $0.03 per 1,000 tokens. The maximum number of tokens will be 128,000.

6. I need to update the examples/rag_pipeline.py file. This file needs to demonstrate the new embedding config.

To make sure everything works correctly I need to check a things.

- The EmbeddingConfig needs to be a Pydantic model with a proper EmbeddingType enum.

- The RAGEmbeddingFactory needs to resolve the embedding type from the EmbeddingConfig, not the LLM config.

- All four providers need to be supported.

- gpt-4-turbo needs to be added to the token counter with the right pricing.

- The example file needs to demonstrate the new embedding config.

- All new tests need to pass without making API calls.

I also need to handle an edge cases.

- If the embedding block is not present and the LLM api_type is OpenAI or Azure I need to fall to the LLM config for backward compatibility.

- If an unsupported api_type is provided in the embedding block I need to raise an error.

- If the embed_batch_size is not set I need to default to 100.

- If the model is not set I need to use the providers default embedding model.

I need to modify a files. These files are metagpt/configs/embedding_config.py, metagpt/config2.py, metagpt/rag/factories/embedding.py, config/config2.example.yaml metagpt/utils/token_counter.py and examples/rag_pipeline.py.

I need to write tests for these changes in tests/metagpt/rag/factories/test_embedding.py. I need to use providers for these tests. I need to make sure each provider type has least one test case. I need to cover instantiation and configuration resolution. I should not make any breaking changes, to existing configs. I should not remove the compatibility fallback to the LLM config.]
