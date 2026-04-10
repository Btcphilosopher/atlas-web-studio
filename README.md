# ATLAS WEB STUDIO

> **Next-generation modular website builder** — build modern, API-driven, Web3-ready sites without writing full applications from scratch.

---

## Overview

Atlas Web Studio is a desktop application (Windows & macOS) built in Python 3.11+ / PySide6. It provides a visual drag-and-drop canvas to build websites from **plug-and-play modules** that export to clean static HTML/CSS/JS.

```
┌─────────────────────────────────────────────────────────────────────┐
│  ATLAS WEB STUDIO                                           v1.0.0  │
├────────────┬──────────────────────────────────────┬─────────────────┤
│  MODULES   │              CANVAS                  │   INSPECTOR     │
│            │                                      │                 │
│ Layout     │  ┌─────── Hero Section ───────────┐  │  Properties     │
│ Content    │  │  Build the Future              │  │  Style          │
│ Commerce   │  └────────────────────────────────┘  │  Layout         │
│ Crypto     │  ┌── Card ─┐ ┌── Card ─┐             │                 │
│ Forms      │  │ Title   │ │ Title   │             │                 │
│ Interactive│  └─────────┘ └─────────┘             │                 │
└────────────┴──────────────────────────────────────┴─────────────────┘
```

---

## Features

### Modular Page Builder
- **23 built-in modules** across 6 categories
- Drag-and-drop from sidebar to canvas
- Click-to-add modules directly
- Resize and reposition with snap-to-grid
- Select components to edit all properties in the Inspector

### Module Categories
| Category | Modules |
|---|---|
| **Layout** | Section, Columns, Navbar, Footer, Hero, Card, Gallery |
| **Content** | Heading, Text, Image, Button, Divider, Spacer, Code, Embed, Social Links |
| **Commerce** | Storefront Grid, Product Page, Shopping Cart |
| **Crypto** | Bitcoin Payment (on-chain + Lightning), Web3 Wallet Connect |
| **Forms** | Contact Form |
| **Interactive** | API Data Block |

### Web3 & Crypto
- **Bitcoin Module**: On-chain address QR + copy, Lightning invoice display, BTC/sats amount, mainnet/testnet
- **Web3 Wallet**: MetaMask connect, multi-chain (ETH, Polygon, Optimism, Arbitrum), balance display

### Commerce
- Full **storefront product grid** with cart widget
- **Product detail pages** with add-to-cart
- **Payment button** (Stripe Checkout integration)

### API Integration
- **API Block**: Fetch any REST endpoint and render data with template syntax `{{data.field}}`
- Auto-refresh at configurable intervals
- Custom headers and POST body support

### Export
- **Static Website** — clean HTML/CSS/JS files, ready to deploy anywhere
- **Project Bundle** — `.atlaszip` archive containing both source and built site
- Live **preview server** on `http://127.0.0.1:8765` (opens in your browser)

---

## Installation

### Prerequisites
- Python 3.11 or newer
- pip

### Install

```bash
git clone https://github.com/your-org/atlas-web-studio.git
cd atlas-web-studio
pip install -r requirements.txt
```

### Run

```bash
python main.py
```

---

## Architecture

