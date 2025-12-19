# Amplifier: A Modular AI Assistant Platform

## Executive Summary

Amplifier is a modular AI assistant platform designed to support multiple applications—CLI tools, web apps, services, and IDE integrations—all sharing a common kernel and module ecosystem. Rather than being a single tool, Amplifier provides the architectural foundation for building extensible, configurable AI-powered applications.

---

## What is Amplifier?

Amplifier is best understood as a **platform**, not just a CLI. It provides:

- A stable **kernel** that applications build upon
- A flexible **module system** for extending functionality
- **Profiles** for configuring capability sets
- **Hooks** for cross-cutting behaviors
- **Collections** for packaging and sharing workflows

This architecture allows different applications to leverage identical underlying infrastructure while customizing their specific behaviors and capabilities.

---

## Core Architecture

### The Kernel

The kernel is the foundational layer of Amplifier. It:
- Provides stable APIs and contracts
- Remains consistent while modules evolve independently
- Enforces separation between core functionality and policy/product decisions

### Module System

Modules are dynamically loaded plugins that implement the `amplifier-core` contract. They enable applications to extend functionality based on active profiles and module sources.

**Five Primary Module Types:**

| Type | Purpose |
|------|---------|
| **Providers** | Connect to model backends (OpenAI, Anthropic, Azure, Ollama, etc.) |
| **Tools** | Callable capabilities (filesystem, bash, web, search, tasking) |
| **Orchestrators** | Run agent execution loops and manage tool interactions |
| **Hooks** | Cross-cutting lifecycle behaviors (logging, redaction, approvals, UI) |
| **Context Managers** | Manage how chat and session context are persisted |

### Module Loading

Modules can be loaded from:
- Git repositories
- Local directories
- Installed packages

Resolution prioritizes explicit overrides, allowing developers to work on a single module locally while everything else stays pinned to git.

---

## Profiles

Profiles are **named, reusable capability sets** that configure which components are mounted in an application.

### What Profiles Control

- Which modules load during runtime
- Configuration defaults (model selection, streaming preferences, tool access)
- Delegation options and specialist agent capabilities

### Profile Structure

Profile files combine:
- **YAML frontmatter**: Declares the mount plan (orchestrator, context manager, providers, tools, hooks, agents)
- **Markdown documentation**: Human-readable instructions

### Profile Sources

1. **Bundled**: Built into the CLI
2. **Collection-based**: Within installed collections (`profiles/` directories)
3. **Custom**: User and project profiles

### Key Commands

```bash
# View available profiles
amplifier profile list

# Set a default profile
amplifier profile use dev

# Run with a specific profile
amplifier run --profile base [prompt]
```

> **Important**: A provider is not a profile. Profiles *select and configure* provider modules alongside other components.

---

## Hooks

Hooks are modules that operate around the agent loop to add cross-cutting behavior.

### Primary Purposes

1. **Observability** – Capture event streams for debugging and tooling
2. **Safety & Governance** – Enforce approvals and redaction consistently
3. **User Experience** – Enable streaming UI behavior modifications without kernel changes

### Hook Chain Lifecycle

```
Context Injection Hooks
        ↓
Approval/Redaction Hooks
        ↓
    Provider Call (model invocation)
        ↓
Streaming UI/Output Formatting
        ↓
    Logging/Event Stream
```

> **Note**: Hooks affect what gets logged, what the model sees, and what actions are allowed.

---

## Collections

Collections are **installable packs** of profiles, agents, and domain context that extend core capabilities.

### Key Characteristics

- **Not runtime modules**: They don't execute code themselves but may reference tools that do
- **Lean installations**: Default setup stays minimal while enabling powerful optional extensions
- **Workflow sharing**: Teams can distribute repeatable processes
- **Domain standardization**: Organizations can curate profiles/agents for specific disciplines

### Using Collections

```bash
# Add a collection
amplifier collection add git+https://github.com/example/collection@main

# List installed collections
amplifier collection list

# Use a profile from a collection
amplifier profile use [profile-name]
```

### Security Consideration

Since collections may reference modules that execute code in your environment, only install from trusted sources.

---

## Module Discovery

The platform maintains a `data/catalog.json` file generated through ecosystem scanning. This catalog:
- Makes module discovery transparent
- Contains concrete implementation details about modules, profiles, agents, and bundled collections
- Provides machine-readable format for tooling

---

## Key Architectural Principles

1. **Modularity First**: Clean separation between kernel and modules
2. **Stability**: Core kernel remains stable while modules evolve
3. **Flexibility**: Multiple loading sources with override prioritization
4. **Composability**: Profiles compose modules into coherent capability sets
5. **Extensibility**: Hooks provide integration points without modifying core

---

## Use Cases

### For Developers
- Build custom AI-powered applications on a stable foundation
- Develop modules locally while using production dependencies
- Create specialized tooling with shared infrastructure

### For Teams
- Share standardized workflows through collections
- Enforce governance through hooks (approvals, redaction, logging)
- Customize profiles for different disciplines and use cases

### For Organizations
- Curate domain-specific agent configurations
- Maintain consistent AI capabilities across multiple applications
- Control model provider usage through profile configurations

---

## Getting Started

1. **Explore Profiles**: `amplifier profile list`
2. **Select a Profile**: `amplifier profile use [name]`
3. **Add Collections**: `amplifier collection add [repo-url]`
4. **Run**: `amplifier run --profile [name] [prompt]`

---

## Resources

- **Amplifier Book**: Mental model documentation for understanding architectural concepts
- **Catalog**: `data/catalog.json` for module discovery
- **Collections**: Verified collections available through the platform

---

*Amplifier: Build modular, extensible AI applications on a shared platform foundation.*
