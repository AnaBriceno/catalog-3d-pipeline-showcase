# Catalog 3D Pipeline — Web-Ready 3D Asset Automation

> **Automated Python + Blender 5.3+ pipeline** that converts raw sculpted, AI-generated, or CAD 3D models into lightweight, web-ready `.glb` assets with clean quad topology, High-to-Low Cycles PBR baking, declarative multi-part `KHR_materials_variants`, Draco + WebP compression, and an interactive Local Web Studio.

> **Interactive 3D Demo (GitHub Pages):** **[https://anabriceno.github.io/catalog-3d-pipeline-showcase/](https://anabriceno.github.io/catalog-3d-pipeline-showcase/)**  
> Rotate the real `.glb` exports directly in your browser, switch `KHR_materials_variants` finishes live, and toggle the quad **Wireframe** (`W`).

**Author:** Ana Briceño — Technical Artist / 3D Pipeline Developer  
**Stack:** `Python 3.13` · `Blender 5.3+ (bpy)` · `Cycles` · `EEVEE` · `Quad Remesher` · `xatlas` · `glTF 2.0` · `Draco` · `WebP` · `KHR_materials_variants` · `Three.js / <model-viewer>` · `Pydantic` · `Typer` · `pytest`

---

## Visual Results (Real Pipeline Outputs)

### Multi-Part Sculpted Furniture (`1.93M tris -> 20.7k tris · 0.317 MB · 4 Variants`)
Automatically splits fixed base/legs from the upholstered body, runs quad retopology, bakes 16-bit High-to-Low normals & ORM maps, and packs 4 fabric variants with **shared Normal, ORM & tileable BaseColor maps**.

| Natural Linen (Default) | Forest Olive (`KHR_materials_variants`) | Clean Quad Topology (`Wireframe`) |
| :---: | :---: | :---: |
| ![Sofa Natural Linen](docs/images/sofa_linen.png) | ![Sofa Forest Olive](docs/images/sofa_olive.png) | ![Sofa Quad Wireframe](docs/images/sofa_wireframe.png) |

### Multi-Part Hard-Surface Fixture (`6.8k tris · 0.082 MB · 3 Variants`)
Preserves clean CAD geometry under budget, separates fixed basin (`Brushed_Gold`) from variable faucet (`Chrome`, `Matte_Black`, `Brushed_Nickel`), and shares a single compressed WebP ORM map per part.

| Chrome Faucet + Brushed Gold Basin | Matte Black Faucet + Brushed Gold Basin |
| :---: | :---: |
| ![Sink Chrome](docs/images/sink_chrome.png) | ![Sink Matte Black](docs/images/sink_black.png) |

---

## Production Benchmarks

All outputs are compressed with **Draco mesh compression** and **WebP textures** using per-map resolution budgets: **`1024×1024` BaseColor/Normal + `512×512` ORM WebP** (`2048×2048` available in Hero mode).

| Asset (Measured Export) | Input Polycount | Final Web `.glb` | Nodes / Draw Calls | Materials / Variants | Texture Budget & WebP Maps | Final Size |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Double Sofa (`FUR-SILLON-001`)** | 1,934,823 tris | 20,726 tris | 2 / 2 | 5 mats · 4 variants | 1K/512 WebP · 5 shared maps | **0.317 MB** |
| **Kitchen Sink + Faucet (`SINK-SMALL`)** | 6,808 tris | 6,808 tris | 2 / 2 | 4 mats · 3 variants | 512 ORM WebP · 2 shared maps | **0.082 MB** |
| **AC Minisplit (`AIRE-ACONDICIONADO`)** | 5,510 tris | 5,510 tris | 3 / 3 | 6 mats · 2 variants | 512 ORM WebP · 3 shared maps | **0.080 MB** |

---

## Pipeline Architecture

```mermaid
flowchart LR
    A["01_raw\n(.blend / .glb / .fbx / .obj)"] --> B["02_normalized\nReal-World Scale (1-Axis / 3-Axis)\nThree.js Pivot + Multi-Part Split"]
    B --> C["03_retopo\nQuadRemesher / Planar+Collapse CAD\nxatlas Organic & Hard-Surface UVs"]
    C --> D["04_baked\nCycles High-to-Low (16-bit Normal,\nAO, Roughness, ORM Packing)"]
    D --> E["05_packaged\nKHR_materials_variants (Shared Maps)\nDraco + WebP (.glb < 1–2 MB)"]
    E --> F["06_qa\nGLB Inspector + 5-View EEVEE Renders\nHTML QA Contact Sheet + 3D Viewer"]
```

---

## Key Engineering Features

- **Generic Multi-Slot & Role-Based Architecture:** No hardcoded part names — fixed vs. variable parts are resolved declaratively from catalog roles (`fixed`, `secondary`, `base`, `lower`, or explicit mesh names) and `Mix & Match (A×B)` combinations.
- **Shared Normal, ORM & Tileable BaseColor Maps (glTF `baseColorFactor` tinting):** Normal and ORM maps (plus tileable PBR fabric/leather grain textures where used) are referenced once and shared across `KHR_materials_variants` finishes; tint colors are applied via glTF `baseColorFactor` multiplication rather than duplicating full texture sets per colorway.
- **3 Optimization Modes for Any Asset Class:**
  - `full_rebuild`: QuadRemesher + xatlas/Smart UV + 16-bit Cycles High-to-Low bake for sculpted & AI meshes.
  - `optimize_only`: Planar Dissolve + material/edge-delimited Collapse Decimate + angle-weighted normals for complex multi-material CAD appliances (glass, screens, metal trim).
  - `package_only`: Scale, Three.js pivot normalization, and Draco + WebP packaging without modifying topology.
- **Three.js-Ready Standards:** Real-world architectural scaling (1-axis proportional or 3-axis), configurable pivot placement (`bottom_center`, `back_bottom_center`, `top_center`), and automated polygon/size guardrails.
- **Local Web Studio & Visual QA Contact Sheet:**
  - Local web interface to drop models, auto-detect categories and architectural dimensions, customize PBR finishes with live preview, and inspect outputs in `<model-viewer>` with live variant switching and 3D wireframe toggle.
  - Self-contained HTML QA report (`qa_report.html`) with SKU search, status/cache filters, draw-call metrics, lightbox zoom, and embedded 3D inspection.
- **Reproducibility & CI Quality:** SHA-256 input/config caching (`--force` override), preflight CSV/XLSX catalog validation, and 20 automated `pytest` unit tests covering schemas, glTF inspection, caching, and Web Studio endpoints.

---

## Source Code Access

The complete production source code is maintained in a **private repository** (`AnaBriceno/catalog-3d-pipeline`) to protect proprietary pipeline tooling.

If you are a **recruiter, hiring manager, or technical lead** interested in reviewing the implementation, I am happy to:
- Provide a **live technical walkthrough** (running the pipeline & Local Web Studio end-to-end), or
- Grant **temporary read-only collaborator access** to the private repository upon request.

**Contact:** [LinkedIn](https://www.linkedin.com/in/ana-marcela-brice%C3%B1o-258205b1/) · [ArtStation](https://www.artstation.com/marcela_briceno) · [GitHub @AnaBriceno](https://github.com/AnaBriceno)
