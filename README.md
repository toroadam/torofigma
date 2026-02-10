# Toro Design System

A comprehensive design system toolkit featuring **Vectoro** — an AI-powered Figma integration that bridges design and development workflows through the Model Context Protocol (MCP).

---

## 🧠 Vectoro — The Brain

Vectoro is an intelligent MCP server that connects AI assistants (Claude, GPT, etc.) directly to Figma, enabling natural language design operations, automated design system audits, and seamless design-to-code workflows.

### How It Works

```
┌─────────────────────┐          ┌──────────────────┐          ┌─────────────────┐
│    AI Assistant     │   MCP    │     Vectoro      │   REST   │   Figma API     │
│  (Claude, Cursor)   │◄────────►│   MCP Server     │◄────────►│   (Cloud)       │
└─────────────────────┘          └──────────────────┘          └─────────────────┘
                                         │
                                         │ CDP (Chrome DevTools Protocol)
                                         ▼
                                 ┌──────────────────┐          ┌─────────────────┐
                                 │  Vectoro Bridge  │◄────────►│  Figma Desktop  │
                                 │  (Figma Plugin)  │  Plugin  │     App         │
                                 └──────────────────┘   API    └─────────────────┘
```

### The Intelligence Layer

Vectoro's capabilities are powered by several interconnected systems:

| Component | Purpose | Data Sources |
|-----------|---------|--------------|
| **MCP Protocol** | Standardized AI ↔ Tool communication | [Model Context Protocol Spec](https://modelcontextprotocol.io) |
| **Figma REST API** | File data, images, comments, styles | Figma's documented API endpoints |
| **Figma Plugin API** | Variables, real-time manipulation, execution | Direct access via Vectoro Bridge |
| **Design System Manifest** | Component metadata, token relationships | Extracted from Figma file structure |
| **Enrichment Service** | Token resolution, dependency mapping | Runtime analysis of variable bindings |

### What Data Powers Vectoro?

Vectoro doesn't use pre-trained models for design decisions. Instead, it operates on **live data** from your Figma files:

1. **Your Design Tokens** — Colors, typography, spacing, effects extracted in real-time
2. **Component Hierarchies** — Parent-child relationships, variant structures, property definitions
3. **Style Bindings** — Which variables are applied where, dependency graphs
4. **File Structure** — Pages, frames, layers, and their metadata

The AI assistant (Claude, GPT, etc.) provides the reasoning and language understanding, while Vectoro provides the **structured access** to your design system data and the **tools** to manipulate it.

---

## 🔌 MCP Bridge Architecture

The Model Context Protocol (MCP) is an open standard that enables AI assistants to interact with external tools and data sources in a structured way.

### Why MCP?

Traditional integrations require custom code for each AI platform. MCP provides:

- **Standardized tool definitions** — One schema works with any MCP-compatible AI
- **Typed parameters** — Zod schemas ensure valid inputs
- **Streaming support** — Real-time feedback for long operations
- **Resource access** — AI can read files, variables, and state

### Vectoro's MCP Tools

Vectoro exposes **60+ tools** organized by category:

#### 🎨 Design Tokens & Variables
```
figma_get_variables        → Retrieve all design tokens
figma_create_variable      → Create new token
figma_update_variable      → Modify token value
figma_batch_create_variables → Bulk token creation
figma_setup_design_tokens  → Initialize token structure
```

#### 🧩 Components
```
figma_search_components    → Find components by name/category
figma_instantiate_component → Create component instance
figma_get_component        → Retrieve component metadata
figma_get_component_for_development → Implementation-ready data
```

#### ✏️ Node Manipulation
```
figma_execute              → Run arbitrary Plugin API code
figma_resize_node          → Resize any node
figma_move_node            → Reposition elements
figma_set_fills            → Apply colors
figma_set_text             → Update text content
figma_clone_node           → Duplicate elements
```

#### 📊 Analysis & Documentation
```
figma_check_design_parity  → Compare design vs code specs
figma_generate_component_doc → Auto-generate documentation
figma_get_design_system_summary → Design system overview
```

### The Vectoro Bridge Plugin

For operations that require the Figma Plugin API (which isn't accessible via REST), Vectoro uses a companion plugin:

**Vectoro Bridge** runs inside Figma Desktop and:
1. Listens for commands from the MCP server via CDP
2. Executes Plugin API calls (variables, node creation, etc.)
3. Returns results back through the bridge

This enables operations like:
- Reading/writing variables (normally Enterprise-only via REST)
- Real-time node manipulation
- Capturing current canvas state
- Executing arbitrary Plugin API code

---

## 📁 Project Structure

```
torofigma/
├── design-system/
│   └── vectoro/                    # Vectoro MCP Server
│       ├── src/
│       │   ├── local.ts            # Main entry point
│       │   ├── browser-manager.ts  # CDP connection manager
│       │   └── core/
│       │       ├── figma-api.ts    # REST API wrapper
│       │       ├── figma-tools.ts  # MCP tool definitions
│       │       ├── figma-desktop-connector.ts  # Plugin bridge
│       │       ├── design-code-tools.ts  # Parity & docs tools
│       │       └── enrichment/     # Token resolution
│       ├── figma-desktop-bridge/   # Figma plugin
│       │   ├── manifest.json
│       │   ├── code.js
│       │   └── ui.html
│       ├── tests/
│       ├── package.json
│       └── README.md
└── README.md                       # This file
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** ≥ 18.0.0
- **Figma Desktop** (not web version)
- **Figma API Token** — [Get one here](https://www.figma.com/developers/api#access-tokens)

### Installation

```bash
cd design-system/vectoro
npm install
npm run build
```

### Configuration

1. **Set your Figma API token:**
   ```bash
   export FIGMA_API_TOKEN=your_token_here
   ```

2. **Launch Figma Desktop with CDP enabled:**
   ```bash
   # macOS
   open -a "Figma" --args --remote-debugging-port=9222
   
   # Windows
   "C:\Users\{username}\AppData\Local\Figma\Figma.exe" --remote-debugging-port=9222
   ```

3. **Install Vectoro Bridge plugin:**
   - Open Figma Desktop
   - Plugins → Development → Import plugin from manifest...
   - Select `design-system/vectoro/figma-desktop-bridge/manifest.json`

### Connect to AI Assistant

Add to your MCP client config (e.g., Claude Desktop `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "vectoro": {
      "command": "node",
      "args": ["/path/to/design-system/vectoro/dist/local.js"],
      "env": {
        "FIGMA_API_TOKEN": "your_token_here"
      }
    }
  }
}
```

### Start Using

```bash
npm run dev    # Development mode with hot reload
npm start      # Production mode
```

Then ask your AI assistant things like:
- *"What components are in my design system?"*
- *"Create a new color token called `brand-primary` with value `#3B82F6`"*
- *"Check the design parity between Button component and my code"*
- *"Generate documentation for the Card component"*

---

## 🧪 Development

```bash
npm run build       # Compile TypeScript
npm run dev         # Run with tsx (hot reload)
npm test            # Run test suite
npm run lint        # Lint with Biome
npm run type-check  # TypeScript validation
```

### Running Tests

```bash
npm test                    # Run all tests
npm run test:watch         # Watch mode
npm run test:coverage      # With coverage report
```

---

## 📚 Learn More

- **Model Context Protocol**: [modelcontextprotocol.io](https://modelcontextprotocol.io)
- **Figma REST API**: [figma.com/developers/api](https://www.figma.com/developers/api)
- **Figma Plugin API**: [figma.com/plugin-docs](https://www.figma.com/plugin-docs/)

---

## 📄 License

MIT License
