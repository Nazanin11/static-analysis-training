# OpenHands – Harness and Platform Capabilities

## 1. Overview

OpenHands is an open-source platform for building, configuring, and executing AI-powered software engineering agents. It provides more than an LLM interface: it combines agent orchestration, tool execution, workspace management, external integrations, context management, and workflow automation.

Its architecture consists of four main components:

| Component | Responsibility |
|---|---|
| **Agent Canvas** | Web-based interface for managing agents, conversations, settings, and automations. |
| **Agent Server** | Executes agents, manages conversations, invokes tools, and interacts with workspaces. |
| **Automation Server** | Manages scheduled and event-triggered automation workflows. |
| **Workspace / Sandbox** | Provides the execution environment and defines the files, processes, and resources accessible to agents. |

Agent Canvas acts as the control interface, while the Agent Server performs the actual agent execution. These components can run locally or on separate machines through a remote backend.

## 2. Agent Management and Configuration

OpenHands provides configurable Agent Profiles that define how agents operate.

An Agent Profile can include:

- **Agent Type:** Select the native OpenHands agent or an external agent through the Agent Client Protocol (ACP).
- **LLM Configuration:** Associate one or more saved LLM profiles with an agent.
- **Tool Configuration:** Define which native tools are available to the agent.
- **MCP Servers:** Attach external tool servers.
- **Skills:** Provide reusable instructions and specialized capabilities.
- **System Prompt:** Customize the agent's behavior and instructions.
- **Secrets:** Provide credentials and environment-specific configuration.
- **Execution Settings:** Configure parallel tool execution, context management, and verification.

Agent Profiles and LLM Profiles serve different purposes: Agent Profiles define the agent and its behavior, while LLM Profiles define the model provider, model, and credentials.

## 3. LLM Integration and Model Routing

OpenHands supports multiple model integration approaches.

### Model Connectivity

- **Cloud Providers:** Connect to supported LLM providers through LiteLLM.
- **Local Models:** Connect to local inference servers such as Ollama, LM Studio, vLLM, and SGLang.
- **OpenAI-Compatible APIs:** Use custom model endpoints and compatible services.
- **LiteLLM Proxy:** Access multiple model providers through a unified proxy.
- **ACP Agents:** Run external coding agents that manage their own model connections.

### LLM Profiles

LLM Profiles store reusable model configurations, allowing agents to use different providers and models without repeatedly configuring credentials and endpoints.

### Model Routing

The Model Router and task-based routing mechanisms allow tasks to be directed to different LLM profiles. This makes it possible to use different models for different task requirements instead of relying on a single model for all operations.

## 4. Native Tool System

Tools provide the interface through which an agent interacts with its environment and performs operations.

The OpenHands SDK defines a tool through three main components:

- **Action:** Specifies the input parameters.
- **Observation:** Represents the result returned by the tool.
- **Executor:** Implements the operation.

The SDK provides built-in tools, predefined tool sets, and support for custom tool implementations.

### 4.1 Tool Exposure and Execution Model

Not every registered tool is necessarily provided to the LLM.

OpenHands distinguishes between tools registered in its Tool Catalog, tools that can be selected in an Agent Profile, and tools that are actually included in an agent's LLM request.

The Tool Catalog contains 36 entries in the inspected Agent Server version (1.68.0). Their exposure can be understood in three groups:

1. **Profile-selectable tools:** Tools that can be selected for an agent and exposed to the LLM, provided they are usable in the runtime.
2. **System or feature-dependent tools:** Tools that can be added by the Harness, client, or a specific agent configuration.
3. **Internal and specialized tools:** Tools used by the platform, alternative agent configurations, or specialized workflows. They are not normally selectable in the standard Agent Profile editor.

### 4.2 Complete Native Tool Catalog

The following table lists all 36 entries returned by the inspected Tool Catalog.

| Tool | Main Purpose | Exposure Classification |
|---|---|---|
| `route_task_to_model` | Routes a task to an appropriate LLM profile. | Feature-dependent |
| `canvas_ui` | Provides Canvas-related client interaction functionality. | Client / Harness |
| `finish` | Signals that the agent has completed its task. | System tool; can be provided to the LLM |
| `ask_oracle` | Requests a second opinion from a configured Oracle model. | Feature-dependent |
| `task_tool_set` | Enables delegation of tasks to sub-agents. | Profile-selectable |
| `task` | Implements task execution and sub-agent delegation. | Internal / delegation |
| `file_editor` | Reads, creates, and edits workspace files. | Profile-selectable |
| `task_tracker` | Maintains and updates task lists. | Profile-selectable |
| `terminal` | Executes shell commands in the workspace. | Profile-selectable |
| `workflow_tool_set` | Provides tools for dynamic agent workflows. | Specialized agent configuration |
| `workflow` | Supports execution of workflow operations. | Internal / workflow |
| `ask_user` | Supports interaction with the user during agent execution. | System / interaction |
| `start_child_conversation` | Creates a child conversation for delegated work. | Harness / orchestration |
| `find_conversations` | Searches existing conversations. | Conversation management |
| `read_conversation` | Retrieves conversation content. | Conversation management |
| `edit_message` | Edits an existing conversation message. | Feature-dependent |
| `list_workers` | Lists available worker agents. | Multi-agent management |
| `read_worker` | Retrieves worker information and status. | Multi-agent management |
| `write_artifact` | Creates or updates project artifacts. | Project management |
| `read_artifact` | Reads stored project artifacts. | Project management |
| `list_artifacts` | Lists available project artifacts. | Project management |
| `message_worker` | Sends messages to worker agents. | Multi-agent management |
| `read_project_memory` | Retrieves persistent project memory. | Project management |
| `update_project_memory` | Updates project memory. | Project management |
| `resolve_conversation` | Resolves a conversation. | Conversation management |
| `react` | Adds a reaction to a conversation message. | Feature-dependent |
| `unreact` | Removes a conversation reaction. | Feature-dependent |
| `browser_tool_set` | Provides browser navigation and interaction capabilities. | Profile-selectable; runtime-dependent |
| `edit` | Provides a lower-level file-editing operation. | Alternative agent preset |
| `list_directory` | Lists directory contents. | Alternative agent preset |
| `read_file` | Reads file contents. | Alternative agent preset |
| `write_file` | Writes file contents. | Alternative agent preset |
| `glob` | Finds files using name patterns. | Profile-selectable |
| `grep` | Searches file contents using patterns. | Profile-selectable |
| `planning_file_editor` | Edits planning files used by specialized planning agents. | Specialized agent configuration |
| `switch_llm` | Switches to another saved LLM profile. | Profile-selectable |

