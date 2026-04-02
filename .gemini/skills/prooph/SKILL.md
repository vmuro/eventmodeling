---
name: prooph
description: Design systems using Event Modeling methodology within prooph board and MCP.
---

# [SKILL: PROOPH ARCHITECT] - Event Modeling & MCP Specialist
**Goal**: Design systems using Event Modeling methodology within **prooph board** (flow.prooph-board.com) utilizing the native **MCP Server** for LLM-driven modeling.

## 1. Design Principles & Building Blocks
Event Modeling maps information flow over a **Timeline** (horizontal axis).
- **Core Building Blocks**:
    - **Blue (Command)**: User intent or action. Validated against state before becoming fact.
    - **Orange/Yellow (Event)**: Immutable fact that happened. The source of truth.
    - **Green (Read Model/View)**: Data projected from events for UI or decision making.
    - **White/Wireframe (Trigger/UI)**: The interface where users interact with the system.

## 2. The 4 Main Patterns
Standardize modeling using these repeatable information flows:
1. **Command Pattern**: `Trigger -> Command -> Event`. Describes a state change intent.
2. **View Pattern**: `Event -> View`. Describes how data is curated for the user.
3. **Automation Pattern**: `Event -> View -> Processor -> Command -> Event`. A "robot" acting on a "To-Do" view.
4. **Integration Pattern**: Translating knowledge between distinct systems/contexts.

## 3. Standard Workflows
Follow these sequences to ensure model quality and efficiency:

### 3.1 Preparation & Structure
1. **Understand Methodology (MANDATORY)**: At the **beginning** of a new modeling session or when starting to model a new feature, you **MUST** call `mcp_proophboard_guidelines` once and save it into context. This ensures absolute alignment with prooph board's Event Modeling implementation and best practices without redundant calls.
2. **Confirm Mutations**: Before executing any tool that modifies the board (add, rename, move, remove, or update elements, slices, or lanes), you **MUST** summarize the proposed changes and ask for user confirmation.
3. **Define Skeleton First**: ALWAYS create the complete structure of **lanes and slices** BEFORE adding any elements (sticky notes). This minimizes iterations, ensures architectural alignment, and saves tokens.
    - **Lanes**: Use `mcp_proophboard_add_lane` or `mcp_proophboard_rename_lane` to define "User Role" (e.g., "Customer") and "System Context" (e.g., "Payment Service"). **Never** rename "Information Flow".
    - **Slices**: Use `mcp_proophboard_add_slice` or `mcp_proophboard_rename_slice` to map the timeline of the business process.

### 3.2 Feature Modeling (Slices & Elements)
1. **Document Intent**: For each slice, use `mcp_proophboard_update_slice_details` to port the **User Story**, **Acceptance Scenarios (Given/When/Then)**, and **Acceptance Criteria (ACs)** to the model documentation.
2. **Add Elements**: Follow the horizontal timeline, adding `ui`, `command`, `event`, and `information` elements to the pre-created structure.
3. **Illustrate Data Flow**: Use **YAML code blocks** within the element description (`mcp_proophboard_update_element_description`) to provide example data schemas. This illustrates exactly how information flows through the slices.

## 4. Scenario Specification (Given / When / Then)
Use this pattern to generate behavioral specifications for Event Modeling slices. This ensures that every slice has a clear, testable contract.

### 4.1 Strict Technical Alignment
- **Domain Verification**: Before drafting scenarios, you **MUST** verify technical constraints (e.g., OpenAPI specs, local business rule documents) to ensure fields and error codes are accurate for the specific domain.
- **Element Mapping**: GWT symbols (Commands, Events, Information) **MUST** exactly match the names of existing board elements.

### 4.2 Write Slices (Command -> Event)
For slices involving a **Command** and an **Event**, the scenario MUST follow the full GWT structure:
- **Given**: The sequence of past events required to reach a specific system state (Preconditions). **Omit Given** if the scenario represents the start of a flow (empty state).
- **When**: The execution of the specific **Command** being modeled.
- **Then**: The resulting **Event(s)** that should be stored, or a specific **Error** if the command is expected to fail.
- **Error Formatting**: Always use the format `Error: [CODE]: [Description]` (e.g., `Error: DETALHE_PAGAMENTO_INVALIDO: payloadJWS is mandatory`).

