# Spring AI Ollama Lab

A Spring Boot REST API that integrates with a local **Ollama** LLM (`llama3.2:1b`) using **Spring AI** and constructor-injected `ChatClient.Builder`.

## Tech Stack

- **Java:** 23 (project target 21)
- **Spring Boot:** 4.2.1
- **Spring AI:** 2.1.0 (`spring-ai-starter-model-ollama`)
- **Local LLM:** Ollama (`llama3.2:1b`)
- **Build Tool:** Maven

## Project Structure

- `SpringAiOllamaLabApplication.java` — Main Spring Boot entry point
- `AiChatService.java` — Service layer using constructor injection of `ChatClient.Builder`
- `AiController.java` — REST controller exposing `POST /api/ai/chat`
- `src/main/resources/application.yml` — Ollama connection and model configuration
- `Assets/response.png` — Screenshot of the Postman response

## Postman Response

<p align="center">
  <img src="./Assets/response.png" alt="Postman Response" width="800" />
</p>

## Prerequisites

1. Install [Ollama](https://ollama.com/).
2. Pull the local model:
   ```bash
   ollama pull llama3.2:1b
```markdown
See [Spring AI Core Concepts](docs/spring-ai-concepts.md) for detailed notes on `ChatModel`, `OllamaChatModel`, `ChatClient`, and auto-configuration.