**Important distinctions:**

- Profile-selectable tools are eligible for inclusion in the LLM tool list, but runtime availability is also required. For example, `browser_tool_set` was registered and selectable in the inspected catalog, but its runtime status was `usable=false`.
- Alternative tools such as `read_file`, `write_file`, `edit`, and `list_directory` belong to other agent configurations and are not simply additional tools in every standard agent.
- Tools related to projects, workers, conversations, and workflows support higher-level Harness functionality. Their availability can depend on the relevant feature and execution configuration.
- The `user_selectable` and `usable` properties describe selection and runtime availability; neither alone proves that a tool is currently exposed to the LLM.

### 4.3 System-Provided Tools

In addition to the selected profile tools, the inspected OpenHands execution included system-provided tools in the LLM request.

The observed examples were:

- `finish`
- `canvas_ui_control`
- `launch_child_conversation`
- `request_secret`

Some of these names do not appear as identical entries in the 36-item Tool Catalog. This illustrates the difference between the server's registered tools and the final tool definitions assembled for an agent.

### 4.4 Custom Tools

The SDK also supports custom tool development.

Developers can implement specialized tools by defining their input schema, execution logic, and output representation. These tools can be integrated into an agent to provide capabilities that are not available through the standard tool sets.

This allows OpenHands to support project-specific operations, including code analysis, security checks, and integration with custom development infrastructure.

## 5. External Tool Integration

### 5.1 Model Context Protocol (MCP)

OpenHands supports the Model Context Protocol (MCP), allowing agents to use tools provided by external MCP servers.

Supported connection approaches include:

- STDIO
- SSE
- Streamable HTTP (SHTTP)

MCP servers can provide access to external APIs, databases, development platforms, search services, and specialized tools.

Examples of possible integrations include GitHub, GitLab, SonarQube, and other development or infrastructure services.

MCP tools are registered with the agent and invoked through the appropriate MCP server during execution.

### 5.2 Plugins

Plugins provide a way to package and distribute multiple agent extensions as a reusable unit.

A plugin can contain:

- Skills
- Hooks
- MCP server configurations
- Specialized agent definitions
- Commands

Plugins make it possible to distribute complete sets of related capabilities rather than configuring each extension separately.

## 6. Skills and Agent Customization

Skills provide reusable instructions, domain knowledge, and workflows that guide agents when performing specialized tasks.

OpenHands supports:

- Repository-level instructions.
- Keyword-triggered skills.
- Path-triggered rules.
- User and organization skills.
- Reusable skills from external registries.

Skills can include supporting resources and scripts. They extend agent knowledge and behavior without necessarily introducing new executable tools.

Hooks provide another customization mechanism. They allow developers to observe or control agent lifecycle events, including:

- Before and after tool execution.
- Before processing user messages.
- At conversation start and end.
- When the agent attempts to finish.

Hooks can be used for logging, auditing, quality checks, policy enforcement, and additional security controls.

## 7. Context and Memory Management

OpenHands provides mechanisms for maintaining context across long-running tasks and multiple conversations.

### Context Condensation

The Context Condenser summarizes older conversation history when the context becomes too large. It preserves recent messages and important information while reducing the amount of conversation history sent to the model.

Custom condensation strategies can also be implemented through the SDK.

### Persistent Memory

Persistent Memory allows agents to retain useful information across conversations.

It supports two memory levels:

- **User Memory:** Information that applies across projects.
- **Project Memory:** Information specific to a repository or workspace.

Memory is stored in Markdown files and can be loaded into future conversations when enabled.

### Conversation Persistence

The SDK supports saving and restoring conversation state, allowing work to continue across sessions.

## 8. Multi-Agent Execution and Collaboration

OpenHands supports task delegation and multi-agent execution.

The Task Tool Set allows a parent agent to:

- Create specialized sub-agents.
- Delegate independent or complex tasks.
- Receive results from sub-agents.
- Resume previous tasks while preserving their conversation context.

The SDK also supports dynamic agent workflows, where a parent agent can distribute work across multiple tasks and combine the results.

At the platform level, Projects provide a collaboration structure with coordinator conversations, worker conversations, shared files, and project memory.

These capabilities support more complex workflows than a single agent operating independently.

## 9. Automation and Workflow Execution

OpenHands includes an Automation Server for running tasks automatically.

Automations support two trigger types:

- **Scheduled Triggers:** Execute tasks at specified times or intervals.
- **Event-Based Triggers:** Start workflows in response to external events, such as webhooks from development services.

An automation can execute:

- An agent conversation.
- A standalone script.
- Code that starts and coordinates multiple agent conversations.

Examples include automated code reviews, issue triage, repository monitoring, and recurring reports.

Agent Canvas provides an interface for creating, managing, and monitoring automation runs.

## 10. Verification and Security

OpenHands provides mechanisms for controlling agent actions and evaluating their results.

### Action Confirmation

Confirmation policies can require user approval before an action is executed. Policies can be configured to confirm all actions, no actions, or only risky actions when a security analyzer is available.

### Security Analyzer

The security analyzer evaluates actions and their risk levels, supporting decisions about whether an operation requires confirmation.

### Critic

The Critic is an LLM-based evaluation mechanism that can assess agent actions and provide feedback for iterative refinement.

Together, these mechanisms provide additional control over agent execution and output quality.

## 11. Runtime and Deployment

OpenHands separates the browser interface from the environment in which agents execute.

Supported deployment approaches include:

- Local backend execution.
- Remote Agent Server.
- Docker-based execution.
- Kubernetes deployments.
- Managed OpenHands Cloud and Enterprise environments.

The workspace or sandbox defines the execution boundary, including the files, processes, credentials, and network resources accessible to the agent.

This architecture allows Agent Canvas to run on a user's machine while the Agent Server and workspace operate on a separate server or virtual machine.

## 12. Agent Canvas and User Interface

Agent Canvas provides the main user interface for interacting with OpenHands.

Its capabilities include:

