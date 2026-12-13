# Autonomous Vendor Due-Diligence Research Agent & Email Summarizer

This repository implements an autonomous research agent architecture that retrieves real-time target data using custom function-calling tools and synthesizes an executive vendor due-diligence report and stakeholder email summary.

## Table of Contents
- [System Architecture](#system-architecture)
- [Design Logic & State Management](#design-logic--state-management)
- [Multi-Step Processing Loop](#multi-step-processing-loop)
- [Model Messages & Tool Call Formats](#model-messages--tool-call-formats)
- [RAG vs. Agentic Function Calling](#rag-vs-agentic-function-calling)
- [Q&A Session History](#qa-session-history)

---

## System Architecture
The project leverages an orchestration loop written in Python that coordinates a language model (Gemini-Flash-Lite/GPT-4o) with locally registered tools for vendor profiles, funding history, news search, and datetime tracking.

## Design Logic & State Management
Rather than executing in a single hardcoded sequential pass, the system utilizes a state machine patterns defined by an `AgentState` object:
- **`goal`**: The static target objective.
- **`messages`**: An append-only list representing working memory (system instructions, user query, tool invocation requests, and tool execution outputs).
- **`step_count` & `max_steps`**: Counters to prevent execution recursion loops.

## Multi-Step Processing Loop
Executing the research workflow requires multiple model calls for two fundamental reasons:
1. **Discovery & Planning**: The model must first assess what tool arguments are needed. It outputs a `tool_call` intent, pausing execution.
2. **Synthesis & Grounding**: Once local APIs return the actual content (e.g. Dutch DPA compliance issues, actual ARR), this fresh data is formatted back into the conversation context as a `tool_response`. The model is invoked a second time to safely compile the final executive summary based strictly on retrieved facts.

## Model Messages & Tool Call Formats
To maintain correct state tracking and programmatic API constraints:
- **`MODEL` (Role)** outputs a `tool_call` requesting specific data (e.g., `search_news(company_name='Arion Data Systems', topic='GDPR')`).
- **`USER` (Role)** acts as the local system runner returning a structured `tool_result` response back to the model container.

## RAG vs. Agentic Function Calling
Is an Agent using `function_call` definitions considered a Retrieval-Augmented Generation (RAG) system?
- **No, technically it is Agentic Tool Use / Tool-Enacted Generation.**
- **RAG** relies on static similarity matching within a pre-chunked vector database, prepending documents before model execution.
- **Function Calling Agents** make runtime decisions to dynamically construct parameters and interface with real-time transactional environments, dynamic search engines, or calculation APIs. (A RAG lookup function can, however, be treated as one of the agent's available tools!)

---

## Q&A Session History

### Q1: Prompt Engineering Strategies & Design Logic behind the Email Summarization Template
* **Answer:** 
  The `EMAIL_SUMMARY_PROMPT` is designed around **role-prompting** ("You are a senior procurement analyst") to anchor the target persona, followed by **structured guidelines** to synthesize raw data into an executive summary with a highlighted categorization status (Green, Yellow, Red). This guarantees that complex legal and financial data gets transformed into structured, actionable business recommendations rather than general prose.

### Q2: Why does the agent take multiple turns to solve the goal instead of a single call?
* **Answer:** 
  Large Language Models cannot execute local client code or query external databases directly. The loop operates as a back-and-forth orchestration: 
  1. First, the model generates the structured tool calling requests (`tool_calls`).
  2. The local runtime intercepts these requests, runs the specific API functions locally, and returns the raw payloads back as `tool_responses` (under the USER role).
  3. Finally, the model uses this newly gathered context to output the definitive research report.

### Q3: What is the difference between role='model' (tool_calls) and role='user' (tool_response)?
* **Answer:** 
  - **`MODEL` (Role):** Represents the intelligence layer. When it recognizes it needs factual information, it outputs `tool_calls` specifying the required function and the generated parameters.
  - **`USER` (Role):** Represents the executing system environment in this context. It acts as the pipeline runner, executing the Python function code locally and feeding the result back into the message history so the model can read it in the next loop iteration.

### Q4: Programmatic evaluation and grading of the draft summary
* **Answer:** 
  We implemented a programmatic evaluation block using OpenAI's `gpt-4o-mini` with a structured `JUDGEMENT_PROMPT`. The model rates the draft across four metrics (Clarity, Tone, Actionability, Accuracy), provides an overall qualitative ranking (e.g., "Strong"), and outputs actionable improvements such as omitting informal emojis from executive email subject lines.

### Q5: Is a function-calling agent considered a RAG system?
* **Answer:**
  Strictly speaking, no. While traditional RAG focuses on static semantic similarity vector retrieval of document chunks to prepend to a prompt, a function-calling architecture is an active agentic decision system. The agent dynamically decides which parameters to pass, which APIs to invoke, and in what sequential order to orchestrate them.
