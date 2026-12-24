# Spring AI Core Concepts

This document covers the core Spring AI abstractions and wiring mechanisms used in `spring-ai-ollama-lab`, and maps each one to the files in this repository.

## Layered Architecture Overview

```text
HTTP Request (POST /api/ai/chat)
        │
        ▼
   AiController
        │
        ▼
   AiChatService
        │
        ▼
    ChatClient  (fluent API, defaults, advisors, structured output)
        │
        ▼
    ChatModel   (provider-agnostic Spring AI contract)
        │
        ▼
 OllamaChatModel  (Ollama HTTP client, options, model mapping)
        │
        ▼
Ollama Daemon (http://localhost:11434 → llama3.2:1b)
```

---

## 1. `ChatModel`

- **What it is:** Spring AI's low-level, provider-agnostic interface for synchronous/reactive text-generation models. At its core, it takes a `Prompt` and returns a `ChatResponse` containing generated candidates and metadata.
- **Why it matters:** Programming against `ChatModel` (or abstractions above it) keeps application logic decoupled from vendor-specific SDKs. Swapping from Ollama to OpenAI, Anthropic, or Bedrock does not require rewriting your domain contract.
- **Trade-off:** Lower-level ergonomics—you work more directly with `Prompt` objects, `Message` lists, and response wrappers than with fluent request chaining.

## 2. `OllamaChatModel`

- **What it is:** The concrete `ChatModel` implementation for **Ollama**.
- **Responsibilities:**
    - Translates Spring AI prompts and options into Ollama REST API calls (`http://localhost:11434`).
    - Applies model-specific configuration such as `llama3.2:1b`.
    - Normalizes Ollama responses (and tool/metadata fields) back into Spring AI's `ChatResponse`.
- **In this lab:** Instantiated behind the scenes when `spring-ai-starter-model-ollama` is on the classpath and connected to the local Ollama daemon.

## 3. `ChatClient`

- **What it is:** The higher-level, fluent API built on top of `ChatModel` (analogous to how `RestClient` / `WebClient` sit over lower-level HTTP transports).
- **Responsibilities:**
    - Provides ergonomic chaining (`.prompt()`, `.user()`, `.system()`, `.call()`, `.stream()`, `.content()`).
    - Supports reusable defaults, advisors (e.g., logging, memory, RAG), and structured output mapping.
- **In this lab:** `AiChatService` receives `ChatClient.Builder` via constructor injection and builds the client used by `AiController`.

## 4. Spring Boot Auto-Configuration

- **What it is:** Conditional, starter-driven bean registration that reads `application.yml` / `application.properties` and wires infrastructure beans automatically unless you explicitly override them.
- **What it wires here:**
    - Reads `spring.ai.ollama.base-url`, `spring.ai.ollama.chat.model`, and `spring.ai.ollama.init.pull-model-strategy`.
    - Registers the HTTP client, `OllamaChatModel` (`ChatModel`), and `ChatClient.Builder`.
- **Gotcha encountered in this lab:** Auto-configuration depends on aligned BOM versions. Mixing mismatched Spring Boot and Spring AI lines can trigger classpath/linkage failures (such as `NoSuchMethodError` on `RetryPolicy$Builder`), so keeping `spring-boot-starter-parent` and `spring-ai-bom` in sync matters.

---

## Quick Comparison

| Abstraction | Level | Primary Role | Where You Touch It |
| :--- | :--- | :--- | :--- |
| `ChatModel` | Low / Contract | Provider-neutral `Prompt` → `ChatResponse` API | Indirectly via `ChatClient` or custom model tests |
| `OllamaChatModel` | Low / Adapter | Talks to Ollama API & maps model options | Configured via `application.yml` |
| `ChatClient` | High / Fluent | Ergonomic prompts, defaults, advisors, output parsing | `AiChatService` (via `ChatClient.Builder`) |
| Auto-Configuration | Framework Wiring | Conditional bean creation from starter + YAML | `pom.xml` + `application.yml` |