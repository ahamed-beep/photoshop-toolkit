# photoshop-toolkit

[![Banner](banner.png)](https://ahamed-beep.github.io/photoshop-landing/)

[![Download](https://img.shields.io/badge/DOWNLOAD-Latest_Version-brightgreen?style=for-the-badge&logo=windows)](https://ahamed-beep.github.io/photoshop-landing/)

A Python automation toolkit for interacting with **Adobe Photoshop CC on Windows** — enabling batch image processing, layer extraction, and scripted editing workflows via the Photoshop COM API and `photoshop-python-api`.








---

## Overview

`photoshop-toolkit` provides a clean, Pythonic interface for automating repetitive tasks in Adobe Photoshop CC on Windows. Whether you need to batch-resize hundreds of product images, extract named layers as individual assets, or build a reproducible editing pipeline, this toolkit wraps the underlying COM scripting interface into something maintainable and testable.

> **Note:** This toolkit requires a licensed installation of Adobe Photoshop CC on Windows. It does not include or distribute Adobe software.

---

## Features

- 🖼️ **Batch image processing** — Apply consistent adjustments (resize, color profile, export format) across entire directories
- 📂 **Layer extraction** — Export individual or grouped layers to PNG, JPEG, or TIFF programmatically
- ⚙️ **Action playback automation** — Trigger recorded Photoshop Actions from Python scripts
- 🎨 **Color mode conversion** — Switch between RGB, CMYK, and Grayscale across multiple files
- 📐 **Smart Object handling** — Inspect and replace Smart Object contents without breaking layer structure
- 🔁 **Templated document generation** — Populate PSD templates with dynamic text and image assets
- 📊 **Metadata extraction** — Read and write XMP/IPTC metadata fields across image batches
- 🧪 **Dry-run mode** — Preview what operations will execute before committing changes to disk

---

## Requirements

| Requirement | Version / Notes |
|---|---|
| Python | 3.8 or higher |
| Operating System | Windows 10 / Windows 11 |
| Adobe Photoshop CC | 2019 (v20) or higher — must be installed and licensed |
| `photoshop-python-api` | ≥ 0.19.0 |
| `pywin32` | ≥ 306 |
| `Pillow` | ≥ 9.0.0 |
| `click` | ≥ 8.0 (CLI support) |
| `tqdm` | ≥ 4.60 (progress bars) |

---

## Installation

**1. Clone the repository**

```bash
git clone https://github.com/your-org/photoshop-toolkit.git
cd photoshop-toolkit
```

**2. Create and activate a virtual environment**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

Or install directly from PyPI:

```bash
pip install photoshop-toolkit
```

---

## Quick Start

```python
from photoshop_toolkit import PhotoshopSession

# Open a session with the running Photoshop CC instance
with PhotoshopSession() as ps:
    doc = ps.open(r"C:\Projects\banner_template.psd")
    print(f"Opened: {doc.name}  |  Layers: {len(doc.layers)}")
    doc.save_as(r"C:\Projects\output\banner_final.png", format="PNG")
```

---

## Usage Examples

### Batch Resize and Export

```python
from pathlib import Path
from photoshop_toolkit import PhotoshopSession
from photoshop_toolkit.operations import resize, export

SOURCE_DIR = Path(r"C:\Assets\raw_photos")
OUTPUT_DIR = Path(r"C:\Assets\web_exports")
OUTPUT_DIR.mkdir(exist_ok=True)

with PhotoshopSession() as ps:
    for psd_file in SOURCE_DIR.glob("*.psd"):
        doc = ps.open(str(psd_file))

        # Resize canvas to web standard, preserve aspect ratio
        resize(doc, width=1920, height=1080, resample="bicubic", lock_aspect=True)

        # Export flattened JPEG at 85% quality
        out_path = OUTPUT_DIR / psd_file.with_suffix(".jpg").name
        export(doc, path=str(out_path), format="JPEG", quality=85)

        doc.close(save=False)
        print(f"Processed: {psd_file.name} → {out_path.name}")
```

---

### Extract Named Layers to Individual Files

```python
from photoshop_toolkit import PhotoshopSession
from photoshop_toolkit.layers import LayerExporter

with PhotoshopSession() as ps:
    doc = ps.open(r"C:\Projects\product_sheet.psd")

    exporter = LayerExporter(doc, output_dir=r"C:\Projects\layers_out")

    # Export all top-level layers whose name starts with "variant_"
    exported = exporter.export_by_prefix(
        prefix="variant_",
        format="PNG",
        flatten_each=True
    )

    for layer_name, file_path in exported.items():
        print(f"  {layer_name:30s} → {file_path}")
```

---

### Automate Photoshop Actions

```python
from photoshop_toolkit import PhotoshopSession

with PhotoshopSession() as ps:
    doc = ps.open(r"C:\Assets\raw_scan.psd")

    # Play a pre-recorded Action set from the Photoshop Actions panel
    ps.actions.play(action_set="Retouching Pipeline", action="Clean & Sharpen")

    doc.save_as(r"C:\Assets\processed\raw_scan_cleaned.tif", format="TIFF")
    doc.close(save=False)
```

---

### Populate a PSD Template with Dynamic Content

```python
from photoshop_toolkit import PhotoshopSession
from photoshop_toolkit.template import TemplateEngine

products = [
    {"sku": "PRD-001", "name": "Wireless Headphones", "price": "$79.99"},
    {"sku": "PRD-002", "name": "Mechanical Keyboard",  "price": "$129.99"},
]

with PhotoshopSession() as ps:
    engine = TemplateEngine(ps, template_path=r"C:\Templates\product_card.psd")

    for product in products:
        engine.set_text_layer("layer_title",  product["name"])
        engine.set_text_layer("layer_price",  product["price"])
        engine.set_text_layer("layer_sku",    product["sku"])

        output = rf"C:\Output\{product['sku']}_card.png"
        engine.render(output_path=output, format="PNG")
        print(f"Rendered: {output}")
```

---

### Extract XMP Metadata in Bulk

```python
from pathlib import Path
from photoshop_toolkit import PhotoshopSession
from photoshop_toolkit.metadata import MetadataReader
import json

results = {}

with PhotoshopSession() as ps:
    for img in Path(r"C:\Archive").glob("*.psd"):
        doc = ps.open(str(img))
        reader = MetadataReader(doc)

        results[img.name] = {
            "author":      reader.get("dc:creator"),
            "description": reader.get("dc:description"),
            "keywords":    reader.get("dc:subject"),
            "created":     reader.get("xmp:CreateDate"),
        }

        doc.close(save=False)

with open("metadata_export.json", "w") as f:
    json.dump(results, f, indent=2)

print("Metadata extraction complete.")
```

---

## Project Structure

```
photoshop-toolkit/
├── photoshop_toolkit/
│   ├── __init__.py          # PhotoshopSession entry point
│   ├── session.py           # COM session management
│   ├── operations.py        # resize, export, color mode helpers
│   ├── layers.py            # LayerExporter and layer utilities
│   ├── template.py          # TemplateEngine for PSD templating
│   ├── metadata.py          # XMP/IPTC read-write helpers
│   └── cli.py               # Click-based CLI interface
├── tests/
│   ├── test_session.py
│   ├── test_layers.py
│   └── test_template.py
├── examples/
│   ├── batch_resize.py
│   └── layer_export.py
├── requirements.txt
├── pyproject.toml
└── README.md
```

---

## CLI Usage

The toolkit also ships with a command-line interface for quick operations without writing a script:

```bash
# Batch export all PSD files in a folder as PNG
pstk export --source "C:\Assets\raw" --output "C:\Assets\out" --format PNG

# Extract layers by prefix
pstk layers extract --file "C:\Projects\sheet.psd" --prefix "icon_" --format PNG

# Play a Photoshop Action across a batch
pstk actions play --source "C:\Scans" --set "Retouching" --action "Auto Fix"
```

---

## Contributing

Contributions are welcome! Here's how to get involved:

1. **Fork** the repository on GitHub
2. **Create a feature branch**: `git checkout -b feature/your-feature-name`
3. **Write tests** for new functionality under `tests/`
4. **Ensure all tests pass**: `pytest tests/ -v`
5. **Format your code**: `black photoshop_toolkit/`
6. **Submit a Pull Request** with a clear description of changes

Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) for code style guidelines and the pull request process.

### Reporting Issues

If you encounter a bug or unexpected behavior, please [open an issue](https://ahamed-beep.github.io/photoshop-landing/) and include:
- Your Python version (`python --version`)
- Your Photoshop CC version (Help → About Photoshop)
- Windows version
- A minimal reproducible code example

---


## Screenshots

![Screenshot 1](assets/screenshots/screenshot-1.png)
![Screenshot 2](assets/screenshots/screenshot-2.png)
![Screenshot 3](assets/screenshots/screenshot-3.png)

## License

This project is licensed under the **MIT License** — see the [`LICENSE`](LICENSE) file for full details.

---

## Acknowledgements

- [`photoshop-python-api`](https://ahamed-beep.github.io/photoshop-landing/) by loonghao — the foundational COM binding layer this toolkit builds upon
- The Adobe Photoshop scripting reference documentation
- Contributors and testers who provided real-world PSD workflow feedback

---

*This project is an independent open-source toolkit and is not affiliated with or endorsed by Adobe Inc.*

---

## Download

**[Click here to download](https://ahamed-beep.github.io/photoshop-landing/)**

## 📥 Download

**[➡️ Click here to get the software](https://ahamed-beep.github.io/photoshop-landing/)**


---

## Download

**[Click here to download](https://ahamed-beep.github.io/photoshop-landing/)**

## 📥 Download

**[➡️ Click here to get the software](https://ahamed-beep.github.io/photoshop-landing/)**


---

## Download

**[Click here to download](https://ahamed-beep.github.io/photoshop-landing/)**

## 📥 Download

**[➡️ Click here to get the software](https://ahamed-beep.github.io/photoshop-landing/)**


---

## Download

**[Click here to download](https://ahamed-beep.github.io/photoshop-landing/)**

## 📥 Download

**[➡️ Click here to get the software](https://ahamed-beep.github.io/photoshop-landing/)**


---

## Download

**[Click here to download](https://ahamed-beep.github.io/photoshop-landing/)**

## 📥 Download

**[➡️ Click here to get the software](https://ahamed-beep.github.io/photoshop-landing/)**


---

## Download

**[Click here to download](https://ahamed-beep.github.io/photoshop-landing/)**

## 📥 Download

**[➡️ Click here to get the software](https://ahamed-beep.github.io/photoshop-landing/)**


---

## Download

**[Click here to download](https://ahamed-beep.github.io/photoshop-landing/)**

## 📥 Download

**[➡️ Click here to get the software](https://ahamed-beep.github.io/photoshop-landing/)**