```
atlas_web_studio/
├── main.py                    # Entry point
├── config.py                  # Global configuration constants
│
├── core/
│   ├── site_model.py          # Data model: SiteModel, Page, Component, StyleProperties
│   ├── project.py             # Project lifecycle: create, open, save
│   ├── module_engine.py       # Module registry: register, discover, instantiate
│   ├── renderer.py            # Live preview HTTP server
│   └── export.py              # HTML export + bundle export
│
├── modules/                   # All module implementations
│   ├── base_module.py         # BaseModule ABC + PropertyDef
│   ├── content_module.py      # Text, Heading, Image, Button, Divider, Spacer, Code, Embed, Social
│   ├── layout_module.py       # Section, Columns, Navbar, Footer, Hero, Card, Gallery
│   ├── form_module.py         # Contact Form
│   ├── storefront_module.py   # Storefront, Product, Cart
│   ├── payment_module.py      # Stripe payment button
│   ├── api_module.py          # REST API data block
│   ├── bitcoin.py             # Bitcoin + Web3 wallet modules
│   └── web3.py                # Web3 re-export shim
│
├── ui/
│   ├── main_window.py         # QMainWindow: orchestrates all panels
│   ├── toolbar.py             # Top toolbar: file ops, pages, preview, export
│   ├── sidebar.py             # Module palette with search + drag support
│   ├── canvas.py              # Visual editor: ComponentWidget, drag-move-resize
│   ├── inspector.py           # Property editor with grouped fields
│   └── theme.py               # Global dark stylesheet + color palette
│
├── web/
│   └── html_builder.py        # Page → complete HTML document renderer
│
└── integrations/
    └── bitcoin.py             # (source of Bitcoin/Web3 module classes)
```

---

## How Modules Work

Every module inherits from `BaseModule`:

```python
from modules.base_module import BaseModule, PropertyDef

class MyCountdownModule(BaseModule):
    module_type = "my_countdown"    # unique ID, must match ComponentType
    display_name = "Countdown Timer"
    category = "Interactive"
    icon = "⏱"
    default_w = 400
    default_h = 180

    @property
    def property_defs(self):
        return [
            PropertyDef("target_date", "Target Date", "text",
                        default="2025-12-31", group="Settings"),
            PropertyDef("accent_color", "Accent Color", "color",
                        default="#D4A843", group="Style"),
        ]

    def render_html(self, component_id, props, style_css):
        target = props.get("target_date", "")
        accent = props.get("accent_color", "#D4A843")
        return f'''<div id="{component_id}" style="text-align:center;{style_css}">
            <div id="cd-{component_id}" style="font-size:3rem;font-weight:900;color:{accent};"></div>
        </div>'''

    def render_js(self, component_id, props):
        return f'''(function(){{
            var t=new Date("{props.get("target_date","2025-12-31")}");
            setInterval(function(){{
                var diff=t-new Date(),d=Math.floor(diff/86400000);
                document.getElementById("cd-{component_id}").textContent=d+" days";
            }},1000);
        }})();'''
```

### Registering a Custom Module

Add your module file to `modules/` then register it in `core/module_engine.py`:

```python
from modules.my_module import MyCountdownModule
registry.register(MyCountdownModule)
```

Or use the plugin system — place your `.py` file in `~/.atlas_web_studio/plugins/` and Atlas will auto-discover it.

---

## PropertyDef Types

| type | UI Widget | Notes |
|---|---|---|
| `text` | Single-line input | General text values |
| `textarea` | Multi-line input | Long text, JSON |
| `code` | Monospaced textarea | Code snippets |
| `color` | Color picker + hex input | CSS color values |
| `number` | Spin box | Numeric values |
| `select` | Dropdown | Pass `options=[...]` |
| `toggle` | Checkbox | Boolean |
| `url` | Single-line input | URLs, file paths |
| `image` | Single-line input | Image URLs |

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+N` | New Project |
| `Ctrl+O` | Open Project |
| `Ctrl+S` | Save |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `Ctrl+Shift+E` | Export |
| `F5` | Open Preview |
| `Delete` | Delete selected component |

---

## Live Preview

Atlas runs a local HTTP server at `http://127.0.0.1:8765`. Press **F5** or click **Preview** to open the current project in your browser. The preview reflects any unsaved changes immediately.

---

## Export

### Static Website
Exports each page as `index.html`, `page-name.html`, etc., with all CSS inlined. Ready to drop into any static host (Netlify, Vercel, GitHub Pages, S3).

### Project Bundle
Creates a `.atlaszip` archive containing:
- All generated HTML files
- `project.atlas` — the full project source file
- `atlas-manifest.json` — site metadata

---

## Contributing

1. Fork the repo
2. Create a feature branch
3. Add your module or fix
4. Open a PR

---

## License

MIT © Atlas Systems
