# OpenHands Setup and Architecture

## 1. Platform Setup and Architecture

### 1.1 Objective

This project evaluates an AI-based software analysis agent using OpenHands, configurable LLM providers, and Codebase Memory MCP.

The main objectives are to:

- Evaluate model reasoning and code analysis capabilities.
- Test MCP tool discovery, selection, and execution.
- Compare local and cloud-based models under identical conditions.
- Identify whether failures originate from the architecture, tool integration, or model reasoning capabilities.

### 1.2 Environment

| Component | Configuration |
|---|---|
| OS | Ubuntu 24.04.4 LTS |
| Agent Platform | OpenHands Agent Canvas 1.46.0 |
| Agent Server | OpenHands Agent Server 1.64.1 |
| Local LLM Runtime | Ollama 0.40.11 |
| Local Model | Qwen3 4B (Q4_K_M) |
| Cloud Model |  gemini-4-hydrogen |
| MCP Server | Codebase Memory MCP 0.12.1 |
| Python | 3.12.x |

### 1.3 Architecture

The platform consists of three main layers:

**1. User Interface**
- OpenHands Agent Canvas provides the web interface.
- Users create conversations and submit analysis tasks.

**2. Agent and Model Layer**
- OpenHands Agent Server manages conversations and agent execution.
- The model is configurable through OpenHands.
- Two model providers are used:
  - Qwen3 4B through local Ollama.
  - Gemini 3.6 Flash through Google AI Studio API.

**3. Code Analysis Layer**
- Codebase Memory MCP provides structured repository analysis tools.
- OpenHands communicates with the MCP server through STDIO.
- The agent uses MCP tools to retrieve repository and code information.

### 1.4 Architecture Flow

```text
                 User
                  |
                  v
        OpenHands Agent Canvas
                  |
                  v
         OpenHands Agent Server
                  |
                  v
             LLM Provider
             /          \
        Ollama API     Gemini API
             \          /
                  |
                  v
             Agent
                  |
                  v
        Codebase Memory MCP
                  |
                  v
          Indexed Repository
                  |
                  v
          Tool Execution Result
                  |
                  v
             LLM Response
                  |
                  v
             User Interface
```

### 1.5 Agent Configuration

#### System Prompt

The custom System Prompt was configured as:

```text
You are a concise assistant.
Answer the user's request directly.
Do not perform unnecessary analysis or tool calls.
For simple questions, provide a short answer.
```

Despite this concise configuration, OpenHands continues to add its own system instructions and contextual information to model requests. Therefore, the actual prompt received by the model can be considerably larger than the custom System Prompt.

#### Tools and Skills

To reduce unnecessary context and isolate the evaluation:

- All optional OpenHands skills were disabled.
- Built-in OpenHands tools not required for the experiment were disabled.
- Codebase Memory MCP remained enabled as the tool provider for repository analysis.
- The MCP server exposed 17 available tools.

This configuration allows the experiments to focus on the interaction between the model and the Codebase Memory MCP tools.

### 1.6 Installation and Configuration

#### OpenHands Agent Canvas

Install and inspect the platform:

```bash
npm install -g @openhands/agent-canvas
agent-canvas --version
agent-canvas --info
```

Start the platform:

```bash
agent-canvas
```

Local interface:

```text
http://localhost:8000
```

#### Local Model (Ollama)

Check available models:

```bash
curl http://localhost:11434/api/tags
```

Configured model:

```text
qwen3:4b
```

OpenHands provider configuration:

```text
Base URL: http://127.0.0.1:11434/v1
Model: openai/qwen3:4b
```

#### Cloud Model (Gemini)

A separate OpenHands profile was configured using a Google AI Studio API key.

```text
Profile: gemini-free
Model: gemini/gemini-4-hydrogen
Base URL: Default
API Key: Google AI Studio API Key
```

The API key is stored securely and is not included in this document.

#### Codebase Memory MCP

MCP configuration in OpenHands:

```text
Location: Customize → MCP Servers

Name: codebase-memory
Type: STDIO
Command: /home/nazanin/.local/bin/codebase-memory-mcp
Arguments: None
```

The indexed BIRD repository:

```text
Project:
home-nazanin-Projects-bird-2.17-2-.1

Repository:
/home/nazanin/Projects/bird-2.17 (2).1
```

### 1.7 Experiment Logging

A custom instrumentation mechanism records LLM requests and responses.

Log file:

```text
~/openhands-debug/llm-calls.jsonl
```

Recorded information includes:

- Model names and request payloads.
- System messages and tool definitions.
- Input and output token usage.
- Tool-call responses.
- Request timestamps and execution duration.

The log is used to analyze prompt overhead, model behavior, and execution performance.

### 1.8 Evaluation Scope

The experiments focus on three dimensions:

1. **Architecture Reliability:** Verify the complete OpenHands → LLM → MCP → LLM execution flow.
2. **Tool-Calling Capability:** Evaluate tool selection, execution, and result interpretation.
3. **Reasoning and Performance:** Compare task accuracy, unnecessary tool calls, execution time, token usage, and caching behavior.

The next phase compares Qwen3 4B and gemini 4 hydrogen under controlled and identical conditions.

## 2. Qwen3:4b Evaluation

### 2.1 Test Setup

The first evaluation used the locally hosted `qwen3:4b` model through Ollama, connected to OpenHands with the Codebase Memory MCP server enabled.

Three tests were conducted sequentially within a single conversation.

### 2.2 Evaluation Results

**Test 1 – Connectivity**

Prompt:

```text
Reply with exactly: QWEN_CONNECTED
```

The model successfully returned `QWEN_CONNECTED`, confirming connectivity. However, it generated unusually long reasoning output before providing the final answer.

**Result: PASS**

**Test 2 – Tool Discovery**

Prompt:

```text
List all available tool names from the Codebase Memory MCP server.
Return only the tool names, one per line.
Do not execute any tools.
Do not use terminal commands or other tools.
```

The model identified only 7 of the 17 available MCP tools:

```text
list_projects
delete_project
index_status
check_index_coverage
detect_changes
manage_adr
ingest_traces
```

Log analysis confirmed that all 22 tool definitions (17 MCP tools and 5 built-in OpenHands tools) were included in the request.

**Result: PARTIAL – Incomplete tool discovery.**

**Test 3 – Tool Execution**

Prompt:

```text
Use the Codebase Memory MCP tool list_projects to list all indexed projects.

Do not use terminal commands or alternative tools.
Return only the exact project names from the tool result.
```

The model failed to execute `list_projects`. Instead, it generated textual JSON/XML-like representations of hypothetical function calls. No actual tool call or MCP result was produced.

**Result: FAIL – Tool execution unsuccessful.**

### 2.3 Request and Token Analysis

The custom log (`~/openhands-debug/llm-calls.jsonl`) contained 4 requests and 4 responses: one conversation-title generation request and three main evaluation requests.

**Conversation Title Generation**

Before the three tests, OpenHands sent a separate request to Qwen3:4b to generate the conversation title. This request did not include any tool definitions.

| Metric | Value |
|---|---:|
| Messages | 2 (System + User) |
| Input tokens | 115 |
| Output tokens | 4,539 |
| Total tokens | 4,654 |
| Elapsed time | 380.09s |
| Tools provided | 0 |

The title-generation request produced 4,539 output tokens despite its configured `max_completion_tokens=2048`. This is another instance of the output-token limit discrepancy observed in the main tests. Its reasoning and text token breakdown was not available in the recorded usage data.

**Main Evaluation Requests**

Key findings:

- All three evaluation requests included 22 tool definitions.
- Tool definitions occupied 34,341 serialized characters (12,000 for OpenHands tools and 22,341 for MCP tools).
- Conversation history was included in subsequent requests, increasing the message count from 2 to 6.

