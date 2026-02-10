# Vectoro

A local MCP (Model Context Protocol) server for Figma integration, enabling AI-assisted design workflows and design system tooling.

## Overview

Vectoro connects AI assistants to Figma through the MCP protocol, providing:

- **Console Monitoring**: Capture and stream Figma plugin console logs
- **Screenshot Capture**: Export nodes and pages as images
- **Variable Management**: Create, update, and manage Figma design tokens
- **Component Operations**: Instantiate, modify, and document components
- **Design System Tools**: Extract styles, check parity, generate documentation
- **Node Manipulation**: Resize, move, style, and transform any Figma node

## Prerequisites

- **Node.js** >= 18.0.0
- **Figma Desktop** app (not web version)
- **Figma API Token** (for REST API operations)

## Installation

```bash
cd design-system/vectoro
npm install
npm run build
```

## Configuration

### Environment Variables

Create a `.env` file or set these environment variables:

```bash
# Required for REST API operations (file data, images, etc.)
FIGMA_API_TOKEN=your_figma_api_token

# Optional: Enable debug logging
DEBUG=vectoro:*
```

### Figma Desktop Setup

For full functionality, Figma Desktop must be launched with remote debugging enabled:

```bash
# macOS
open -a "Figma" --args --remote-debugging-port=9222

# Windows
"C:\Users\{username}\AppData\Local\Figma\Figma.exe" --remote-debugging-port=9222

# Linux
figma --remote-debugging-port=9222
```

### Installing Vectoro Bridge Plugin

For advanced operations (variables, code execution, screenshots from plugin context):

1. Open Figma Desktop
2. Go to **Plugins** → **Development** → **Import plugin from manifest...**
3. Navigate to `design-system/vectoro/figma-desktop-bridge/`
4. Select `manifest.json`
5. Run the plugin: **Plugins** → **Development** → **Vectoro Bridge**

## Usage

### Starting the MCP Server

```bash
# Development mode (with hot reload)
npm run dev

# Production mode
npm run build
npm start
```

### Connecting to an AI Assistant

Add Vectoro to your MCP client configuration. For Claude Desktop (`claude_desktop_config.json`):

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

For Cursor or other MCP clients, refer to their documentation for MCP server configuration.

## Available Tools

### Console & Navigation
- `figma_get_status` - Check connection status
- `figma_navigate` - Navigate to a Figma URL
- `figma_get_console_logs` - Retrieve console logs
- `figma_watch_console` - Stream logs in real-time
- `figma_reload_plugin` - Reload the current plugin
- `figma_reconnect` - Force reconnection to Figma

### Screenshot & Visual
- `figma_take_screenshot` - Export page/node as image via REST API
- `figma_capture_screenshot` - Export via plugin (current state)

### Variables & Tokens
- `figma_get_variables` - Get all variables/design tokens
- `figma_update_variable` - Update a variable value
- `figma_create_variable` - Create a new variable
- `figma_delete_variable` - Delete a variable
- `figma_batch_create_variables` - Create multiple variables
- `figma_batch_update_variables` - Update multiple variables
- `figma_setup_design_tokens` - Create complete token structure

### Components
- `figma_get_design_system_summary` - Overview of design system
- `figma_search_components` - Search for components
- `figma_get_component_details` - Get component metadata
- `figma_instantiate_component` - Create component instance
- `figma_get_component` - Get component data
- `figma_get_component_image` - Render component as image
- `figma_get_component_for_development` - Get implementation-ready data

### Node Manipulation
- `figma_execute` - Run arbitrary Figma Plugin API code
- `figma_resize_node` - Resize any node
- `figma_move_node` - Move/position a node
- `figma_set_fills` - Set fill colors
- `figma_set_strokes` - Set stroke styles
- `figma_clone_node` - Duplicate a node
- `figma_delete_node` - Delete a node
- `figma_rename_node` - Rename a node
- `figma_set_text` - Set text content
- `figma_create_child` - Create child node
- `figma_set_instance_properties` - Set component instance props

### File & Style Data
- `figma_get_file_data` - Get file structure
- `figma_get_styles` - Get all styles
- `figma_get_token_values` - Get resolved token values

### Design System Tools
- `figma_check_design_parity` - Compare design vs code
- `figma_generate_component_doc` - Generate component documentation
- `figma_arrange_component_set` - Organize component variants

## Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────┐
│   AI Assistant  │────▶│     Vectoro      │────▶│  Figma API  │
│  (Claude, etc)  │◀────│   MCP Server     │◀────│   (REST)    │
└─────────────────┘     └──────────────────┘     └─────────────┘
       MCP                      │
                               ▼
                    ┌──────────────────┐     ┌─────────────┐
                    │  Vectoro Bridge  │────▶│  Figma App  │
                    │  (Figma Plugin)  │◀────│ (Plugin API)│
                    └──────────────────┘     └─────────────┘
                           CDP
```

- **MCP Protocol**: Communication between AI and Vectoro
- **REST API**: File data, images, comments (requires API token)
- **CDP (Chrome DevTools Protocol)**: Browser automation for Figma Desktop
- **Plugin API**: Advanced operations via Vectoro Bridge plugin

## Development

### Scripts

```bash
npm run build       # Compile TypeScript
npm run dev         # Run in development mode
npm run test        # Run tests
npm run lint        # Lint code
npm run type-check  # Check types without emitting
```

### Project Structure

```
vectoro/
├── src/
│   ├── local.ts              # Main entry point
│   ├── browser-manager.ts    # Browser connection
│   ├── browser/              # Browser adapters
│   └── core/                 # Core modules
│       ├── config.ts
│       ├── console-monitor.ts
│       ├── figma-api.ts
│       ├── figma-tools.ts
│       ├── figma-desktop-connector.ts
│       ├── enrichment/
│       └── types/
├── figma-desktop-bridge/     # Figma plugin
│   ├── manifest.json
│   ├── code.js
│   └── ui.html
├── tests/
├── package.json
└── tsconfig.json
```

## Troubleshooting

### "Cannot connect to Figma Desktop"
- Ensure Figma Desktop was launched with `--remote-debugging-port=9222`
- Check that port 9222 is not blocked by firewall
- Verify Figma Desktop is running (not just web version)

### "Figma API token required"
- Set the `FIGMA_API_TOKEN` environment variable
- Get a token from Figma Settings → Account → Personal Access Tokens

### "Bridge plugin not responding"
- Open the Vectoro Bridge plugin in Figma (Plugins → Development → Vectoro Bridge)
- Check the plugin status indicator (should be green)
- Try reloading the plugin or the Figma file

### Operations timing out
- Large files may require longer timeouts
- Check your network connection
- For REST API operations, verify your API token has appropriate permissions

## License

MIT License
