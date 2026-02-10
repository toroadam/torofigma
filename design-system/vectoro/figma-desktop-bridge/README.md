# Vectoro Bridge

A Figma plugin that bridges the Figma Plugin API with the Vectoro MCP server, enabling AI-assisted design workflows.

## Overview

Vectoro Bridge runs inside Figma Desktop and provides access to Figma's Plugin API capabilities that aren't available through the REST API alone, including:

- **Variables & Design Tokens**: Create, update, and manage Figma variables
- **Component Manipulation**: Instantiate components, modify properties
- **Node Operations**: Resize, move, style, and manipulate any node
- **Screenshot Capture**: Export nodes as images directly from plugin context
- **Code Execution**: Run arbitrary Figma Plugin API code

## Installation

### Prerequisites

- Figma Desktop app (not web version)
- Figma Desktop must be launched with remote debugging enabled:

```bash
# macOS
open -a "Figma" --args --remote-debugging-port=9222

# Windows
"C:\Users\{username}\AppData\Local\Figma\Figma.exe" --remote-debugging-port=9222
```

### Loading the Plugin

1. Open Figma Desktop
2. Go to **Plugins** → **Development** → **Import plugin from manifest...**
3. Navigate to `design-system/vectoro/figma-desktop-bridge/`
4. Select `manifest.json`
5. The plugin will appear in your development plugins

### Running the Plugin

1. Open any Figma file
2. Go to **Plugins** → **Development** → **Vectoro Bridge**
3. A small status indicator will appear showing connection status:
   - 🟡 Yellow (pulsing): Connecting
   - 🟢 Green (glowing): Connected and ready
   - 🔴 Red: Error

## How It Works

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────┐
│   Vectoro   │────▶│  Vectoro Bridge  │────▶│  Figma API  │
│  MCP Server │◀────│   (this plugin)  │◀────│             │
└─────────────┘     └──────────────────┘     └─────────────┘
     CDP              postMessage              Plugin API
```

1. **Vectoro MCP Server** connects to Figma Desktop via Chrome DevTools Protocol (CDP)
2. **Vectoro Bridge** plugin exposes functions on `window` that the MCP server can call
3. **Plugin API** operations are executed and results returned via postMessage

## Available Operations

### Variable Operations
- `executeCode(code, timeout)` - Run arbitrary Plugin API code
- `updateVariable(variableId, modeId, value)` - Update variable value
- `createVariable(name, collectionId, resolvedType, options)` - Create new variable
- `createVariableCollection(name, options)` - Create variable collection
- `deleteVariable(variableId)` - Delete a variable
- `renameVariable(variableId, newName)` - Rename a variable
- `addMode(collectionId, modeName)` - Add mode to collection
- `renameMode(collectionId, modeId, newName)` - Rename a mode
- `refreshVariables()` - Refresh cached variable data

### Component Operations
- `getLocalComponents()` - Get all local components
- `instantiateComponent(componentKey, options)` - Create component instance
- `requestComponentData(nodeId)` - Get component metadata

### Node Manipulation
- `resizeNode(nodeId, width, height, withConstraints)` - Resize any node
- `moveNode(nodeId, x, y)` - Move/position a node
- `setNodeFills(nodeId, fills)` - Set fill colors
- `setNodeStrokes(nodeId, strokes, strokeWeight)` - Set strokes
- `cloneNode(nodeId)` - Duplicate a node
- `deleteNode(nodeId)` - Delete a node
- `renameNode(nodeId, newName)` - Rename a node
- `setTextContent(nodeId, text, options)` - Set text content
- `createChildNode(parentId, nodeType, properties)` - Create child node

### Visual Validation
- `captureScreenshot(nodeId, options)` - Export node as image (PNG/JPG/SVG)
- `setInstanceProperties(nodeId, properties)` - Set component instance properties

## Troubleshooting

### Plugin not connecting
1. Ensure Figma Desktop was launched with `--remote-debugging-port=9222`
2. Check that the Vectoro MCP server is running
3. Verify no firewall is blocking port 9222

### Status shows "error"
1. Check the Figma console (Plugins → Development → Open Console)
2. Look for error messages in the Vectoro MCP server logs

### Operations timing out
- Some operations on large files may take longer
- The default timeout is 15 seconds, but can be adjusted per operation

## Development

The plugin consists of two files:

- `code.js` - Main plugin code running in Figma's sandbox
- `ui.html` - UI window that bridges communication with MCP

To modify the plugin:
1. Edit the source files
2. In Figma, right-click the plugin → **Run last plugin** to reload

## License

MIT License