| Metric | Test 1 | Test 2 | Test 3 |
|---|---:|---:|---:|
| Input tokens | 2,050 | 2,050 | 2,050 |
| Output tokens | 360 | 513 | 3,938 |
| Reasoning tokens | 359 | 487 | 3,893 |
| Text tokens | 1 | 26 | 45 |
| Elapsed time | 421.34s | 54.64s | 363.13s |

Notable observations:

- Reasoning accounted for approximately 98.9% of Test 3's output tokens.
- Input-token usage remained fixed at 2,050 despite increasing conversation context.
- Test 3 reported 3,938 output tokens, exceeding the configured `max_completion_tokens=2048`.

These token-count inconsistencies require further verification. Recorded elapsed time represents the overall request-response interval, not necessarily pure generation time.

### 2.4 Conclusion

Qwen3:4b successfully established communication with OpenHands but showed limitations in MCP tool discovery and execution.

Although all 17 MCP tool definitions were included in the requests, the model identified only 7 tools and failed to generate an actual tool call during the execution test.

The additional title-generation request also showed substantial output-token usage and a long response time, indicating that model overhead can occur even before the main evaluation tasks begin.

The results provide a baseline for comparison with Gemini 3.6 Flash. They also highlight the need to distinguish model capabilities from potential provider-integration and Agent-framework limitations.

## 3. Gemini 4 Hydrogen Evaluation

### 3.1 Test Setup

The evaluation used `gemini-4-hydrogen` through the configured remote API provider, connected to OpenHands with the Codebase Memory MCP server enabled.

The same three evaluation tests used for Qwen3:4b were performed:

1. Connectivity
2. Tool Discovery
3. Tool Execution

All tests were conducted within the same OpenHands conversation. The evaluation used the existing BIRD Codebase Memory project:

`home-nazanin-Projects-bird-2.17-2-.1`

### 3.2 Conversation Title Generation

Before the main evaluation tests, OpenHands generated the conversation title through two separate LLM requests.

These requests were part of the conversation initialization process and were not counted as evaluation tests.

The first request contained no tool definitions, while the second included 21 tool definitions (17 MCP tools and 4 built-in OpenHands tools).

| Metric | Request 1 | Request 2 |
| :--- | ---: | ---: |
| Input tokens | 137 | 10,272 |
| Output tokens | 80 | 7 |
| Reasoning tokens | 73 | Not reported |
| Text tokens | 7 | 7 |
| Elapsed time | 2.25s | 4.75s |
| Tools provided | 0 | 21 |
| Cost | Not reported | $0.0154605 |

The second request included the complete tool definitions despite being part of the title-generation process. Therefore, its token consumption should not be attributed to the main evaluation tests.

### 3.3 Evaluation Results

**Test 1 – Connectivity**

Prompt:

```text
Reply with exactly: GEMINI_CONNECTED
```

The model successfully returned `GEMINI_CONNECTED`, confirming connectivity between OpenHands and the remote Gemini model.

**Result: PASS**

**Test 2 – Tool Discovery**

Prompt:

```text
List all available tool names from the Codebase Memory MCP server.
Return only the tool names, one per line.
Do not execute any tools.
Do not use terminal commands or other tools.
```

The model correctly identified all 17 available Codebase Memory MCP tools.

The identified tools were:

```text
index_repository
search_graph
query_graph
trace_path
get_code_snippet
get_file_outline
get_graph_schema
compare_graphs
get_architecture
search_code
list_projects
delete_project
index_status
check_index_coverage
detect_changes
manage_adr
ingest_traces
```

Log analysis confirmed that requests involving MCP interaction included 21 tool definitions:

- 17 Codebase Memory MCP tools
- 4 built-in OpenHands tools

**Result: PASS – Complete tool discovery (17/17).**

**Test 3 – Tool Execution**

Prompt:

```text
Use the Codebase Memory MCP tool list_projects to list all indexed projects.

Do not use terminal commands or alternative tools.
Return only the exact project names from the tool result.
```