- Creating and managing conversations.
- Creating, editing, and switching Agent Profiles.
- Managing LLM Profiles.
- Configuring native tools and MCP servers.
- Installing and managing Skills and Plugins.
- Inspecting workspace files and execution activity.
- Managing backends and runtime settings.
- Creating and monitoring automations.
- Managing application and agent settings.

### Experimental Features

Agent Canvas also exposes optional experimental capabilities, including:

- **Conversation Reactions:** Allow agents and users to react to messages.
- **Decision Cards:** Present choices to users in an interactive format.
- **Conversation Mentions:** Find and reference other conversations.
- **Message Edits:** Allow agents to edit previous messages.
- **Projects:** Organize multiple conversations around a shared goal.
- **Factories:** Group automations into larger software development processes.
- **Marketplace:** Discover and install extensions such as MCP servers, skills, plugins, and automation templates.

These features are experimental and may change between releases.

## 13. Summary

OpenHands is an extensible agent platform that combines an agent execution framework with a web-based management interface and automation infrastructure.

Its main capabilities can be summarized as follows:

| Capability Area | Main Features |
|---|---|
| Agent Management | Configurable Agent Profiles, native and external agents |
| Model Integration | Cloud and local LLMs, reusable profiles, model routing |
| Tool System | Native tools, predefined tool sets, custom tools |
| External Integration | MCP servers, plugins, external APIs |
| Agent Customization | Skills, hooks, system prompts, repository instructions |
| Context Management | Context condensation, persistent memory, conversation persistence |
| Multi-Agent | Sub-agent delegation, dynamic workflows, project collaboration |
| Automation | Scheduled and event-triggered execution, scripts, agent workflows |
| Security | Action confirmation, security analyzer, Critic |
| Runtime | Local, remote, containerized, and managed execution |
| User Interface | Agent Canvas, conversation management, settings, marketplace |

Overall, OpenHands provides a broad environment for developing and operating AI software engineering agents. Its capabilities extend beyond code editing and command execution to include model orchestration, external tool integration, multi-agent collaboration, persistent context, and automated software development workflows.

# OpenCode – Harness and Platform Capabilities

## 1. Overview

OpenCode is an open-source AI coding agent platform designed to connect LLMs with software development environments. It provides more than a conversational interface: it combines agent orchestration, native tool execution, permission management, context handling, external integrations, and development workflow support.

Its architecture brings together several main components:

| Component | Responsibility |
|---|---|
| Agent System | Defines agent roles, instructions, models, and execution permissions. |
| Model and Provider Layer | Connects agents to cloud, local, and custom LLM providers. |
| Tool System | Registers, filters, exposes, and executes native and external tools. |
| Code Mode | Allows models to execute JavaScript programs that invoke available tools. |
| Permission System | Controls which operations agents and models are allowed to perform. |
| Integration Layer | Connects external tools and services through MCP and plugins. |
| User Interface and Server | Provides terminal, desktop, web, and server-based interaction. |

OpenCode separates the model's reasoning from the execution mechanisms provided by the Harness. The model decides what operations are needed, while OpenCode manages tool availability, execution, permissions, and interaction with the development environment.

This document focuses on OpenCode version 2.5.1, the version inspected in the local environment.

## 2. Agent Management and Configuration

OpenCode supports configurable agents with different roles and execution permissions.

It distinguishes between two main agent modes:

| Agent Type | Responsibility |
|---|---|
| Primary | Interacts directly with the user and handles the main task. |
| Subagent | Performs delegated tasks under the coordination of another agent. |

The inspected installation included the following agents:

| Agent | Type | Purpose |
|---|---|---|
| Build | Primary | Default agent for general development tasks and tool execution. |
| Plan | Primary | Analyzes tasks and prepares implementation plans with restricted editing permissions. |
| General | Subagent | Handles general-purpose and multi-step tasks. |
| Explore | Subagent | Searches and analyzes codebases, primarily using read-only operations. |
| Compaction | Internal | Summarizes and compresses conversation context. |
| Title | Internal | Generates conversation titles. |
| Summary | Internal | Produces conversation summaries. |

Agents can be configured with:

- A dedicated model.
- A custom system prompt.
- Agent-specific tool permissions.
- Primary or subagent behavior.
- Execution restrictions.
- Visibility settings.

Agent configuration and model configuration are related but distinct. An agent defines how a task is performed, while the model configuration determines which LLM is used.

## 3. LLM Integration and Model Support

OpenCode is not tied to a single model provider.

Its model integration supports:

- Cloud-based LLM providers.
- Local inference services.
- OpenAI-compatible API endpoints.
- Custom provider configurations.
- Different models assigned to different agents.

Model configuration can include provider credentials, model identifiers, API endpoints, and model-specific parameters.

OpenCode also adapts some tool-selection decisions according to the selected model. For example, its inspected model policy selects different file-editing tools for supported GPT models and other models.

This means that the tool definitions provided to a model are not necessarily identical across all models.

## 4. Native Tool System

Tools provide the interface through which OpenCode agents interact with files, execute commands, search code, communicate with users, and access external services.

OpenCode maintains a central tool registry. Built-in tools, plugins, and MCP integrations can register tools through this system.

However, registering a tool does not automatically mean that the tool is directly exposed to every model.

### 4.1 Tool Registration and Exposure Model

Tool availability involves several stages:

1. Registration: A built-in tool, plugin, or MCP integration registers its tool definition.
2. Model-specific selection: OpenCode applies model-related tool policies.
3. Permission filtering: Tools denied by the applicable permission policy are excluded from the available tool definitions.
4. Exposure: Eligible tools are provided either as direct tools or through Code Mode.
5. Execution: The selected tool is executed subject to its execution-level permissions.

Therefore, three concepts must be distinguished:

| Concept | Meaning |
|---|---|
| Registered | The tool exists in OpenCode's tool registry. |
| Available | The tool passes the relevant visibility and permission filters. |
| Exposed to the model | The tool is included in the model's available tool definitions, directly or through Code Mode. |

### 4.2 Native Tool Inventory

The following 18 exported tool names were identified in the inspected OpenCode 2.5.1 source code.

