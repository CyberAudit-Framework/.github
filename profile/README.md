# CyberAudit Framework

**A Modular Multi-Agent Cybersecurity Auditing Framework**

## Overview

CyberAudit-Framework is a modular cybersecurity auditing project designed to integrate specialized tools and autonomous agents to support security assessments, penetration testing, and audit operations.

The framework is composed of three independent components that work together to provide tool integration, time management, and multi-agent supervision.

## Components

### 1. Kali MCP Server

Provides an MCP interface allowing AI agents to interact with cybersecurity tools and execute authorized operations in a Kali Linux environment.

Repository: [kali-mcp-server](https://github.com/CyberAudit-Framework/kali-mcp-server)

### 2. Chrono

A time-management component responsible for timestamp generation, date formatting, and consistent time references across audit events and logs.

Repository: [chrono](https://github.com/CyberAudit-Framework/chrono)

### 3. Supervisor

A monitoring and coordination component responsible for supervising agents, detecting execution failures, and coordinating recovery and failover mechanisms through Buzz Relay.

Repository: [supervisor](https://github.com/CyberAudit-Framework/supervisor)

## Architecture

```text
             AI Agents
                 |
             Buzz Relay
                 |
             Supervisor
                 |
       +---------+---------+
       |                   |
   MCP Server            Chrono
       |                   |
   Kali Linux          Timestamps
       |
   Audit Tools
       |
   Evidence & Results
```

## Technologies

- Python
- Kali Linux
- Model Context Protocol (MCP)
- Buzz Relay
- Linux Security Tools
- Git & GitHub

## Project Structure

```text
CyberAudit-Framework/
│
├── cyberaudit-framework/
│   └── README.md
│
├── kali-mcp-server/
├── chrono/
└── supervisor/
```

## Project Status

**Status:** Under Development

Each component is maintained independently to facilitate development, testing, maintenance, and future integration.

## Author

Developed as part of a cybersecurity engineering project.