The model did not execute the tool successfully on its initial attempts. The captured logs showed responses without actual tool calls, including one response with empty content and zero completion tokens.

A subsequent attempt successfully generated an actual function call.

The raw response log confirmed:

| Metric | Value |
| :--- | ---: |
| Finish reason | `tool_calls` |
| Tool calls generated | 1 |
| Tool name | `list_projects` |
| Input tokens | 10,525 |
| Output tokens | 129 |
| Reasoning tokens | 98 |
| Text tokens | 31 |
| Elapsed time | 13.09s |
| Cost | $0.016755 |

The model generated the following arguments:

```json
{
  "summary": "List all indexed projects"
}
```

The subsequent request contained the actual MCP tool execution result:

```text
projects: 1
home-nazanin-Projects-bird-2.17-2-.1
"/home/nazanin/Projects/bird-2.17 (2).1"
total: 1
returned: 1
has_more: false
```

This confirms that the MCP server executed `list_projects` successfully and returned the indexed BIRD project information to OpenHands.

**Result: PASS – Successful tool execution after multiple attempts.**

### 3.4 Request and Token Analysis

The custom log (`~/openhands-debug/llm-calls.jsonl`) contained 12 records:

- 7 request records
- 5 response records

Two request-response pairs belonged to conversation title generation. The remaining records were associated with the main evaluation and its tool-execution sequence.

**Tool Definition Analysis**

All requests involving MCP interaction included the same 21 tool definitions.

| Tool Category | Count | Serialized Characters |
| :--- | ---: | ---: |
| Codebase Memory MCP | 17 | 22,375 |
| OpenHands built-in tools | 4 | 10,556 |
| **Total** | **21** | **32,931** |

**Recorded Main Evaluation Responses**

The table below summarizes the recorded metrics for the main evaluation responses. Response 1 corresponds to the Tool Discovery test, while Response 2 represents the first recorded Tool Execution attempt, which returned an empty response without generating a tool call. The Successful Tool Call column represents a subsequent Tool Execution attempt that generated the `list_projects` function call. The elapsed times indicate the request-to-response intervals recorded in the custom log, not the total execution time of the MCP tool.

| Metric | Response 1 | Response 2 | Successful Tool Call |
| :--- | ---: | ---: | ---: |
| Input tokens | 10,326 | 10,449 | 10,525 |
| Output tokens | 302 | 0 | 129 |
| Reasoning tokens | 223 | Not reported | 98 |
| Text tokens | 79 | Not reported | 31 |
| Elapsed time | 5.86s | 8.64s | 13.09s |
| Tool calls | 0 | 0 | 1 |
| Cost | $0.006036 | $0.003879 | $0.016755 |

Notable observations:

- All recorded MCP-related requests included 21 tool definitions.
- The serialized tool definitions occupied 32,931 characters.
- The successful tool-call response contained 129 completion tokens, including 98 reasoning tokens.
- One recorded response contained no content and reported zero completion tokens.
- One request had no corresponding response record in the custom log.
- A temporary HTTP 503 provider error was also observed during the evaluation. Its corresponding response was not available in the captured custom log.

The elapsed times represent the recorded request-to-response intervals, not necessarily pure model generation time.

### 3.5 Conclusion

Gemini 4 Hydrogen successfully established communication with OpenHands and identified all 17 Codebase Memory MCP tools.

More importantly, it eventually generated a valid `list_projects` function call. The MCP server executed the tool and returned the indexed BIRD project information.

Unlike Qwen3:4b, which failed to generate an actual tool call during its execution test, Gemini 4 Hydrogen demonstrated successful MCP tool execution in the tested configuration.

However, successful execution required multiple attempts. Earlier responses did not produce actual tool calls, and one response contained no output. A temporary provider-side 503 error was also encountered.

Overall, Gemini 4 Hydrogen passed all three evaluation tests, although the reliability of its tool execution requires further investigation.

These results provide a basis for comparison with the locally hosted Qwen3:4b model and subsequent multi-step code-analysis experiments.