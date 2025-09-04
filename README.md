# Filecoin Onchain Cloud Documentation

This repository contains documentation for the Filecoin Onchain Cloud Storage Provider flow.

## Files

- `storage-provider-flow.md` - Markdown file containing the Mermaid diagram and process documentation
- `preview.html` - HTML file for previewing the Mermaid diagram in a browser

## Viewing the Diagrams

### Option 1: HTML Preview (Recommended)
Simply open `preview.html` in any modern web browser. The Mermaid diagram will render automatically using the CDN-hosted Mermaid library.

```bash
# On macOS
open preview.html

# On Linux
xdg-open preview.html

# Or use any browser directly
```

### Option 2: Markdown with Mermaid Support
The `storage-provider-flow.md` file contains the raw Mermaid diagram code. You can view it in:
- GitHub (automatically renders Mermaid diagrams)
- VS Code with a Mermaid preview extension
- Any Markdown editor with Mermaid support

### Option 3: Online Mermaid Editor
Copy the Mermaid code from `storage-provider-flow.md` and paste it into:
- [Mermaid Live Editor](https://mermaid.live)
- [Mermaid Chart Editor](https://www.mermaidchart.com/)

## Diagram Overview

The flow diagram illustrates:
1. **Storage Provider Onboarding** - Initialization and registration process
2. **Service Activation** - Running Curio with public service
3. **Client Interaction** - Data upload and payment process
4. **Payment Settlement** - Periodic payment processing
5. **Service Termination** - Shutdown procedures

The diagram uses different colors to represent different actors and stages:
- Light blue: Storage provider setup steps
- Orange: Client actions
- Purple: Transaction processing
- Green: Active service state
- Red: Termination