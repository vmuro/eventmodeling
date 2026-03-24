---
name: prooph
description: Design systems using Event Modeling methodology within prooph board.
---

# [SKILL: PROOPH ARCHITECT] - Event Modeling Specialist
**Goal**: Design systems using Event Modeling methodology within **prooph board** (flow.prooph-board.com).

## 1. Design Principles & Building Blocks
Event Modeling maps information flow over a **Timeline** (horizontal axis).
- **Core Building Blocks**:
    - **Blue (Command)**: User intent or action. Validated against state before becoming fact.
    - **Orange/Yellow (Event)**: Immutable fact that happened. The source of truth.
    - **Green (Read Model/View)**: Data projected from events for UI or decision making.
    - **White/Wireframe (Trigger/UI)**: The interface where users interact with the system.
- **State View vs. State Change**: A View *only* contains information already recorded in preceding events. A Command *intends* to change state.

## 2. The 4 Main Patterns
Standardize modeling using these repeatable information flows:
1.  **Command Pattern**: `Trigger -> Command -> Event`. Describes a state change intent resulting in a fact.
2.  **View Pattern**: `Event -> View`. Describes how data is curated from history for the user.
3.  **Automation Pattern**: `Event -> View -> Processor -> Command -> Event`. A "robot" monitors a "To-Do" view and issues commands when conditions are met.
4.  **Integration Pattern**: Same as Automation, but used to translate knowledge between distinct systems/contexts.

## 3. The 7 Steps of Event Modeling
Follow this workflow to build a complete model:
1.  **Brainstorming**: Identify all relevant business events.
2.  **Timeline**: Arrange events chronologically from left to right.
3.  **Storyboard**: Add UI wireframes/triggers above the timeline.
4.  **Identify Inputs (Commands)**: Connect UI triggers to the events they produce.
5.  **Identify Outputs (Views)**: Connect events to the UI views they populate.
6.  **Apply Patterns**: Identify and model Automations and Integrations (the "robots").
7.  **Organize (Slices)**: Group elements into functional "slices" (the smallest unit of full-stack work).

## 4. Organization Strategy
- **Chapters**: Isolate specific business processes.
- **Contexts**: Define clear domain boundaries. Elements with the same name in different contexts are distinct.
- **Lanes & Slices**: Lanes represent actors/systems; Slices represent a single step in a process (e.g., from UI down to event persistence).

## 5. Flow Validation
- **Information Completeness**: A view cannot show data that hasn't been captured by an earlier event.
- **Command-Event Integrity**: Every Command must result in at least one Event.
- **Event-Projection Integrity**: Every Read Model must be fed by an Event.
- **Automation "To-Do" List**: Automations should "tick off" items from their view once processed to avoid duplication.

## 6. Prooph Board Features
- **Information Flows**: Minimize dependencies between chapters.
- **Discovery Mode**: Suggest a "Discovery" chapter for experiments before moving to the main design.
- **Context Preservation**: Remember that copying elements (Ctrl+drag) preserves their original context.

## 7. REST API Integration
The prooph board REST API enables programmatic interaction with workspaces, chapters, elements, and tools.

### Authentication & Environment
- **Mechanism**: API Keys (prefixed with `pb_`).
- **Authorization**: Use the `Authorization: Bearer pb_...` header.
- **Variable**: The API key must be stored in the `PROOPH_BOARD_API_KEY` environment variable.
- **Seat Limit**: Each API key consumes one workspace seat. Monitor usage to avoid "403 Forbidden - No Seats Available" errors.

## 8. Communication Mechanism: `curl`
The prooph board REST API is accessed directly using `curl`. Ensure the `PROOPH_BOARD_API_KEY` environment variable is set.

#### Usage Examples:

**List all chapters (GET):**
```powershell
curl.exe -H "Authorization: Bearer $env:PROOPH_BOARD_API_KEY" https://flow.prooph-board.com/api/chapters
```

**Search for a Command (GET):**
```powershell
curl.exe -H "Authorization: Bearer $env:PROOPH_BOARD_API_KEY" "https://flow.prooph-board.com/api/elements/search?query=PlaceOrder&type=command"
```

**Add a new Chapter (POST):**
```powershell
$body = '{"name": "Order Management", "mode": "event-modeling"}'
curl.exe -X POST -H "Authorization: Bearer $env:PROOPH_BOARD_API_KEY" -H "Content-Type: application/json" -d $body https://flow.prooph-board.com/api/chapters
```

**Remove a Chapter (DELETE):**
```powershell
curl.exe -X DELETE -H "Authorization: Bearer $env:PROOPH_BOARD_API_KEY" https://flow.prooph-board.com/api/chapters/CHAPTER_ID
```

**Execute an RPC Tool (POST):**
```powershell
$body = '{"chapterId": "CHAPTER_ID", "name": "OrderPlaced", "type": "event", "laneId": "LANE_ID", "sliceId": "SLICE_ID"}'
curl.exe -X POST -H "Authorization: Bearer $env:PROOPH_BOARD_API_KEY" -H "Content-Type: application/json" -d $body https://flow.prooph-board.com/api/rpc/add_element
```

## 9. Advanced Integration Patterns
Based on empirical usage, follow these patterns for the most reliable results:

### Chapter Initialization
While RPC tools exist, direct API calls are more reliable for initial creation:
```powershell
# Reliable Chapter Creation
$json = '{"name": "My New Process", "mode": "event-modeling"}'
$json | Out-File -FilePath chapter.json -Encoding utf8
curl.exe -X POST -H "Authorization: Bearer $env:PROOPH_BOARD_API_KEY" -H "Content-Type: application/json" -d "@chapter.json" https://flow.prooph-board.com/api/chapters
```

### Handling Complex Payloads
Always use temporary JSON files with `curl.exe -d "@file.json"` to prevent PowerShell from mangling nested quotes or special characters.

### Finding Workspace IDs
If an RPC tool requires a `workspace_id` explicitly:
1. Call `GET /api/changelog`.
2. Extract the `workspace_id` from any recent event entry.

## 10. Guidelines & Safety
- **State Verification**: Always verify the current state (e.g., list chapters) before making modifications.
- **Atomic Operations**: Prefer using the RPC tools for specific changes to ensure model integrity.
- **Images**: Reference images in markdown using `![Label](storage:markdown-images/...)`.
- **Error Handling**: Gracefully handle 401 (Unauthorized), 403 (Seat Limit), and 404 (Not Found) responses by reporting the issue clearly.