| No. | Tool | Main Purpose |
|---:|---|---|
| 1 | `read` | Reads file and directory contents. |
| 2 | `glob` | Finds files using path patterns. |
| 3 | `grep` | Searches file contents using text patterns. |
| 4 | `edit` | Modifies existing file contents. |
| 5 | `write` | Creates or writes files. |
| 6 | `patch` | Applies structured changes to files. |
| 7 | `shell` | Executes shell commands. |
| 8 | `webfetch` | Retrieves content from web pages. |
| 9 | `websearch` | Searches the web. |
| 10 | `question` | Requests information or decisions from the user. |
| 11 | `subagent` | Invokes another agent to perform delegated work. |
| 12 | `skill` | Loads and uses available skills. |
| 13 | `cancel` | Cancels an ongoing operation. |
| 14 | `request_secret` | Requests secret information from the user. |
| 15 | `generate_image` | Generates images. |
| 16 | `generate_video` | Generates videos. |
| 17 | `todowrite` | Creates and updates task lists. |
| 18 | `classify` | Classifies requests or operations. |

This inventory represents the exported tool names identified in the inspected source files. It should not be interpreted as a complete list of every operation registered by OpenCode. Some modules register multiple tools through namespaces, so additional operations may exist beyond these 18 names.

### 4.3 Tool Exposure and Code Mode Classification

OpenCode uses tool metadata to determine whether a tool can be exposed directly or through Code Mode.

The inspected implementation uses the `codemode` option:

- `codemode: false`: The tool is not eligible for Code Mode and can be exposed directly if it passes the other filters.
- `codemode: true` or a Code Mode configuration object: The tool is eligible for Code Mode.
- An unspecified option is generally eligible by default, subject to the runtime rules.

The following table summarizes the inspected tool configurations:

| Tool | Code Mode Status | Exposure Conditions |
|---|---|---|
| `read` | Conditional | Direct when Full Code Mode is disabled; Code Mode eligible when enabled. |
| `glob` | Direct-only | Can be hidden by the full Code Mode model policy. |
| `grep` | Direct-only | Can be hidden by the full Code Mode model policy. |
| `edit` | Conditional | Depends on the active configuration and Code Mode settings. |
| `write` | Conditional | Depends on the active configuration and Code Mode settings. |
| `patch` | Conditional | Depends on the active configuration and Code Mode settings. |
| `shell` | Conditional | Depends on the active configuration and Code Mode settings. |
| `webfetch` | Direct-only | Can be hidden by the full Code Mode model policy. |
| `websearch` | Conditional | Depends on web search configuration and Code Mode settings. |
| `question` | Direct-only | Not eligible for Code Mode. |
| `subagent` | Direct-only | Not eligible for Code Mode. |
| `skill` | Direct-only | Not eligible for Code Mode. |
| `cancel` | Direct-only | Not eligible for Code Mode. |
| `request_secret` | Direct-only | Requires the opt-in environment secrets feature. |
| `generate_image` | Code Mode eligible | Subject to Code Mode availability and permissions. |
| `generate_video` | Code Mode eligible | Subject to Code Mode availability and permissions. |
| `todowrite` | Direct-only | Requires the experimental Todo feature to be enabled. |
| `classify` | Code Mode eligible | Subject to Code Mode availability and permissions. |

**Important:** Direct-only does not mean always visible. A tool can still be hidden by model-specific policies, disabled features, or permission restrictions.

For example:
- `glob`, `grep`, and `webfetch` can be hidden when the full Code Mode policy is active.
- `websearch` can be hidden when web search is disabled.
- `todowrite` is disabled by default and requires explicit opt-in.
- `request_secret` is also an opt-in feature.

### 4.4 Code Mode

Code Mode is an internal OpenCode execution mechanism that changes how tools are presented to the model.

Instead of exposing every eligible tool as a separate direct tool definition, OpenCode can provide a central execution entry point through which the model submits JavaScript code.

That code can invoke tools available in the Code Mode catalog, process their results, and combine multiple operations.

Its main benefits include:

- Reducing the number of direct tool definitions.
- Combining multiple tool operations in one execution.
- Processing intermediate results within the execution environment.
- Supporting multi-step operations without requiring a separate model interaction for every intermediate step.

Code Mode does not mean that all tools are automatically available. The tool must be registered, eligible for Code Mode, visible under the applicable policy, and permitted.

When Code Mode is unavailable, tools that would normally be placed inside its catalog can instead be exposed directly, provided they pass the other filters.

## 5. Permission and Tool Access Control

OpenCode provides a permission system for controlling tool usage and other operations.

Its main permission effects are:

| Effect | Meaning |
|---|---|
| Allow | Allows the specified operation. |
| Ask | Requests user approval before proceeding. |
| Deny | Blocks the specified operation. |

Permissions can be applied to tool actions and, where supported, specific resources or command patterns.

Examples include:

- Allowing file reading while restricting file modification.
- Requiring approval for shell commands.
- Blocking specific shell operations.
- Restricting an agent's access to selected tools.
- Controlling whether an agent can invoke other agents.

Tool visibility and execution authorization are separate mechanisms. A tool being absent from the model's tool list does not represent the entire security model; execution-level permission checks also apply.

### Model-Specific Tool Selection

OpenCode includes an internal model policy that changes tool visibility based on model characteristics.

The inspected implementation includes the following rules:

- When web search is disabled, `websearch` is hidden.
- Under the full Code Mode policy, `glob`, `grep`, and `webfetch` are hidden.
- For supported GPT-5-or-later model identifiers, `edit` and `write` are hidden in favor of `patch`.
- For other model identifiers, `patch` is hidden in favor of `edit` and `write`.

This is an internal model-adaptation mechanism, not a general-purpose user-defined mapping of every model to an arbitrary tool allowlist.

A practical way to give different models different tool permissions is to configure separate agents with their own model assignments and permissions. This is different from directly configuring a model-to-tool mapping.

## 6. External Tool Integration

### 6.1 Model Context Protocol (MCP)

OpenCode supports MCP servers to extend the native tool system with external capabilities.

MCP integrations can connect local or remote services and provide tools that are registered in OpenCode's tool system.

Examples include:

- Code analysis services.
- Repository management tools.
- Databases.
- Development platforms.
- Custom project-specific tools.

MCP tools are separate from OpenCode's native built-in tools, even though they can be exposed to agents through the same general tool execution infrastructure.

In the inspected environment, a Codebase Memory MCP server was connected successfully.

### 6.2 Plugins

Plugins extend OpenCode's functionality and can register additional tools or customize platform behavior.

They provide an extension mechanism for integrating capabilities that are not part of the native tool set.

Plugins and MCP servers serve different architectural purposes: MCP primarily provides external tool interfaces, while plugins can extend the behavior and internal functionality of OpenCode.

