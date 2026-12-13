# Concepts -
1. [AI agents](#ai-agents)
2. [What is Loop engineering?](#what-is-loop-engineering)
3. [What is Harness engineering?](#what-is-harness-engineering)
4. [Prompt engineering vs Context engineering vs Harness engineering](#prompt-engineering-vs-context-engineering-vs-harness-engineering)
5. [What is agent memory?](#what-is-agent-memory)
   * [Memory Management in Agentic systems](#memory-management-in-agentic-systems--)
   * [Core Memory Types](#core-memory-types)
   * [How these memory types are split between short-term and long-term purposes](#here-is-how-these-memory-types-are-split-between-short-term-and-long-term-purposes)
7. [Backpressure and rate limiting](#what-is-backpressure-and-rate-limiting-why-is-it-imposed)
8. [Why is session state management required for agentic workflows?](why-is-session-state-management-critical-for-agentic-workflows)
9. [How to build stateful experience with stateless agentic app for production?](#how-to-build-stateful-experience-with-stateless-agentic-app-for-production)
10. [Stateful vs stateless AI agents](#stateless-vs-stateful-ai-agents)
11. [What is MCP?](#what-is-mcp)
    * [Architecture](#architecture)
    * [The key participants in the MCP architecture](#the-key-participants-in-the-mcp-architecture-are)
    * [What Problem Direct Tool Use Fails to Solve](#what-problem-direct-tool-use-fails-to-solve)
    * [Key Advantages of MCP](#key-advantages-of-mcp)
    * [When to Skip MCP](#when-to-skip-mcp)
    * [How does MCP solves the problem of lack of tool discovery problem arising from direct tool use?](#how-does-mcp-solves-the-problem-of-lack-of-tool-discovery-problem-arising-from-direct-tool-use)
      * [The Direct Tool Use Bottleneck (Tight Coupling)](#1-the-direct-tool-use-bottleneck-tight-coupling)
      * [How MCP Solves It (Runtime Decoupling)](#2-how-mcp-solves-it-runtime-decoupling)
      * [Side-by-Side Comparison](#side-by-side-comparison)
      * [Practical Example: Updating a Database Tool](#practical-example-updating-a-database-tool)
13. [When to use Managed API vs Open Source LLMs?](#when-to-use-managed-api-vs-open-source-llms)
    * [The Modern Alternative: The Hybrid Approach](#the-modern-alternative-the-hybrid-approach)
    * [Key data governance areas to consider to make the right choice](#key-data-governance-areas-to-consider-to-make-the-right-choice)
14. [What is PII redaction?](#what-is-pii-redaction)

## AI agents
An agent is an autonomous software system that can perceive its environment, makes independent decisions through reasoning, takes actions using tools / APIs in multiple steps in loop to achieve a goal.

How AI Agents Work?

AI agents function through a continuous reasoning loop: 
* Plan: The agent breaks a main goal down into smaller, sequential steps.
* Act: It uses external tools, software functions, or database queries to execute a step.
* Observe: It looks at the resulting output or change in the environment.
* Adapt: It evaluates progress and decides the next action until the task is complete.

Core Components:

* The Brain: Usually powered by a large language model (LLM) or foundation model that handles logic and language processing.
* Memory: Short-term and long-term storage that allows the agent to recall past actions, user preferences, and prior context.
* Tools: External capabilities like code execution environments, web browsers, calculators, or specific APIs.
* Planning / Orchestration: Rules and structures that guide how the agent splits work and corrects errors.


References:
1.  [What are AI agents? (Google Cloud)](https://cloud.google.com/discover/what-are-ai-agents)
2.  [Architecting Agent Memory: Principles, Patterns, and Best Practices — Richmond Alake, MongoDB (Tech Talk)](https://youtu.be/W2HVdB4Jbjs?si=-H16PSXUBv8hzmZX)
3.  [AI agents explained (Google Cloud)](https://youtu.be/Zqno_vux6d8?si=j9kLAOUmwVZTi4af)



## What is Loop engineering?
* Loop engineering is the practice of designing automated iterative workflows where AI agents act, observe, verify, and self-correct their outputs until a goal is met, shifting the developer's role from writing single prompts to building self-governing control loops. 

### Core Components of Loop Engineering:
* **Intent / Purpose:** A clearly defined user goal or target outcome that establishes the boundary of what the agent needs to achieve. 
* **Action:** The operational step where the agent executes a task, such as writing code, calling an API, or searching a database. 
* **Observation / Verifier:** An external evaluation mechanism or tool (like a compiler, linter, or test suite) that checks if the output satisfies the objective.
* **Feedback & Adjustment:** The process where error logs or critique results are fed back into the agent so it can revise its subsequent steps. 
* **Stopping Condition:** Explicit termination logic that stops the recursive cycle once success is reached or a compute-budget limit is hit. 


### Prompt Engineering vs. Loop Engineering -
* **Prompt Engineering:** Focuses on optimizing a single instruction for a one-off model response, requiring humans to manually re-prompt upon failure.
* **Loop Engineering:** Focuses on orchestrating the entire multi-step lifecycle, allowing the system to dynamically self-prompt and correct errors over a long-running execution

### Building AI agents vs loop engineering - 

* An **AI agent** is the autonomous entity powered by a large language model that reasons and executes tasks 
* While **loop engineering** is the architectural practice of designing the iterative control systems, triggers, and stop rules that guide that agent through multiple execution cycles.

AI Agent -

* Definition: The actor or runtime intelligence that perceives a goal, invokes tools, and processes information.
* Core Role: Acts as the reasoning engine; it decides what step or tool call to make next based on the current context.
* Scope: Focuses on the "who" or "what" executing the task.

Loop Engineering -

* Definition: The software design and harness engineering used to build the repeating cycle (act, observe, evaluate, repeat).
* Core Role: Manages the scaffolding—such as trigger conditions, verification steps, state persistence, and guardrails to stop infinite loops.
* Scope: Focuses on the "how" the system controls, costs-manages, and scopes the agent's autonomous runtime.

References -
* [What is Loop engineering - IBM](https://www.ibm.com/think/topics/loop-engineering)

## What is Harness engineering?

* Harness engineering is the practice of building the structured environment, tools, and feedback loops around an AI model so it can run reliably as an autonomous agent.
* Defined as Agent = Model + Harness, it moves past simple prompt or context tuning to govern execution, verify outputs, and prevent repeat mistakes

### Core Components:
* Guides (Feedforward): Rules, system instructions, and architecture boundaries that steer the agent before it acts.
* Sensors (Feedback): Custom linters, tests, and validation loops that let the agent self-correct its errors.
* State Management: Persistent logs and file-based records so an agent recovers cleanly across sessions.
* Tool Orchestration: Sandboxes, Model Context Protocol (MCP) servers, and sub-agent spawning that expand functional range safel

### Evolution Beyond Prompting:
* Prompt Engineering: Optimizes a single response or turn.
* Context Engineering: Manages what information fits inside the active window.
* Harness Engineering: Designs the operational world and safety constraints for multi-hour, autonomous tasks


References -
* [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html)
* [Harness design for long-running application development - Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)
* [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
* [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
* [How to build a better agent harness with traces and evals](https://arize.com/blog/improve-ai-agents-traces-evals-harness/)


## Prompt engineering vs Context engineering vs Harness engineering
Prompt engineering, context engineering, and harness engineering represent three progressive layers of applied AI development. Prompt engineering shapes model behavior through instruction text, context engineering curates the knowledge and data fed into the window, and harness engineering builds the outer operational system and controls for safety and reliability

### Prompt Engineering -
* **Focuses on** the precise wording, role assignments, tone constraints, and few-shot examples of a single interaction.
* **Asks the question:** "How should I phrase this instruction so the model understands what to do?"
* **Operates at** the text and message level.
* **Fails when** the wording is ambiguous or instructions conflict

### Context Engineering -
* **Focuses on** managing the information ecosystem, memory, retrieval results (RAG), and tool outputs loaded into the model's window.
* **Asks the question:** "What exact data, files, or background facts does the model need to see right now?"
* **Operates at** the data architecture and token management level.
* **Fails when** data is stale, irrelevant, or causes context rot/overflow


### Harness Engineering -
* **Focuses on** the deterministic software scaffolding, execution loops, permissions, sandboxes, and human-in-the-loop approval gates surrounding the AI agent.
* **Operates at** the system infrastructure and workflow governance level.
* **Fails when** the system lacks proper retries, evaluation loops, or safety guardrails.


### Key Differences:
| Dimension |	Prompt Engineering	| Context Engineering |	Harness Engineering |
|:--------:|:--------:|:--------:|:--------:|
| Core Focus|	Instructions & Behavior	| Knowledge & Memory	| Control & System Reliability |
| Primary Domain	| Linguistics & Phrasing |	Data Architecture & Retrieval |	Software Architecture & Sandboxing |
| Scope	| Single prompt/turn	| Dynamic data streams/window	| Full operational | lifecycle/loops |


References -
* [Harness Engineering vs Prompt Engineering vs Context Engineering - Atlan](https://atlan.com/know/harness-engineering-vs-prompt-engineering/)
  

## What is Agent Memory?
It is the persistent cognitive architecture that lets an agent -
* accumulate knowledge
* maintain contextual awareness
* adapt its behavior based on historical interactions and learned experiences

### Memory Management in Agentic systems -
* Memory makes agents reliable, capable and believable
* Memory management refers to systemic organization, persistence and retrieval of different types of information needed by an agent to function effectively across interactions and sessions.

  References -
  * [Architecting Agent Memory: Principles, Patterns, and Best Practices — Richmond Alake, MongoDB (Tech Talk)](https://youtu.be/W2HVdB4Jbjs?si=-H16PSXUBv8hzmZX)
  * [Blog - Bringing Attention To Memory In AI Agents and Agentic Systems (MongoDB)](https://www.mongodb.com/resources/basics/artificial-intelligence/agent-memory)

### Core Memory Types
* **In-Context Memory (Working Memory):** This is the agent’s active, volatile "scratchpad" (analogous to RAM or the LLM's context window). It holds the immediate conversation history, active system prompts, current scratchpad notes, and loaded files for the current task. It disappears or resets when a session ends. 
* **Episodic Memory:** This stores specific past experiences, events, and interactions arranged with a temporal context (what happened, in what order, and when). Agents use episodic memory to recall prior user queries, individual case histories, or past multi-step mistakes so they can learn from them. It is typically implemented using vector databases or document stores with timestamps and metadata.
* **Semantic Memory:** This represents generalized, long-term factual knowledge about the world, domain rules, business glossaries, or enterprise definitions independent of any specific personal interaction. It helps ground the agent's responses in static truths and is often stored via knowledge graphs, relational databases, or RAG (Retrieval-Augmented Generation) systems.
* **Procedural Memory:** This encodes "how-to" knowledge, automated skills, workflows, tool-usage patterns, and routing logic. It dictates the rules or action steps the agent follows (such as code scripts, prompt-based behavior rules, or multi-step execution graphs) to prevent repetitive deliberation.
* **Organisational or Shared Context Memory:** Frequently used in enterprise settings, this provides governed data definitions, cross-system entity identities, data lineage, and access-control policies shared across multiple agents or user sessions.


### Here is how these memory types are split between short-term and long-term purposes:

#### Short-Term Memory
Short-term memory is volatile, immediate, and has a strict capacity limit. It is used for active processing and disappears once the current task or session concludes.
* **In-Context Memory (Working Memory):** This is the primary short-term memory source. It dynamically manages the active conversation turn, recent tool outputs, and current prompt instructions within the LLM's context window.

#### Long-Term Memory
Long-term memory is persistent, searchable, and retains information indefinitely across different sessions, days, or weeks. It relies on external storage like databases.
* **Episodic Memory:** Used for long-term recall of experiences. It allows an agent to look back at what it did in a previous session days ago to maintain continuity.
* **Semantic Memory:** Used for long-term retention of facts. It holds permanent world knowledge, company documents, or user profiles that don't change frequently.
* **Procedural Memory:** Used for long-term retention of skills. It stores the permanent code, tools, and workflow rules that dictate how the agent functions.

### Quick Comparison

| Memory Type	| Purpose	| Lifespan	Typical Storage|
|---|---|---|
| In-Context (Working)	| Short-Term	| Single Session / Task |	LLM Context Window (RAM)|
| Episodic	| Long-Term	| Persistent (Across Sessions)	| Vector Databases (with Timestamps)|
| Semantic	| Long-Term	| Permanent	| Knowledge Graphs / Vector DBs |
| Procedural	| Long-Term	| Permanent	| Code / System Prompts / Graphs|

**Reference -**
* [Article - Types of AI Agent Memory: Semantic, Episodic, Procedural, In-Context - Atlan](https://atlan.com/know/types-of-ai-agent-memory/)

## What is backpressure and Rate limiting? Why is it imposed?

* In agentic systems—AI architectures where autonomous agents use tools, call APIs, and reason over multiple steps—backpressure and rate limiting are critical flow-control mechanisms
used to prevent system failures, manage API costs, and handle uneven workloads.
* They ensure that agents do not overwhelm downstream services (like LLM providers or databases) with more requests than they can process.

### What is AI agent rate limiting?
* AI agent rate limiting involves controlling how frequently agents make API calls, access resources, and consume credits to prevent service disruptions, manage costs, and stay within provider quotas.

### LLM API vs AI agent rate limiting?

#### LLM API rate limits -

* LLM API rate limits (e.g., GPT-4, Claude) focus on protecting infrastructure, restricting RPM (requests per minute) and TPM (tokens per minute)
* These are enforced at provider side to protect GPUs, prevent abuse, ensure stability.
* Metrics: Rigid limits on RPM, TPM, and concurrent requests
* LLM API limits are about system capacity (how many requests to the model)

#### AI Agent Rate Limits (Application/Agent Side) -
* Agent rate limits are more dynamic, managing autonomous, multi-step workflows that generate unpredictable bursts of traffic, often requiring context-aware, adaptive rate limiting (ARL) rather than simple thresholds
* Goal: Manage budget, control complex, multi-step reasoning processes, and prevent runaway agents.
* Metrics: More granular; often tracks tokens per agent, total tokens per task, and cost per workflow.
* Agent rate limits are about application behavior (how much reasoning/token usage the agent is allowed)

References -
* https://fast.io/resources/ai-agent-rate-limiting/
* https://stackoverflow.com/questions/69697796/what-is-the-difference-between-rate-limiting-and-back-pressure
* [How AI Agents Are Changing API Rate Limit Approaches](https://nordicapis.com/how-ai-agents-are-changing-api-rate-limit-approaches/#:~:text=Traditional%20approaches%20to%20rate%20limiting,indicating%20a%20typical%20DDoS%20attack)


## Why is session state management critical for agentic workflows?
* Allows agents to track goals across interactions
* Enables coherent conversations, interactions, retain context, provide personalized experiences
* Without state management, each prompt is handled in isolation, making it impossible for the agent to refer prior context, track ongoing tasks.


## How to build stateful experience with stateless agentic app for production?
* Since cloud environments, need applications to be stateless and scalable, the solution is to externalize state to a persitent storage
* This lets an agent to reconstruct prior context e.g., build conversation history on demand, delivering a seamless stateful experience while keeping the agentic app itself stateless for scalability and resilience.

Reference -
* [Effectively building AI agents on AWS Serverless](https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-agentcore-memory-building-context-aware-agents/#:~:text=The%20memory%20problem%20in%20AI%20agents&text=When%20implementing%20memory%20for%20AI,patterns%20that%20matter%20to%20users.)
* [Amazon Bedrock AgentCore Memory: Building context-aware agents](https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-agentcore-memory-building-context-aware-agents/#:~:text=The%20memory%20problem%20in%20AI%20agents&text=When%20implementing%20memory%20for%20AI,patterns%20that%20matter%20to%20users.)

## Stateless vs stateful AI agents
Stateful AI agents -
* Stateful AI agents retain memory of past interactions (context) to inform future decisions, allowing for context-aware, complex, multi-turn, and personalized tasks/ conversations over time

Stateless agents -
* Stateless agents treat each request independently with no memory, offering faster, simpler, and more scalable performance suitable for isolated tasks

Key differences -
1. Memory & context:
   - Stateful agents store user preferences, conversation history and intermediate steps. 
   - Stateless agents (like goldfish) forget everything between interactions, requiring full context in every request.
2. Use case:
   - Stateful: Personalized assistants, complex workflow orchestration, multi-step planning.
   - Stateless: Single-turn Q&A, simple chatbots, spam filters.
3. Scalability:
   - Stateless systems are easier to scale using load balancing, as any server can handle a new request.
   - Stateful systems are harder to scale because they require managing session data across requests.
4. Performance:
   - Stateful agents are more complex to implement and resource-intensive.
   - Stateless agents are typically faster and cheaper.

**References -**
* https://tacnode.io/post/stateful-vs-stateless-ai-agents-practical-architecture-guide-for-developers

## What is MCP?
* MCP (Model Context Protocol) is an open-source standard for connecting AI applications to external systems.
* Using MCP, AI applications like Claude or ChatGPT can connect to data sources (e.g. local files, databases), tools (e.g. search engines, calculators) and workflows (e.g. specialized prompts)—enabling them to access key information and perform tasks.
* While direct tool use (like hardcoded function calling or custom API integrations) works well for isolated, single-app scripts, MCP **solves specific architectural and scaling problems** that direct tool use creates

### Architecture:
* MCP follows a client-server architecture where an MCP host — an AI application like Claude Code or Claude Desktop — establishes connections to one or more MCP servers.
* The MCP host accomplishes this by creating one MCP client for each MCP server. Each MCP client maintains a dedicated connection with its corresponding MCP server.

### The key participants in the MCP architecture are:
* **MCP Host:** The AI application that coordinates and manages one or multiple MCP clients
* **MCP Client:** A component that maintains a connection to an MCP server and obtains context from an MCP server for the MCP host to use
* **MCP Server:** A program that provides context to MCP clients

### What Problem Direct Tool Use Fails to Solve
1. **The N × M Integration Explosion (Lack of Standardization)**
    * **Direct Tool Use:** If you have **N** AI applications (e.g., Claude, a custom enterprise bot, an IDE assistant) and **M** external tools (e.g., GitHub, Jira, Slack, PostgreSQL), you have to write and maintain **N × M** custom integrations, custom authentication handlers, and tool wrappers.
    * **MCP Solution:** MCP acts as a universal adapter layer. You write an MCP server for a tool once, and any MCP-compliant AI client can immediately discover and use it. For **N** apps and **M** services, you only need **N clients + M servers**.

2. **Lack of Dynamic Tool Discovery**
    * **Direct Tool Use:** Tools must be statically written, defined, and hardcoded into the application code or baked into the prompt's initial setup. If a tool updates its schema or a new tool is added, you have to rewrite and re-deploy the application code.
    * **MCP Solution:** MCP clients can dynamically discover available tools, resources, and schemas from an MCP server **at runtime**.

3. **Scattered and Inconsistent Error Handling & Context Management**
    * **Direct Tool Use:** APIs return raw HTTP status codes or messy payloads that the LLM often misinterprets, and state/session management across multi-turn tool calls is left entirely up to the developer to stitch together.
    * **MCP Solution:** MCP provides a structured, semantic feedback and protocol layer (via JSON-RPC over stdio, HTTP SSE, or WebSockets) so agents receive clear, actionable responses.

4. **Decoupling Business Logic from the LLM Context Window**
    * **Direct Tool Use:** Complex multi-step workflows often force developers to stuff heavy orchestration logic, API wrappers, or prompt chains directly into the AI's context or system prompt.
    * **MCP Solution:** MCP shifts complex execution layers and business workflows out of the prompt and into the modular MCP server, keeping the AI focused on decision-making rather than plumbing.

### Key Advantages of MCP
  * **Universal Interoperability:** Use a single client-server protocol across multiple LLMs, IDEs, and agent frameworks without rewriting integrations.
  * **Modular Architecture:** Databases, internal SaaS apps, and local file systems can be exposed as plug-and-play MCP servers.
  * **Language & Transport Agnostic:** Built with support for multiple SDKs (Python, TypeScript, Java, C#) and transport methods like stdio, HTTP SSE, and WebSockets.
Ecosystem Growth: Backed by a rapidly growing library of pre-built community and enterprise servers.

### When to Skip MCP
  * If you are building a single application that only needs to call a couple of known local APIs or CLI commands, writing a direct integration or executing standard CLI tools can be lighter and simpler than setting up an MCP server infrastructure

## How does MCP solves the problem of lack of tool discovery problem arising from direct tool use?
* MCP solves the lack of dynamic tool discovery by decoupling the AI application from the tool definitions through a standardized runtime handshake, eliminating the need to hardcode schemas or redeploy your agent whenever external APIs change. 

* In traditional direct tool use, your application code acts as a rigid adapter. With the Model Context Protocol (MCP), your application acts as a generic client that learns what tools exist and how to call them on the fly. [1, 2, 3]


### 1. The Direct Tool Use Bottleneck (Tight Coupling)
When you wire tools directly into an LLM application (e.g., via standard OpenAI/Anthropic function calling):

* **Static definitions:** You must explicitly write JSON schemas, parameter descriptions, and wrapper functions inside your agent's codebase.
* **Fragile deployments:** If a downstream service adds a new parameter, renames a field, or launches a new endpoint, your agent's hardcoded schema breaks. You must edit your application code, run tests, and trigger a full CI/CD redeployment just to reflect that upstream change.
* **N×M integration problem:** If you have 5 AI applications and 10 internal tools, you have to maintain 50 custom glue-code integrations.
 

### 2. How MCP Solves It (Runtime Decoupling)
MCP introduces a standardized JSON-RPC layer between the MCP Host/Client (your AI app) and the MCP Server (a lightweight wrapper around your tool or database):
* **Initialization & Handshake:** When your AI application starts up or opens a session, the MCP client connects to configured MCP servers.
* **Dynamic Discovery (tools/list):** Instead of reading hardcoded schemas from your app's source code, the client sends a standardized tools/list request to the MCP server. The server responds with a live manifest of its available tools, natural-language descriptions, and input JSON schemas.
* **Dynamic Prompt Injection:** The host application takes that live manifest and injects the tool definitions into the LLM's context window (or indexes them for on-demand search if the catalog is large).
* **Standardized Execution (tools/call):** When the LLM decides to use a tool, the MCP client forwards the structured arguments via a generic tools/call payload. The MCP server handles the actual execution and returns the result.


### Side-by-Side Comparison

| Dimension |	Direct Tool | Use	MCP Solution|
|---|---|---|
|Where schemas live	| Hardcoded inside the AI application codebase	| Hosted externally on the MCP Server|
|Adding a new tool	| Edit app code, update prompt setup, redeploy app	| Register tool on MCP server; client discovers it automatically|
|Updating a schema	| Breaks app until code is updated and redeployed	| Server updates its manifest; client pulls new schema on next session|
|Ownership boundary	| AI team maintains wrappers for every external | API	Tool/domain teams own their MCP server; AI team owns the client|

### Practical Example: Updating a Database Tool
Imagine an internal Postgres MCP server exposes a query_sales tool:

* **Without MCP:** If the data team adds a mandatory region filter to the query logic, your agent will fail with validation errors until you modify your agent's Python/TypeScript function definitions and redeploy.
* **With MCP:** The data team updates the schema on their MCP server. The next time your agent initiates a session (or receives a notifications/tools/list_changed event from the server), your MCP client automatically fetches the updated JSON schema containing the region parameter—with **zero code changes or redeployments** on the AI application side.


### References:
* [Introducing the Model Context Protocol - Anthropic release news](https://www.anthropic.com/news/model-context-protocol)
* [What is it? - Anthropic](https://modelcontextprotocol.io/docs/getting-started/intro)
* [Blog - Code execution with MCP: Building more efficient agents - Anthropic](https://www.anthropic.com/engineering/code-execution-with-mcp)
* [Watch on YouTube - The Model Context Protocol: Connecting AI to Everything - Adam Jones, Anthropic (Talk by MCP's lead development engineer)](https://youtu.be/T4-BdZQUCSE?si=clDQymi9wTGs9R0-)
* DeepLearning.AI Course - [MCP: Build Rich-Context AI Apps with Anthropic](https://learn.deeplearning.ai/courses/mcp-build-rich-context-ai-apps-with-anthropic/information)
* Tutorial - [Deep dive into MCP, Gaurav Sen](https://youtu.be/uBL0siiliGo?si=5KGcbqi09vLhhZNa)
* [MCP tool design: Practical approaches and tradeoffs, July 2026](https://aws.amazon.com/blogs/machine-learning/mcp-tool-design-practical-approaches-and-tradeoffs/)
* [Writing effective tools for agents — with agents - Anthropic, Sept 2025](https://www.anthropic.com/engineering/writing-tools-for-agents)

## When to use Managed API vs Open Source LLMs?
* The decision between using a Managed LLM API (like OpenAI's GPT-4o, Anthropic's Claude, or Google Gemini) and hosting an Open-Source LLM (like Meta's Llama, Mistral, or Alibaba's Qwen) boils down to a trade-off between speed, control, data privacy, and scale.
* As a general rule of thumb, most teams should start with a managed LLM API to build prototypes and prove market fit quickly, then migrate to open-source models only when specific cost, privacy, or architectural scale thresholds are met.

**Direct Comparison Overview**
| Criteria | Managed LLM APIs | Open-Source LLMs (Self-Hosted)| 
|---|---|---|
|Time to Market | Instant (plug-and-play via simple API calls) | Slow (requires weeks of setting up GPU infrastructure)
| Operational Overhead | Zero (provider handles scaling, uptime, MLOps) | High (requires dedicated engineering for scaling and hardware) |
| Pricing Model | Pay-per-token (variable operational expense)| Hardware-bound (predictable flat infrastructure/GPU costs)|
| Data Privacy | Subject to vendor privacy policies and third-party transit | Complete control (data never leaves your VPC/servers)| 
| Customization | Limited to basic prompt engineering and light fine-tuning | Full access to modify model weights, tokenizers, and architectures|


### When to Use a Managed LLM API?
You should choose a managed provider if your priority is agility and utilizing the most advanced frontier models available.
* Prototyping and MVPs: When you need a proof-of-concept running immediately without investing weeks in infrastructure setup.
* Highest-Tier Reasoning & Multimodal Needs: If your application requires cutting-edge mathematical reasoning, complex coding tasks, or highly mature, production-ready multimodal features (text + image + audio).
* Low to Moderate Traffic: For products with under 10,000 daily requests, paying fractionally per token via an API is vastly cheaper than renting a persistent 24/7 GPU instance.
* Limited MLOps Expertise: When your engineering team consists primarily of software developers rather than specialized machine learning or infrastructure DevOps engineers.

### When to Use Open-Source LLMs?
You should opt for open-source, self-hosted models when operational autonomy, strict security, or extreme scale dictate your architecture. 
* Strict Data Privacy & Compliance: Essential for highly regulated industries (healthcare, finance, government) where user data absolutely cannot be transmitted over the internet to a third-party vendor.
* Massive, Predictable Scale: Once your daily token volume becomes massive, pay-per-token costs skyrocket. Hosting your own model on dedicated hardware (using frameworks like vLLM or SGLang) unlocks significant economies of scale.
* Deep Domain Customization: When you need to deeply fine-tune a model on highly specialized internal codebases or niche industry jargon, requiring direct access to the model weights. 
* Zero Rate-Limit Tolerance: If your system cannot afford to fail due to a third-party vendor's server load, network latency spikes, or sudden API rate limits.
  

### The Modern Alternative: The Hybrid Approach
* Many enterprises now implement smart model routing.
* A lightweight router filters incoming queries: rudimentary or highly sensitive tasks are directed locally to a fast, cheap open-source model (like an 8B or 70B variant), while highly complex reasoning requests are escalated to a premium managed API.
* This optimizes both cost and performance without locking the architecture into a single path. 


### Key data governance areas to consider to make the right choice
When deciding between a managed API (API-as-a-Service) and a self-hosted service, data governance is one of the most critical factors. A managed API shifts the operational burden to a third party but introduces external compliance risks. A self-hosted service gives you absolute control but places the entire security, compliance, and operational burden on your team.
Here are the key data governance areas you must consider to make the right choice:

#### 1. Data Residency, Sovereignty, and Compliance
* **Data Residency Requirements:** Some regulations (like GDPR in Europe, CCPA in California, or local banking laws) require user data to reside within specific geographic boundaries. Self-hosting allows you to pin data to precise servers, while managed APIs might route data through global data centers.
* **Industry Regulations:** If you operate in highly regulated spaces (e.g., healthcare with [HIPAA](https://www.proofpoint.com/us/threat-reference/hipaa-compliance), finance with [PCI-DSS](https://stripe.com/in/guides/pci-compliance)), self-hosting makes it easier to audit the entire infrastructure. With a managed API, you must ensure the provider signs a [Business Associate Agreement (BAA)](https://linfordco.com/blog/importance-hipaa-business-associate-agreements/) or holds the required certifications.
* **Audit Trails and Logging:** Data governance requires strict logs of who accessed what data and when. Self-hosting gives you raw log access. Managed APIs provide logs, but they are often aggregated or limited by retention windows unless you pay for premium tiers.

#### 2. Data Security, Privacy, and Ownership
* **Data Ownership and Usage Rights:** Read the managed provider’s Terms of Service closely. Do they use your API payloads, prompts, or metadata to train their own AI models or improve their services? Self-hosting ensures your intellectual property and data never leave your network boundaries.
* **Encryption Key Management:** With a self-hosted service, you can implement BYOK (Bring Your Own Key) or manage your own encryption keys at rest and in transit. Managed APIs control the encryption infrastructure, meaning you have to trust their key management systems.
* **Attack Surface:** Managed APIs expose data to the public internet (even if encrypted). Self-hosted services can be completely locked down within a private network or VPC (Virtual Private Cloud) with no public internet ingress.

#### 3. Service Availability and Data Lifecycle

* **Vendor Lock-in and Data Portability:** If a managed provider changes their API, hikes prices, or shuts down, how easily can you extract your data or switch? Self-hosted solutions use open-source or commercial software that you control, making long-term data preservation easier.
* **Data Retention and Deletion:** Data governance mandates strict data destruction policies (e.g., deleting user data after 30 days). A self-hosted database allows you to run automated deletion scripts. With a managed API, you rely on the vendor's promise that cached data or logs are actually purged.

#### 4. Direct Comparison

|Governance Dimension	| Managed API	| Self-Hosted Service|
|---|---|---|
| Regulatory Compliance | Dependent on vendor compliance and certifications.	| Fully controlled and auditable by your team.|
| Data Perimeter	| Data travels outside your network to a third party.	| Data stays entirely within your controlled infrastructure.|
| Audit & Logging	| Vendor-defined formats and retention periods.	| Unlimited, granular logging controlled by you.|
| Data Privacy (AI/LLMs)	| Risk of data being used for model training.	| Complete privacy; data is never shared. |
| Operational Liability	| Transferred to the vendor (backed by an SLA).|	Replaced entirely onto your internal engineering team.|

References -
* [What is data governance for security? - Microsoft documentation](https://www.microsoft.com/en-in/security/business/security-101/what-is-data-governance-for-security)
* [Principles and best practices for data governance in the cloud - Google Cloud documentation](https://cloud.google.com/blog/products/data-analytics/principles-and-best-practices-for-data-governance-in-the-cloud)
* [Data Governance for AI: Framework & Best Practices 2026 - Atlan](https://atlan.com/know/data-governance/for-ai/)
* [What is data governance in banking? - IBM](https://www.ibm.com/think/topics/data-governance-in-banking)
* [AI Governance Best Practices: How to Build Responsible and Effective AI Programs - Databricks](https://www.databricks.com/blog/ai-governance-best-practices-how-build-responsible-and-effective-ai-programs)
* [Securing your agents with authentication and authorization](https://www.langchain.com/blog/agent-authorization-explainer)



## What is PII redaction?
PII redaction is the process of identifying, removing, or obscuring Personally Identifiable Information (PII)—such as names, phone numbers, email addresses, and financial data—from documents, audio transcripts, databases, or digital records. 

### What is PII?
PII is any data that can identify a specific individual, either by itself or when combined with other details. Common examples include:
  * **Direct identifiers:** Full names, home addresses, Social Security numbers (SSNs), phone numbers, email addresses, and driver's license numbers.
  * **Financial and medical data:** Credit card numbers, bank account numbers, and medical record numbers. 

### How Redaction Works
* **Detection:** Automated software (using AI, pattern matching, or named entity recognition) or manual review scans text, audio, or images to find sensitive data points.
* **Replacement or Removal:** The identified PII is deleted, replaced with black bars, substituted with generic markers like [REDACTED], or masked with symbols.
* **Permanence:** True redaction is typically permanent and irreversible, ensuring the original sensitive data cannot be recovered from the published or stored file. 

### Why It Matters
* **Regulatory Compliance:** It helps organizations meet data privacy laws such as GDPR, HIPAA, FERPA, and FOIA.
* **Security & Risk Reduction:** It minimizes the fallout of a data breach by ensuring sensitive customer or employee details never sit in plain text where they shouldn't.
* **Safe Sharing:** It allows companies to share logs, transcripts, or public documents safely without leaking private records.

  
