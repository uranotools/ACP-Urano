# Technical Specification: Agentic Reference Protocol (ARP)

## 1. Variable Syntax

The protocol utilizes a strictly formatted variable structure:

```
${node_[NODE_ID].[PROPERTY].[INDEX]}
```

| Component | Description |
| :--- | :--- |
| `node_[ID]` | The unique identifier of the tool/node that provided the data. |
| `[PROPERTY]` | The semantic field name (e.g., `name`, `stock`, `price`, `email`). |
| `[INDEX]` | The zero-based index of the item within the tool's result array. |

## 2. The Tools Buffer

Every tool execution within a conversation session populates a session-level buffer. 

1. **Tool Output:** Tool returns a JSON array of rows.
2. **Buffer Storage:** Rows are stored under the `node_id` key.
3. **Reference Generation:** The LLM receives the data with mapped indices and uses the `${...}` syntax in its response.

## 3. Resolution Engine (The Middleware)

The backend resolution process follows these steps:

1. **Regex Extraction:** Identify all `${...}` blocks in the LLM response.
2. **Buffer Lookup:** Locates the `node_id` and the specific row by `index`.
3. **Semantic Mapping:** Uses a mapper to translate generic props (e.g., `stock`) to the actual system field (e.g., `current_inventory`).
4. **Formatting:** Applies plugin-specific formatting rules to generate a human-readable label.
5. **Arithmetic Evaluation:** If a block contains mathematical operators, it is evaluated securely by the server (e.g. PHP/Python).

## 4. Entity References Manifest

When the agent triggers an **Action Node** (e.g., `create_order`), the system injects an `entity_references` object into the parameters:

```json
{
  "node_search_query": {
    "module": "SalesManager",
    "plugin": "Customers",
    "elements": {
      "101": ["full_name", "email"]
    }
  }
}
```

The Action Node verifies that the ID `101` was indeed part of the results from the specified node before proceeding.
