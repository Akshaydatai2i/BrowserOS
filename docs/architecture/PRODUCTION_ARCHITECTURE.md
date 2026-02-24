# BrowserOS Production Architecture

This document details the complete end-to-end architecture of BrowserOS, tracing the flow from a user interaction in the toolbar to the low-level Chromium execution primitives.

## Architecture Diagram

```mermaid
flowchart TD
    %% Layer 1: C++ Entry Point
    subgraph Layer_1 [1. C++ Toolbar Entry]
        Toolbar["Toolbar Button (Pixel Click)"]
        Toolbar -- "Native Click Event" --> ActionsCC["browser_actions.cc"]
        ActionsCC -- "ExtensionRegistry::Get()->enabled_extensions().GetByID()" --> Toggle["BrowserosToggleSidePanelForTab()"]
        Toggle -- "extensions::SidePanelService" --> SidePanelService["side_panel_service.cc"]
    end

    %% Layer 2: React Extension
    subgraph Layer_2 [2. React Extension Flow]
        SidePanelService -- "chrome.sidePanel.open" --> SidePanelUI["sidepanel/index.html"]
        SidePanelUI -- "React Render" --> ChatInput["ChatInput.tsx"]
        ChatInput -- "handleSubmit()" --> Chat["Chat.tsx"]
        Chat -- "sendMessage()" --> useChatSession["useChatSession.ts"]
    end

    %% Layer 3: Bun Agent Server
    subgraph Layer_3 [3. Bun Agent Server (Port 8080)]
        useChatSession -- "HTTP POST /chat | JSON {message, browserContext} | useChatSession.ts" --> BunIndex["apps/server/src/index.ts"]
        BunIndex -- "processMessage()" --> ChatV2Service["agent/tool-loop/service.ts"]

        %% ReAct Loop
        subgraph ReAct_Loop [ReAct Loop]
            ChatV2Service -- "Step 1: Observe" --> ToolObs["browser_get_page_content"]
            ChatV2Service -- "Step 2: Reason" --> LLM["LLM (OpenAI/Claude/Gateway)"]
            LLM -- "tool_calls JSON" --> ChatV2Service
            ChatV2Service -- "Step 3: Act" --> ToolAct["browser_navigate / browser_click"]
        end

        ToolObs & ToolAct -- "HTTP POST /mcp | JSON-RPC {tools/call} | mcp-client.ts" --> ProxyPort((Port 9239))
    end

    %% Layer 4: MCP Bridge
    subgraph Layer_4 [4. MCP Bridge & Proxy]
        ProxyPort -- "TCP/HTTP | Proxy Forward | browseros_server_proxy.cc" --> SidecarPort((Port 9225))

        subgraph Layer_4B [4B. Bun Sidecar / MCP Server]
            SidecarPort -- "HTTP | JSON-RPC | api/routes/mcp.ts" --> McpServer["api/services/mcp/mcp-server.ts"]
            McpServer -- "executeTool()" --> ToolRegistry["tools/registry.ts"]
            ToolRegistry -- "CDP / BrowserOS API Call" --> BrowserInstance["browser/browser.ts"]
        end
    end

    %% Layer 5 & 7: Chromium Backend
    subgraph Layer_5_7 [5 & 7. Chromium Execution Primitives]
        BrowserInstance -- "CDP Protocol | JSON-RPC | browser/backends/cdp.ts" --> BrowserOS_API["browser_os_api.cc / browser_os_api_helpers.cc"]

        subgraph Layer_7 [7. Execution Primitives]
            BrowserOS_API -- "WebMouseEvent | RenderWidgetHostImpl" --> MouseEv["ForwardMouseEvent()"]
            BrowserOS_API -- "GURL | NavigationController" --> LoadURL["LoadURL()"]
            BrowserOS_API -- "WebKeyboardEvent | RenderWidgetHostImpl" --> KeyEv["ForwardKeyboardEvent()"]
            BrowserOS_API -- "AXActionData | AXNode" --> AXAction["PerformAction()"]
        end

        subgraph Layer_5 [5. Vision System]
            AXTree["AXTreeUpdate (Accessibility Tree)"] -- "ProcessAccessibilityTree()" --> SnapshotProcessor["browser_os_snapshot_processor.cc"]
            SnapshotProcessor -- "InteractiveSnapshot JSON" --> BrowserInstance
        end
    end

    %% Layer 6: File Operations
    subgraph Layer_6 [6. File Operations]
        BrowserOS_API -- "ui::SelectFileDialog" --> NativeDialog["chrome.browserOS.choosePath() -> Native OS Dialog"]
        NativeDialog -- "{path: '/home/user/doc.txt'}" --> BrowserOS_API
    end

    %% Error Boundaries
    ActionsCC x-- "Extension missing" --- Error1["SimpleAlertInfoBar (Infobar Alert)"]
    ProxyPort x-- "Proxy down / Backend not set" --- Error2["503 Service Unavailable"]
    LLM x-- "Hallucination" --- Error3["ChatError.tsx / Agent Retries"]

    %% Data Flow Highlights
    ChatInput -. "user message" .-> LLM
    LLM -. "tool_calls JSON" .-> ChatV2Service
    SnapshotProcessor -. "InteractiveSnapshot" .-> ChatV2Service
    BrowserOS_API -. "WebMouseEvent" .-> MouseEv
```