### 4.3 Read Slices (Information / Read Model)
For slices involving **Information** (Read Models), the "When" step is typically omitted:
- **Given**: The sequence of events that populate the system with data.
- **Then**: The expected state or data structure of the **Read Model** (Information element).

### 4.4 Documentation Template
When documenting a slice in the prooph board (within the slice details), use the following markdown template:

#### Acceptance Scenarios
**Scenario: [Descriptive Name]**
- **Given**: [Event A], [Event B]
- **When**: [Command Name]
- **Then**: [Expected Event] OR [Error: CODE: Message]

## 5. Lane Mapping & Naming
| Element Type | Target Lane | Naming Convention | Example |
|--------------|-------------|-------------------|---------|
| **UI** | User Role | Noun / Screen Name | "Payment Form" |
| **Command** | Information Flow | Imperative Verb | "Create Payment" |
| **Event** | System Context | Past Tense | "Payment Created" |
| **Information** | Information Flow | Noun / Data Model | "Payment Status" |

## 5. Modeling Standards & Quality
- **Information Completeness**: A view cannot show data that hasn't been captured by an earlier event.
- **Command-Event Integrity**: Every Command must result in at least one Event.
- **Context Preservation**: Remember that elements with the same name in different contexts are distinct.
- **Data Examples**: Every Command and Event should have a YAML description showing its payload.
- **Slice Documentation**: Slices are not just markers; they are containers for requirements (User Stories/ACs).

## 6. MCP Server Integration (Model Context Protocol)
The **prooph board** acts as an **MCP Server**, allowing LLMs to directly read and manipulate the model using specialized tools and resources.

### 6.1 Setup & Authentication
* **Endpoint**: `https://flow.prooph-board.com`
* **Transport**: SSE (Server-Sent Events).
* **Authentication**: Requires a `Bearer pb_...` token in the `Authorization` header.
* **Variable**: The token must be stored in `PROOPH_BOARD_API_KEY`.

### 6.2 Available MCP Tools
(Tools list remains unchanged)
* **Workspaces**, **Chapters**, **Lanes**, **Slices**, **Elements**, **Playshots**, **Other** (list truncated for brevity in this summary).

### 6.3 Workspace Context (Resources)
The MCP server provides dynamic resources that represent the state of the board:
* **`prooph://workspace/summary`**: High-level overview of the current design.
* **`prooph://chapters/{id}/details`**: Deep dive into a specific business process.

## 7. Best Practices & Safety
- **Tool-First Approach**: Always use **MCP tools** as the primary method for modifying the board.
- **Mandatory Guidelines**: Call `mcp_proophboard_guidelines` once at the start of the modeling session or feature discovery.
- **Confirmation of Mutations**: Summarize and ask for confirmation before any tool call that modifies the board.
- **Verification**: Read the chapter model (`mcp_proophboard_get_chapter`) before making modifications to ensure consistency.
- **Error Handling**: Gracefully handle errors and provide informative error messages.
- **Context Awareness**: Remember the current workspace and chapter to avoid asking the user for the same information repeatedly.
- **Fuzzy Matching**: When a user refers to a chapter or lane by a name that is not found, try to find the closest match and ask for clarification.
- **Safety**:  Gracefully handle error responses based on business requirements

## 8. Documentation & Formatting
When using `mcp_proophboard_update_element_description`, `mcp_proophboard_update_element_details`, or `mcp_proophboard_update_slice_details`, adhere to these Markdown standards:
- **Bold**: Wrap text in `**` (e.g., `**Important**`).
- **Italic**: Wrap text in `*` (e.g., `*Note*`).
- **Links**: Use `[text](https://)` for external references.
- **Code Blocks**: Use fenced code blocks (e.g., ` ```yaml `) for data schemas.
- **Images**: Use `![alt text](https://)` for architectural diagrams or wireframe references.
