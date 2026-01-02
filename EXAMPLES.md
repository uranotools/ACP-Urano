# Agentic Reference Protocol: Implementation Examples

## 1. System Prompt Instruction (XML)

The following snippet demonstrates how to instruct an LLM to follow the protocol:

```xml
<agent_system>
  <kernel_directives>
    ## REFERENCE_PROTOCOL (ARP)
    ACTION: MANDATORY. Link EVERY entity from tool results.
    FORMAT: ${node_[ID].[PROPERTY].[INDEX]}
    CRITICAL: DO NOT output raw names or data directly in "response".
    RATIONALE: Backend resolves these into interactive UI components.
    EXAMPLE: Customer name from node_search item 0 -> use ${node_search.customer_name.0}.
  </kernel_directives>
</agent_system>
```

## 2. Tool Execution to Response Lifecycle

### Step A: Tool Result (Internal JSON)
Node `node_customers` returns:
```json
[
  {"id": 101, "customer_name": "Project Alpha", "email": "alpha@example.com"},
  {"id": 102, "customer_name": "Project Beta", "email": "beta@example.com"}
]
```

### Step B: Agent Response (Draft)
The Agent generates:
```json
{
  "response": "I found ${node_customers.customer_name.0} and ${node_customers.customer_name.1}."
}
```

### Step C: Resolved Output (Processed by Backend)
The User sees:
```
I found Project Alpha and Project Beta.
```
*(Note: Strings are enriched with UI metadata and tracking links during resolution).*

## 3. Arithmetic Example

Agent wants to show a total:
```
Total value: ${node_inventory.price.0 + node_inventory.price.1}
```
**Backend performs:** `100.00 + 50.00 = 150.00`.
**Final Response:** `Total value: 150.00`.
