# Welcome to CustomMCP

Welcome to the official documentation for **CustomMCP**.

CustomMCP is an open-source tool designed to make creating custom **Model Context Protocol (MCP) servers** easier.

The goal is simple:

> **Describe what you want, provide the required information, and create a custom MCP server.**

CustomMCP aims to help developers connect applications, APIs, and services to AI clients through MCP without requiring every user to manually build an MCP server from scratch.

---

# What is CustomMCP?

CustomMCP helps transform different types of inputs into usable MCP servers.

For example:

```text
Natural Language Prompt
          │
          ▼
     CustomMCP
          │
          ▼
    MCP Server
```

Or:

```text
REST API
   │
   ▼
CustomMCP
   │
   ▼
MCP Server
```

Or eventually:

```text
OpenAPI Specification
        │
        ▼
    CustomMCP
        │
        ▼
    MCP Server
```

The central idea is:

```text
Your Application / API
          │
          ▼
      CustomMCP
          │
          ▼
   Custom MCP Server
          │
          ▼
       AI Client
```

---

# What Can CustomMCP Do?

The project aims to support multiple ways of creating MCP servers.

## Create from a Prompt

Describe the capabilities you want:

> Create an MCP server for my task management API. The AI should be able to list tasks, create tasks, update tasks, and delete tasks.

CustomMCP can interpret the requirements and help generate the MCP tools and server structure.

---

## Create from Guided Inputs

Provide information step by step:

```text
Application name: My Task API

Base URL:
https://api.example.com

Authentication:
Bearer Token

Capabilities:

✓ List tasks
✓ Create tasks
✓ Update tasks
✓ Delete tasks
```

CustomMCP uses this information to build the MCP configuration.

---

## Create from API Definitions

Eventually, CustomMCP will support API specifications such as OpenAPI.

```text
openapi.json
     │
     ▼
CustomMCP
     │
     ▼
Detect endpoints
     │
     ▼
Generate MCP tools
     │
     ▼
Generate MCP server
```

---

# How CustomMCP Works

At a high level, the system follows this pipeline:

```text
              User
                │
        Prompt / Inputs
                │
                ▼
           CustomMCP
                │
                ▼
        Understand Input
                │
                ▼
          Build Tools
                │
                ▼
         Generate Server
                │
                ▼
          MCP Server
                │
                ▼
           AI Client
```

For API-based MCP servers:

```text
AI Client
    │
    │ MCP
    ▼
MCP Server
    │
    │ HTTP Request
    ▼
Application API
    │
    ▼
Response
    │
    ▼
MCP Server
    │
    ▼
AI Client
```

---

# Documentation

The CustomMCP Wiki will gradually document the project as it evolves.

## Getting Started

* [[Installation](https://chatgpt.com/c/Installation)](Installation)
* [[Quick Start](https://chatgpt.com/c/Quick-Start)](Quick-Start)
* [[Your First MCP](https://chatgpt.com/c/Your-First-MCP)](Your-First-MCP)

## Core Concepts

* [[What is MCP?](https://chatgpt.com/c/What-is-MCP)](What-is-MCP)
* [[How CustomMCP Works](https://chatgpt.com/c/How-CustomMCP-Works)](How-CustomMCP-Works)
* [[MCP Servers](https://chatgpt.com/c/MCP-Servers)](MCP-Servers)
* [[MCP Tools](https://chatgpt.com/c/MCP-Tools)](MCP-Tools)

## Creating MCPs

* [[Creating from Prompts](https://chatgpt.com/c/Creating-from-Prompts)](Creating-from-Prompts)
* [[Creating from Configuration](https://chatgpt.com/c/Creating-from-Configuration)](Creating-from-Configuration)
* [[Creating from APIs](https://chatgpt.com/c/Creating-from-APIs)](Creating-from-APIs)
* [[Creating from OpenAPI](https://chatgpt.com/c/Creating-from-OpenAPI)](Creating-from-OpenAPI)

## Configuration

* [[Configuration Overview](https://chatgpt.com/c/Configuration)](Configuration)
* [[Authentication](https://chatgpt.com/c/Authentication)](Authentication)
* [[Tool Definitions](https://chatgpt.com/c/Tool-Definitions)](Tool-Definitions)
* [[Environment Variables](https://chatgpt.com/c/Environment-Variables)](Environment-Variables)

## CLI

* [[CLI Overview](https://chatgpt.com/c/CLI)](CLI)
* [[Create Command](https://chatgpt.com/c/CLI-Create)](CLI-Create)
* [[Generate Command](https://chatgpt.com/c/CLI-Generate)](CLI-Generate)
* [[Validate Command](https://chatgpt.com/c/CLI-Validate)](CLI-Validate)
* [[Run Command](https://chatgpt.com/c/CLI-Run)](CLI-Run)

## Development

* [[Architecture](https://chatgpt.com/c/Architecture)](Architecture)
* [[Development Setup](https://chatgpt.com/c/Development-Setup)](Development-Setup)
* [[Project Structure](https://chatgpt.com/c/Project-Structure)](Project-Structure)
* [[Contributing](https://chatgpt.com/c/Contributing)](Contributing)

---

# Project Status

CustomMCP is currently in **early development**.

The architecture, commands, configuration formats, and generated server structure may change as the project evolves.

The current priority is building a strong foundation and understanding the core components required to create reliable custom MCP servers.

---

# The Vision

CustomMCP aims to reduce the gap between:

```text
"I have an application or API."
```

and:

```text
"My AI can use it."
```

The long-term goal is to make custom MCP creation accessible through simple prompts, guided configuration, and automated API integration.

```text
Your Idea
   │
   ▼
CustomMCP
   │
   ▼
Custom MCP Server
   │
   ▼
AI
```

> **CustomMCP — describe it, configure it, create it.**