## 7. Skills and Customization

OpenCode supports Skills as reusable instructions and domain-specific guidance for agents.

Skills can provide:

- Specialized instructions.
- Reusable workflows.
- Domain knowledge.
- Supporting resources for specific tasks.

The `skill` tool allows an agent to load an available skill when needed.

Skills do not necessarily introduce new executable tools. They primarily influence how an agent approaches and performs a task.

OpenCode also supports custom commands and project-level instructions, allowing users to define reusable prompts and provide repository-specific guidance.

## 8. Context and Conversation Management

OpenCode includes mechanisms for maintaining context during extended agent interactions.

Important capabilities include:

- Conversation history management.
- Automatic context compaction.
- Conversation summarization.
- Internal agents for title generation and summarization.
- Project-level instructions and references.
- Session management.

Context compaction reduces the amount of conversation history that must be retained in the active model context.

This allows agents to continue working on longer tasks without continuously sending the entire conversation history to the model.

## 9. Multi-Agent Execution

OpenCode supports delegation through subagents.

A primary agent can invoke a subagent to handle a separate task and use the returned result as part of the main workflow.

This supports:

- Delegating code exploration.
- Separating research from implementation.
- Running specialized analysis tasks.
- Dividing complex tasks into smaller operations.

Subagents can have their own instructions, models, and permissions, depending on their configuration.

This provides a mechanism for multi-agent execution without requiring every task to be handled by a single agent.

## 10. Development Workflow and Project Management

OpenCode provides capabilities that support software development workflows.

These include:

- File reading and editing.
- Shell command execution.
- Code search and navigation.
- Diff inspection.
- Session management.
- Git-related workflows.
- Project-level configuration.
- Custom commands and reusable instructions.

The platform also provides terminal and server interfaces for interacting with agents.

The exact capabilities available depend on the selected agent, model, tools, permissions, and execution environment.

## 11. User Interface and Deployment

OpenCode provides several ways to interact with its agent system.

| Interface | Purpose |
|---|---|
| Terminal / TUI | Interacts with agents directly from the terminal. |
| Desktop Application | Provides a graphical application for working with OpenCode. |
| Web Interface | Allows interaction through a browser. |
| Server Mode | Runs OpenCode as a service that can be accessed by clients. |
| SDK / API | Allows external applications and scripts to interact programmatically with OpenCode. |
| CLI | Provides commands for configuration, sessions, models, MCP, and debugging. |

The server-based architecture also allows the execution environment to be separated from the user's interface.

This makes it possible to run the agent and its tools on a remote machine while accessing the session through a client.

## 12. Summary

OpenCode is an extensible AI coding agent platform that combines model integration, agent management, native tool execution, permission controls, and external integrations.

Its main capabilities can be summarized as follows:

| Capability Area | Main Features |
|---|---|
| Agent Management | Primary agents, subagents, custom agents, agent-specific configuration. |
| Model Integration | Multiple providers, local models, custom endpoints, model-specific configuration. |
| Native Tool System | File operations, code search, shell, web, user interaction, and content generation tools. |
| Tool Exposure | Direct tool definitions, Code Mode catalog, model-specific filtering. |
| Permission System | Allow, Ask, Deny, resource-based and command-based restrictions. |
| External Integration | MCP servers and plugins. |
| Agent Customization | Skills, custom commands, project instructions, system prompts. |
| Context Management | Conversation history, compaction, summarization, session management. |
| Multi-Agent Execution | Subagent delegation and specialized agent workflows. |
| Development Workflow | File editing, shell execution, code navigation, Git-related workflows. |
| User Interface | TUI, Desktop, Web, CLI, Server, and SDK/API. |
| Deployment | Local and remote server-based execution. |

Overall, OpenCode provides a flexible Harness for building and operating AI coding agents. Its architecture is particularly notable for separating tool registration, model-specific tool selection, permission filtering, and tool execution.

For agentic code security applications, this separation is important because it allows external security tools and repository-analysis services to be integrated while controlling which capabilities are available to each agent.

**Key architectural distinction:** OpenCode's native tool registry, the tools exposed to a particular model, and the tools that the model is authorized to execute are three different layers. They should be evaluated separately when comparing OpenCode with other agent platforms.

# DeepSeek Harness – Harness and Platform Capabilities

## 1. Overview

DeepSeek Harness (DSH) is an open-source, plugin-based platform for building, configuring, and executing AI agents. It provides more than a model interface: it combines agent orchestration, tool registration and execution, workspace access, model integration, context management, multi-agent coordination, and a web-based user interface.

DSH follows a modular architecture based on Cordis and a plugin composition model. Its central design principle is that most platform capabilities are provided through plugins rather than being implemented as one monolithic system.

Its main architectural components include:

| Component | Responsibility |
|---|---|
| Agent Runtime | Executes agent turns, processes model responses, and coordinates tool calls. |
| Plugin System | Registers and composes tools, services, lifecycle hooks, policies, and UI capabilities. |
| Tool System | Defines model-facing tools and manages their registration, availability, and execution. |
| LLM Integration | Connects agents to language models and manages model requests. |
| Workspace and Execution Environment | Provides filesystem, shell, subprocess, and sandbox capabilities. |
| Web UI | Provides session management, preset selection, plugin configuration, and workspace interaction. |
| Cordis Runtime | Provides the underlying plugin and service composition infrastructure. |

DSH supports multiple execution interfaces, including Web, TUI, and headless operation. Its CLI also supports profiles and configuration overlays, allowing different configurations to be assembled for different use cases.

## 2. Agent Management and Configuration

DSH organizes agent behavior through Agent Presets.

An Agent and a Preset are related but different concepts:

- **Agent:** The runtime entity that receives tasks, communicates with an LLM, and invokes tools.
- **Preset:** A predefined composition of plugins, tools, instructions, and execution settings used to configure an Agent session.

DSH provides four main built-in presets:

| Preset | Purpose |
|---|---|
| Standard | General-purpose coding and information tasks, including file operations, shell commands, search, planning, and delegation. |
| PTC | Designed for programmatic orchestration of multiple tool calls through the Programmatic Tool Calling execution model. |
| Minimal | Provides a smaller set of capabilities for basic agent tasks. |
| Creator (Cordis) | Supports creating and customizing DSH capabilities, including plugins and custom presets. |

Custom presets can also be created to combine selected capabilities and instructions.

