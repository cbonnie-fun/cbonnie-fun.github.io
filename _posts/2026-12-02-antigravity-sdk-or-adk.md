Markdown
---
layout: post
title: "Antigravity SDK or ADK? Choosing the right layer for your Python agent"
date: 2026-12-02
---

Google gives you two main options for building AI agents in Python: the [Antigravity SDK](https://antigravity.google/product/antigravity-sdk/) and [Agent Development Kit (ADK)](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/adk). Both support Gemini, custom Python tools, and MCP. So which framework should you pick?

The short answer: they solve different layers of the problem, and you often get the best result by using both. If your main challenge is what an agent can safely do in a real environment, start with the Antigravity SDK. If your main challenge is how agents are organized and served, start with ADK.

## Comparing two mental models

Think of ADK as a web framework, and the Antigravity SDK as a capable, sandboxed coworker that you embed in your program and give a set of rules.

**The Antigravity SDK is an agent harness you configure.** It gives you the same kind of agent loop that powers Antigravity, with built-in workspace tools, policies, hooks, and triggers. You don't build the loop; you set its rules.

**ADK is a framework for composing agent applications.** You assemble agents, tools, and orchestration (multi-agent hierarchies, sequential, parallel, and looping workflows) into an app you run, evaluate, and deploy. You design the agent graph.

## When to choose the Antigravity SDK

Choose the Antigravity SDK when your agent must act safely in a real environment.

The SDK gives you the following:

- **Built-in workspace tools:** view files, edit code, and run commands without writing your own tools.
- **Safe by default:** shell commands are denied unless you add a policy that allows them or asks for permission first. Declarative policies then decide what else the agent may do, and where.
- **Hooks, triggers, and streaming:** gate or inspect tool calls, react to background events, and stream the agent's reasoning and tool calls into your UI.

For example, this configuration lets an agent fix a failing test while keeping it in a sandbox and asking for permission before it executes any shell command:

```python
from google.antigravity import LocalAgentConfig, types
from google.antigravity.hooks import policy

SANDBOX = ["./sandbox"]

def confirm(tool_call: types.ToolCall) -> bool:
    """Ask a human before any shell command runs."""
    return input(f"Allow {tool_call.name} {tool_call.args}? [y/N] ").strip().lower() == "y"

config = LocalAgentConfig(
    system_instructions="Fix the failing unit test. Don't touch other files.",
    workspaces=SANDBOX,
    policies=[
        policy.allow_all(),                    # approve tools by default...
        *policy.workspace_only(SANDBOX),       # ...keep file tools in the workspace
        policy.ask_user("run_command", handler=confirm),  # ...and ask before shell commands
    ],
)
```

The order of the policies doesn't matter: specific rules take priority over wildcards, so the `ask_user` rule for `run_command` applies even though `allow_all()` comes first.

**Use cases:** coding and repository-maintenance agents, docs bots that edit files, CI helpers, and internal developer tools.

## When to choose ADK

Choose ADK when your main challenge is orchestration, state, and running workloads in production.

ADK gives you the following:

- **Multi-agent architectures:** built-in coordinators, specialists, and pipelines.
- **Sessions and state:** conversation histories and states that persist across turns and users.
- **Developer tooling:** a local dev UI (`adk web`), CLI runners, and evaluation.
- **Deployment:** a path to running agents as services on Google Cloud, such as Cloud Run (`adk deploy cloud_run`).

**Use cases:** customer-facing assistants, multi-step business workflows, and agents served to many users.

## Decide which framework to use

When choosing between ADK and the Antigravity SDK, ask yourself: *"Is my hard problem what the agent can safely do, or how the agents are organized and served?"*

| **If you need...** | **Start with** |
| --- | --- |
| An agent that reads and edits files or runs commands | Antigravity SDK |
| Workspace guardrails: shell blocked by default, file and command policies | Antigravity SDK |
| Embedding an agent inside an existing script or tool | Antigravity SDK |
| Multiple agents or sequential or parallel workflows | ADK |
| Serving agents to many users, with sessions and evaluation | ADK |
| A multi-agent app where one step is hands-on coding | Both |

## Use both frameworks with `AntigravityAgent`

ADK includes an [`AntigravityAgent` class](https://github.com/google/adk-python/blob/main/docs/guides/labs/antigravity/index.md) that runs an Antigravity SDK agent as a native ADK agent. Instead of building file and shell tools, approval logic, and sandbox checks into your own ADK agent, you use the Antigravity harness that already includes them, and continue using ADK for orchestration. The SDK's steps stream back as standard ADK events, so you get workspace tools and policies with ADK's orchestration and UI.

To install ADK with support for the `AntigravityAgent` class:

```bash
pip install "google-adk[antigravity]"
```

The following sample shows an ADK coordinator that answers general questions by itself and then hands coding work to an Antigravity SDK sub-agent.

**Note:** The experimental `google.adk.labs.antigravity` package is available starting from ADK 2.3.0. Using `AntigravityAgent` as a sub-agent, as in the following sample, requires ADK 2.7.0 or later.

```python
import os
from google.adk import Agent
from google.adk.labs.antigravity import AntigravityAgent
from google.antigravity import LocalAgentConfig, types
from google.antigravity.hooks import policy

MODEL = "gemini-3.0-flash"  # or another current Gemini model
SANDBOX = ["./sandbox"]
os.makedirs(SANDBOX[0], exist_ok=True)

sdk_config = LocalAgentConfig(
    workspaces=SANDBOX,
    policies=[
        # With a custom policy list, any tool that no rule approves is denied.
        # Approve the file tools explicitly, then keep them in the workspace.
        *(policy.allow(t.value) for t in types.BuiltinTools.file_tools()),
        *policy.workspace_only(SANDBOX),
    ],
)
code_writer = AntigravityAgent(
    name="code_writer",
    description="Writes and edits real code files in a scratch workspace.",
    config=sdk_config,
    mode="single_turn",  # lets it live under an ADK parent
)
root_agent = Agent(
    name="coordinator",
    model=MODEL,
    instruction="Answer general questions yourself; delegate coding tasks to code_writer.",
    sub_agents=[code_writer],
)
```

You can also run an instance of the `AntigravityAgent` class as the root, or give it ADK sub-agents, which it sees as tools.

Keep these tradeoffs in mind:

- **No memory between calls:** in `single_turn` mode, each delegated call starts fresh, so the coordinator must write self-contained requests ("add doctests to `fib.py`," not "now add doctests").
- **Descriptions control routing:** the coordinator reads a sub-agent's `description` to decide when to delegate, so write the `description` like documentation.
- **Multi-turn roots need `save_dir`:** set it when the Antigravity agent is a multi-turn root agent, and don't run two turns of one session at the same time.

## Recommended implementation strategy

1. **Pick your layer:** pick the Antigravity SDK if you prioritize environment and safety, or ADK if you prioritize orchestration and serving.
1. **Prototype the risky part first:** start with the SDK's default, which blocks shell commands, and then grant more access by using one policy at a time.
1. **Add ADK when your app grows:** wrap your SDK configuration in an instance of the `AntigravityAgent` class instead of rewriting it.

## What's next

- Find [Antigravity SDK getting-started examples](https://github.com/google-antigravity/antigravity-sdk-python/tree/main/examples/getting_started).
- Learn how to use ADK with the [ADK Python quickstart](https://adk.dev/get-started/python/).
- See an example of how [`AntigravityAgent` can be used to configure a game developer](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/antigravity_agent).