## Connection Details

| From | To | Protocol | Payload Type | Responsible File |
| :--- | :--- | :--- | :--- | :--- |
| **Toolbar** | **Agent Extension** | Native | N/A | `browser_actions.cc` |
| **Agent Extension** | **Bun Server** | HTTP POST | JSON | `useChatSession.ts` |
| **Bun Server** | **LLM** | HTTP POST | JSON (Tools) | `provider-factory.ts` |
| **Bun Server** | **MCP Proxy** | HTTP POST | JSON-RPC | `mcp-client.ts` |
| **MCP Proxy** | **MCP Sidecar** | HTTP Proxy | JSON-RPC | `browseros_server_proxy.cc` |
| **MCP Sidecar** | **Chromium API** | CDP | JSON-RPC | `browser.ts` |
| **Chromium API** | **Render Pipeline** | Internal C++ | `WebMouseEvent` | `browser_os_api.cc` |

## Execution Flows

### 1. ReAct Loop (Observation -> Reasoning -> Action)
1.  **Observe (AXTree)**: `ChatV2Service` triggers an MCP tool call (e.g., `browser_get_page_content`). Chromium captures the **Accessibility Tree (AXTreeUpdate)**, which is processed by `browser_os_snapshot_processor.cc` into an **InteractiveSnapshot** JSON (including clickable elements and coordinates).
2.  **Reason (LLM)**: The snapshot (as text/JSON) and user message are sent to the **LLM** (OpenAI/Claude). The LLM reasons about the page state and decides on the next action (e.g., "I need to click 'Sign In' at {x:100, y:50}").
3.  **Act (Chromium)**: The LLM returns a `tool_call` JSON. `ChatV2Service` executes this via the **MCP Bridge**, resulting in a **Chromium Primitive** execution, such as `RenderWidgetHostImpl::ForwardMouseEvent()` for a click or `NavigationController::LoadURL()` for navigation.

### 2. Tab Management & Navigation
- **`browser_list_tabs`**: Sidecar calls CDP `Browser.getTabs` -> patched in Chromium to return all tabs.
- **`browser_open_tab`**: Sidecar calls CDP `Browser.createTab` -> patched in Chromium to use `TabStripModel::AddWebContents`.
- **`browser_navigate`**: Sidecar calls `Page.navigate` or `browser_os.navigate` -> maps to `NavigationController::LoadURL`.
- **`browser_get_load_status`**: Calls `chrome.browserOS.getPageLoadStatus` -> queries `WebContents::IsLoading()` and `RenderFrameHost::IsDocumentOnLoadCompletedInMainFrame()`.

### 3. Error Boundaries
- **Extension Missing**: `browser_actions.cc` checks `ExtensionRegistry`. if missing, it shows a `SimpleAlertInfoBar` to the user.
- **Proxy/Backend Down**: If the Sidecar hasn't set the backend port or is crashed, `browseros_server_proxy.cc` returns `503 Service Unavailable`.
- **LLM Hallucination**: Handled at the `ChatV2Service` layer via schema validation (Zod) and at the UI layer via `ChatError.tsx`.

## Key Ports
- **8080**: Agent HTTP Server (Bun) - Receives chat requests from the React extension.
- **9239**: Stable MCP Proxy (Chromium C++) - Provides a fixed endpoint for MCP clients.
- **9225**: MCP Sidecar (Bun) - Ephemeral backend that executes the actual tools.
- **9100**: CDP Server (Chromium C++) - Low-level debugging and control interface.