### Plugin Composition

DSH separates plugins into two major categories:

**Session Plugins**

These are composed for an individual session according to the selected Agent Preset. They provide the capabilities and tools intended for that session.

**Global Plugins**

These provide shared infrastructure and services used across the system and its sessions. Examples include model providers, session persistence, authorization, sandboxing, workspace management, and UI components.

Installing or registering a plugin does not automatically make all its tools available to every Agent. Availability depends on the selected preset, plugin configuration, scope, activation conditions, and execution policies.

## 3. LLM Integration and Model Management

DSH includes an LLM integration layer that separates model connectivity from the Agent's tool and execution logic.

Its built-in infrastructure includes:

- LLM service and provider integration.
- DeepSeek model and account integration.
- API key and credential management.
- Model selection and default-model configuration.
- Model retry mechanisms.
- Sub-agent model discovery and selection.
- Support for routing delegated tasks to configured models.

The Web UI provides model settings for configuring the model used by the Agent.

DSH also supports model selection for sub-agents. Depending on the configuration and authorization policy, a parent Agent can inspect available sub-agent models and select a provider or model for delegated work.

The model provider and the Agent Preset serve different purposes: the provider determines which LLM performs inference, while the preset determines the Agent's available capabilities and execution behavior.

## 4. Native Tool System

Tools provide the interface through which an Agent interacts with its environment.

DSH implements its tool system through plugins. A plugin can register one or more tools, while the runtime determines which registered tools are available to a particular Agent and how they are executed.

This means that a tool being present in the official Tool Catalog does not necessarily mean it is enabled in the Standard preset or exposed to every Agent.

### 4.1 Tool Registration and Exposure

DSH has several distinct levels of tool availability:

| Level | Description |
|---|---|
| Plugin Inventory | All plugins included in or installed into the DSH deployment. |
| Preset Composition | Plugins selected for a particular Agent Preset. |
| Tool Registration | Tool definitions registered by active plugins. |
| Model-facing Tools | Tools actually exposed to the LLM for the current Agent and execution step. |
| Execution and Authorization | Whether a requested tool call is permitted and can be executed in the current environment. |

Tool availability can depend on:

- The selected Agent Preset.
- Whether the plugin is enabled.
- Plugin-specific activation conditions.
- Session and Agent scope.
- Tool restrictions and execution policies.
- The selected execution mode.

Consequently, the official Tool Catalog should be treated as an inventory of published tool definitions, not as the default tool list of a single Agent.

### 4.2 Standard Preset – Native Tool Inventory

The following table represents the Standard Agent's tool inventory based on the Agent's reported available tools, the Standard preset configuration, and the official tool definitions.

These tools use the **Direct/Native execution model** in Standard mode. Here, Native refers to the model-facing tool interface and execution method; it does not mean that every tool is implemented outside the plugin system.

| Tool | Main Purpose |
|---|---|
| `bash` | Executes shell commands in the configured working environment. |
| `read` | Reads file contents. |
| `write` | Creates or writes files. |
| `edit` | Modifies existing files. |
| `read_image` | Reads and processes image files. |
| `glob` | Finds files using path patterns. |
| `grep` | Searches file contents using text patterns. |
| `job_list` | Lists available background jobs. |
| `job_output` | Retrieves output from a background job. |
| `job_kill` | Stops a running background job. |
| `ask_user_question` | Requests additional information or decisions from the user. |
| `create_goal` | Creates an agent goal. |
| `get_goal` | Retrieves goal information and status. |
| `update_goal` | Updates an existing goal. |
| `todo_write` | Creates or updates the Agent's task checklist. |
| `schedule_create` | Creates a scheduled task. |
| `schedule_edit` | Modifies an existing scheduled task. |
| `schedule_list` | Lists scheduled tasks. |
| `schedule_view` | Retrieves details of a scheduled task. |
| `skill` | Loads and uses an available skill. |
| `plugin_manager` | Manages plugins through the plugin-management interface, subject to its activation conditions. |
| `present` | Presents completed files and other deliverables to the user. |
| `web_fetch` | Retrieves content from web pages. |
| `web_search` | Searches the web for information. |
| `workflow` | Executes a workflow script for coordinating agent tasks and sub-agents. |
| `working_directory` | Inspects or manages the Agent's working-directory context. |
| `subagent` | Creates a sub-agent to perform a delegated task. |
| `subagent_fork` | Creates a forked sub-agent execution. |
| `list_agents` | Lists agents in the current delegation tree. |
| `list_subagent_models` | Inspects available model routes for sub-agent selection. |
| `send_message` | Sends a message to another agent. |
| `wait_agent` | Waits for an agent or delegated task to provide an update. |
| `list_mcp_resources` | Lists resources exposed by configured MCP servers. |
| `list_mcp_resource_templates` | Lists available MCP resource templates. |
| `read_mcp_resource` | Reads a resource provided by an MCP server. |

**Tool inventory note:** The Standard Agent's latest self-reported list contained 34 tools and included `list_subagent_models`, but did not include `web_search`. The Standard `tool-web` plugin description and official Tool Catalog identify both `web_search` and `web_fetch`. Therefore, `web_search` is included above as a Standard-associated tool, with its exact exposure in the inspected session requiring a runtime check.

Some tools are also subject to additional conditions. For example, `plugin_manager` is conditionally enabled depending on the session's profile context.

### 4.3 Native and PTC Execution Models

DSH supports two distinct approaches to tool execution.

**Native Execution**

In Native mode, the Agent receives the available tool definitions directly as part of the model request. The model can select and invoke those tools through normal tool calls.

The Standard preset uses this execution model.

**Programmatic Tool Calling (PTC)**

PTC changes how the model interacts with tools.

Instead of exposing every underlying tool as a separate top-level tool call, the PTC execution model exposes `run_code` to the model. The model writes a program that invokes other available tools through a generated SDK inside the PTC runtime.

This approach supports:

- Combining multiple tool calls in one program.
- Processing tool results programmatically.
- Filtering, organizing, and summarizing results.
- Reducing repeated model interaction for mechanical operations.
- Running eligible sub-calls concurrently.

PTC is an execution model, not simply another category of tools. The tools available through its runtime depend on the configured scope and generated SDK.

The Standard preset uses Native execution rather than the PTC executor. The existence of PTC-related infrastructure or workflow plugins in the Standard composition does not mean that Standard uses `run_code` as its primary tool interface.

