# Agentic Reference Protocol (ARP)

The **Agentic Reference Protocol (ARP)** is a secure, deterministic communication standard for AI Agents interacting with structured business systems. It solves common LLM pitfalls: hallucinations of numeric IDs, mathematical inaccuracies, and security vulnerabilities during action execution.

## 🚀 Core Concept

Unlike traditional agentic flows where the LLM handles raw database IDs, ARP uses a **Reference-Based Buffer**.

The agent never outputs a raw ID like `99821`. Instead, it outputs a pointer: `${node_search.id.0}`. The backend then resolves this pointer using a secure, session-persistent buffer of tool results.

## 🌟 Key Features

- **Hallucination Shield:** If an AI "invents" an ID, the resolution fails at the backend because the pointer won't exist in the session buffer.
- **Deterministic Arithmetic:** Mathematical operations (e.g., `Total: ${node_A.price.0 + node_A.price.1}`) are performed by the server using floating-point precision, not by the LLM's probabilistic logic.
- **Security Handshake:** Every action node (e.g., "Create Record") receives an `entity_references` manifest that validates the lineage of the data.
- **Small Model Support:** Reduces cognitive load for smaller/local models as they only need to follow an indexing pattern instead of remembering long UUIDs.
- **Dynamic UI Interaction:** Resolved variables carry metadata that allows frontends to automatically render entities as interactive, clickable cards.

## 📁 Repository Structure

- `SPECIFICATION.md`: Detailed technical breakdown of the variable resolution and buffer management.
- `EXAMPLES.md`: Real-world prompt and response samples including system instructions.

## 🛠 Integration

ARP is designed to sit between an **Agent Orchestration Layer** (the LLM) and a **Modular Plugin Layer** (the business logic). It leverages a mapping system to translate generic AI requests into specific system fields.

---
*Generic implementation of a high-security AI reference protocol. Licensed under **Apache License 2.0**.*
