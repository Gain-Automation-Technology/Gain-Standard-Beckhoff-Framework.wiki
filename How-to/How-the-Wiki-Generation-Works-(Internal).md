<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 8px; margin-bottom: 24px; color: white;">
  <h1 style="margin: 0; color: white; font-size: 28px;">📚 How the Wiki Generation Works (Internal)</h1>
  <p style="margin: 8px 0 0 0; opacity: 0.9; font-size: 16px;">Gain Beckhoff Library - How-to Guide</p>
</div>

<div style="background: #f8f9fa; border-left: 4px solid #28a745; padding: 16px; margin-bottom: 24px;">
  <strong>💡 Quick Navigation</strong><br>
  Use your browser's table of contents (Ctrl+F to search) or the section headers below to quickly jump to specific parts of this guide.
</div>

<div style="max-width: 900px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; line-height: 1.6;">


# How the Wiki Generation Works (Internal)

This page provides a step-by-step, file-by-file walkthrough of the entire process that transforms TwinCAT source code into a structured, navigable wiki. This documentation is for internal use only and is included exclusively in the private wiki.

---

## Step 1: Entry Point (`generate_wiki.py`)

- The process starts when you run `generate_wiki.py` (directly or via CI).
- This script parses CLI arguments (e.g., `--wiki-type`, `--output-dir`) and creates a `WikiConfig` object.
- It then instantiates the main `WikiGenerator` class from `wiki_generator/wiki_generator.py`.

## Step 2: Configuration (`config.py`)

- `WikiConfig` (in `config.py`) holds all settings:
  - Output directory, template path, filtering rules (e.g., `exclude_from_public`), library list, etc.
- Determines if this is a public or private wiki run.

## Step 3: Content Discovery (`content_discovery.py`)

- `ContentDiscovery` scans all submodule folders for:
  - TwinCAT project files (`.sln`, `.tsproj`, `.plcproj`)
  - Source files (`.TcPOU`, `.TcGVL`, `.TcDUT`)
  - How-to guides (`How-to/*.md`)
  - PDF docs (`Docs/*.pdf`)
- It builds an index of all discovered content.

## Step 4: Source Parsing & Extraction (`content_processing.py`)

- `ContentProcessor` parses each discovered source file:
  - Extracts POUs, GVLs, DUTs, and their metadata
  - Optionally, exports and parses PLCOpen XML (if enabled)
  - Looks for `_Wiki_implementation.md` files for custom doc blocks
- All parsed items are converted into domain objects (see `domain.py`).

## Step 5: Domain Modeling (`domain.py`)

- All content is represented as Python classes:
  - `LibraryInfo`, `PDFDocument`, `HowToGuide`, `LibraryVersion`, etc.
- These objects are passed through the rest of the pipeline.

## Step 6: Cross-Referencing & Aggregation (`wiki_generator.py`)

- The generator resolves all type references, dependencies, and relationships between libraries.
- Aggregates POUs, GVLs, DUTs, and interfaces for sidebar and overview pages.

## Step 7: Template Rendering (`template_engine.py`)

- `TemplateEngine` loads Jinja2 templates from `templates/wiki/`.
- For each page type (library, POU, GVL, DUT, How-to, etc.):
  - Prepares a context dictionary with all relevant data
  - Renders the template to Markdown
  - Handles fallback rendering if a template fails
- Generates Mermaid diagrams for type/structure visualization.

## Step 8: Output & Structure (`wiki_generator.py`)

- All rendered pages are written to the output directory (e.g., `wiki-private/`).
- The folder structure is flattened for GitHub Wiki compatibility.
- `_Sidebar.md` and `Home.md` are generated with navigation links.
- Only the private wiki includes links to internal pages (like this one and GBL_Base).

## Step 9: Filtering & Privacy (`config.py` and `wiki_generator.py`)

- If generating a public wiki, any library in `exclude_from_public` (default: `GBL_Base`) is omitted from all navigation and page generation.
- Internal-only docs (like this page) are included only in the private wiki.

## Step 10: CI/CD Automation (`.github/workflows/main.yml` & `publish-wiki.ps1`)

- On every push, GitHub Actions runs the generator twice:
  1. Public wiki (filtered)
  2. Private wiki (full)
- Each is published to its respective GitHub wiki repository using `publish-wiki.ps1`.

---

### File-by-File Summary

- `generate_wiki.py`: Entry point, CLI, config
- `config.py`: All settings, filtering, output dirs
- `content_discovery.py`: Finds all source/docs
- `content_processing.py`: Parses TwinCAT source, builds objects
- `domain.py`: Data models for all content
- `wiki_generator.py`: Orchestrates the full process, aggregation, output
- `template_engine.py`: Loads and renders Jinja2 templates
- `templates/wiki/`: All page templates (Jinja2)
- `.github/workflows/main.yml`: CI workflow for automation
- `publish-wiki.ps1`: Publishes wiki to GitHub

---

*This page is for internal use only and is not published to the public wiki.*


</div>

---

<div style="background: #f1f8ff; border: 1px solid #c5d6e8; border-radius: 6px; padding: 16px; margin-top: 32px;">
  <strong>📖 Need more help?</strong><br>
  <ul style="margin: 8px 0 0 0; padding-left: 20px;">
    <li>Check other <a href="../How-to.md">How-to guides</a></li>
    <li>Browse the <a href="../Home.md">library documentation</a></li>
    <li>Review the <a href="../Gain-PLC-Standard.md">PLC standards</a></li>
  </ul>
</div>