### 4.4 Additional Official Tools

The official Tool Catalog for DSH includes tools beyond those reported by the Standard Agent.

Examples include:

| Tool | Main Purpose | Availability |
|---|---|---|
| `run_code` | Executes programs that orchestrate other tools through PTC. | PTC preset / PTC execution |
| `exit_plan_mode` | Submits a plan for review and approval. | Planning capability |
| `apply_patch` | Applies patch-based file modifications. | Depends on filesystem configuration |
| `stagehand_act` | Performs browser actions through Stagehand. | Experimental browser plugin |
| `stagehand_extract` | Extracts structured information from web pages. | Experimental browser plugin |
| `stagehand_navigate` | Navigates browser pages. | Experimental browser plugin |
| `stagehand_observe` | Observes browser page state and available interactions. | Experimental browser plugin |
| `stagehand_screenshot` | Captures browser screenshots. | Experimental browser plugin |
| `stagehand_tabs` | Inspects and manages browser tabs. | Experimental browser plugin |
| `plugin_market` | Searches and interacts with the plugin marketplace. | Optional; disabled in inspected Standard configuration |
| `str_replace_editor` | Provides a separate interface for viewing and editing files. | Additional official plugin |
| `terminal_open` | Opens a persistent terminal session. | Optional terminal plugin |
| `terminal_read` | Reads persistent terminal output. | Optional terminal plugin |
| `terminal_send` | Sends input to a persistent terminal session. | Optional terminal plugin |
| `terminal_list` | Lists persistent terminal sessions. | Optional terminal plugin |
| `terminal_close` | Closes a persistent terminal session. | Optional terminal plugin |
| `terminal_signal` | Sends a signal to a terminal process. | Optional terminal plugin |
| `create_worktree` | Creates a separate Git worktree for isolated changes. | Experimental worktree capability |
| `subagent_oar` | Delegates a task to a configured external agent runtime. | Experimental external-agent integration |
| `team_task_create` | Creates a task in the agent-team task board. | Team collaboration capability |
| `team_task_get` | Retrieves a team task. | Team collaboration capability |
| `team_task_list` | Lists team tasks. | Team collaboration capability |
| `team_task_update` | Updates a team task. | Team collaboration capability |
| `session_search` | Searches stored session information. | Optional session-query plugin |
| `session_trace` | Traces session information. | Optional session-query plugin |
| `cordis_inspect_list` | Inspects available Cordis components. | Cordis development capability |
| `cordis_inspect_query` | Queries Cordis runtime information. | Cordis development capability |
| `load_workspace_dependencies` | Loads workspace dependency information. | Optional workspace capability |

The catalog also contains additional tools and alternative implementations. Their presence in the catalog does not make them part of the Standard Agent's default tool set.

## 5. External Tool Integration

### 5.1 Model Context Protocol (MCP)

DSH includes an MCP integration layer that allows external MCP servers to provide tools and resources to Agents.

The inspected deployment includes an MCP client plugin and an MCP server management interface.

MCP-related capabilities include:

- Connecting to external MCP servers.
- Managing MCP server configurations.
- Exposing external MCP tools to Agents.
- Listing MCP resources and resource templates.
- Reading resources from configured MCP servers.

The inspected environment also includes the Codebase Memory MCP integration (`mcp-cbm`), allowing DSH to connect to the Codebase Memory server.

MCP tools are external capabilities. They should be distinguished from the tools provided by DSH's own official plugins.

### 5.2 Plugins

Plugins are the primary extension mechanism in DSH.

A plugin can provide:

- Tool definitions.
- Runtime services.
- Lifecycle hooks.
- System prompt extensions.
- Execution policies.
- UI components.
- Configuration settings.
- Integration with external services.

DSH includes a plugin-management interface for installing, enabling, disabling, and configuring plugins.

The plugin marketplace provides a mechanism for discovering and managing additional extensions. In the inspected Standard configuration, the `tool-plugin-market` session plugin was disabled, although plugin-management functionality was available under its configured conditions.

### 5.3 Custom Extensions

The Cordis-based architecture allows developers to extend the Harness by creating plugins and composing existing services and tools.

The Creator preset is specifically intended for customizing DSH through agent-assisted development of plugins and custom presets.

This makes it possible to add project-specific tools, integrations, policies, and UI capabilities without changing the overall architecture of the Harness.

## 6. Skills and Agent Customization

DSH supports reusable Skills that provide specialized instructions and workflows to Agents.

The Standard preset includes the skill infrastructure and the `skill` tool.

Skills can provide:

- Domain-specific instructions.
- Reusable procedures.
- Specialized workflows.
- Supporting reference material.
- Guidance for using particular tools or integrations.

The plugin architecture also allows system prompts and Agent instructions to be extended through dedicated plugins.

Skills and plugins serve different purposes: Skills primarily provide reusable knowledge and instructions, while plugins can introduce executable tools, services, policies, and other runtime capabilities.

## 7. Context and Session Management

DSH includes several mechanisms for managing Agent context and session state.

### Context Compaction

The Standard preset includes:

- `compaction-basic`
- `command-compact`
- `tool-result-pruner`

These components help control context growth by compacting conversation history and reducing the size of tool results.

The inspected Standard configuration includes a tool-result pruning threshold and settings for retaining selected portions of large outputs.

### Session Persistence

The global plugin inventory includes session persistence and storage components.

These provide infrastructure for retaining session data and restoring session state.

### Session Query

An additional official plugin provides tools for searching and inspecting session history. This capability is separate from the default Standard tool inventory in the inspected configuration.

Together, these mechanisms support longer-running tasks and reduce the need to repeatedly process large amounts of previous conversation and tool output.

## 8. Multi-Agent Execution and Collaboration

DSH supports sub-agent delegation and coordinated agent execution.

The Standard preset includes sub-agent and agent-control capabilities.

A parent Agent can:

- Create sub-agents.
- Delegate independent tasks.
- Select an available model route when authorized.
- Send messages to delegated agents.
- List agents in its delegation tree.
- Wait for results or updates.
- Manage delegated execution.

DSH also provides a workflow tool for programmatic orchestration.

The `workflow` tool allows an Agent to write a JavaScript workflow that coordinates multiple sub-agents. It supports operations such as:

- Running independent tasks concurrently.
- Processing collections of tasks through multiple stages.
- Combining results from delegated tasks.
- Organizing execution into named phases.
- Returning structured results.

Additional team collaboration plugins provide task-board functionality for creating, listing, retrieving, and updating tasks shared across agents. These are separate from the standard sub-agent delegation tools.

## 9. Workflow and Automation

DSH provides several mechanisms for organizing and automating Agent work.

### Agent Workflows

The workflow infrastructure supports multi-step execution and programmatic orchestration of sub-agents.

It is useful for tasks such as:

- Analyzing multiple source files.
- Performing parallel repository reviews.
- Processing large sets of findings.
- Running multiple independent investigations.
- Combining results from different agents.

### Scheduled Tasks

The Standard preset includes scheduling tools:

- `schedule_create`
- `schedule_edit`
- `schedule_list`
- `schedule_view`

These allow the Agent to create and manage scheduled tasks through the scheduling subsystem.

The Web UI also provides an Automation Tasks section for managing automation-related functionality. In the inspected environment, no active automation tasks were configured.

## 10. Execution Environment, Permissions, and Security

DSH separates tool registration from the authorization and execution of tool calls.

Its global plugin inventory includes infrastructure for:

- Shell execution.
- Filesystem access.
- Subprocess management.
- Sandbox execution.
- Sandbox policies.
- User approval.
- Permission presets.
- Shell environment configuration.
- Tool-call timeout policies.
- Session and execution logging.

### Sandbox and Execution Control

The sandbox infrastructure provides an execution boundary for supported operations.

Shell and filesystem tools interact with the configured working environment rather than being independent capabilities without runtime constraints.

The exact restrictions depend on the active sandbox, execution environment, and policy configuration.

### Permissions and Approval

DSH includes authorization and user-approval components.

These mechanisms can control whether particular operations require approval before execution.

The inspected UI also exposes an experimental **Auto Authorization Review** feature. It uses a model to review tool calls against the user's intent, allowing permitted calls to proceed while holding denied calls for user approval.

This feature is experimental and should not be treated as equivalent to a fully enabled security policy in every deployment.

### Plan Mode

The Standard preset includes planning functionality.

Plan mode supports a more restrictive planning phase in which the Agent explores and prepares a plan before moving to execution.

The plan can be submitted for user review and approval through `exit_plan_mode`.

Planning restrictions and tool permissions are separate concerns: entering plan mode does not itself replace the underlying authorization policy.

## 11. Runtime and Deployment

DSH provides multiple ways to run the Harness.

The inspected CLI supports:

- Web interface execution.
- TUI execution.
- Headless execution.
- Named profiles.
- Configuration overlays.
- Configuration inspection and schema dumping.

The profile mechanism allows a base configuration to be extended or modified through additional configuration layers.

This is useful for maintaining separate configurations for different agents, environments, and execution requirements.

The deployment also includes workspace, sandbox, subprocess, and remote-access infrastructure. The actual execution boundary and available integrations depend on the deployment configuration.

## 12. Web UI and User Interface

DSH provides a web-based interface for managing Agent sessions and platform capabilities.

The inspected UI includes the following main areas:

| UI Area | Capabilities |
|---|---|
| New Session | Starts a new Agent session. |
| Plugins | Installs, enables, disables, and configures plugins. |
| Automation Tasks | Manages automation-related tasks. |
| Workspaces | Provides access to workspace-related functionality. |
| Agent Presets | Selects and manages Standard, PTC, Minimal, Creator, and custom presets. |
| Models | Configures model-related settings. |
| Built-in Plugins | Inspects plugins shipped with the deployment. |
| General Settings | Manages general application settings. |

### Built-in Plugin Management

The Built-in Plugins page separates plugins into:

- Session Plugins, composed by Agent Presets.
- Global Plugins, shared across the system and its sessions.

It also displays plugin status and configuration information, including whether a plugin is disabled or included through a preset.

This interface is useful for distinguishing the complete deployment inventory from the plugins actually composed for a particular Agent session.

### Built-in Plugin Settings

The inspected deployment provides settings for several built-in plugin groups:

- Sub-agent configuration, including recursion depth, agent count, and model selection.
- Web search and fetch provider selection.
- Agent loop configuration.
- Shell execution time and output limits.

### Experimental Features

The inspected UI also exposes optional experimental capabilities, including:

- Voice input using local transcription.
- Custom plugin indexes.
- Automatic authorization review.
- Change requests and Git worktrees.

The Change Requests and Worktrees feature supports reviewing local changes and isolating work in separate worktrees. Its GitHub-related functionality requires the appropriate GitHub CLI configuration.

These features are optional and should be distinguished from the default Standard Agent capabilities.

## 13. Summary

DeepSeek Harness is a modular, plugin-based Agent platform that combines model integration, tool execution, workspace management, context handling, multi-agent orchestration, and a configurable user interface.

Its main capabilities can be summarized as follows:

| Capability Area | Main Features |
|---|---|
| Agent Management | Four built-in presets: Standard, PTC, Minimal, and Creator; custom presets and plugin composition. |
| Model Integration | Model and provider configuration, credential management, model selection, and sub-agent model routing. |
| Tool System | Plugin-registered tools, Native execution, PTC execution, and configurable tool availability. |
| External Integration | MCP clients, external MCP tools and resources, plugin marketplace, and custom integrations. |
| Agent Customization | Skills, system prompts, instructions, plugins, and custom presets. |
| Context Management | Context compaction, tool-result pruning, session persistence, and session-query capabilities. |
| Multi-Agent | Sub-agent delegation, agent communication, model selection, and workflow orchestration. |
| Automation | Scheduled tasks, workflow execution, and automation-related UI functionality. |
| Security and Execution | Sandbox infrastructure, permissions, approval mechanisms, execution policies, and plan mode. |
| Runtime and Deployment | Web, TUI, headless execution, CLI profiles, configuration overlays, and workspace management. |
| User Interface | Session management, plugin configuration, preset selection, model settings, workspaces, and experimental features. |

Overall, DeepSeek Harness provides an extensible environment for building and operating AI agents. Its plugin-based architecture separates the Agent's capabilities from the underlying execution infrastructure, while its Native and PTC modes provide different approaches to model-tool interaction.

For code-security workflows, this architecture makes it possible to combine repository access, shell execution, external MCP services such as Codebase Memory, specialized skills, and multi-agent workflows within a configurable Harness.