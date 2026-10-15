# Pubflow `Full Packs` (`templates/full-packs/`)

> **What is a `Full Pack` (`Full Blueprint Pack`)?**  
> While `templates/bases/` contains the **`Blueprint Base`** (`/blueprint/*.md` + `.blueprint.ir.json` where you can swap any framework in `03-apps-and-architecture.md` and generate code on demand), `templates/full-packs/` defines **pre-built multi-repository systems** where the Frontend Web, Mobile App, and Backend API repositories are already written, wired to `Flowless`, and governed by `/blueprint`.

---

## Difference Between `templates/bases/` and `templates/full-packs/`

| Capability | `templates/bases/` (`Blueprint Base`) | `templates/full-packs/` (`Full Blueprint Pack`) |
|---|---|---|
| **What it contains** | The 9-file `/blueprint/` architectural specification (`BLUEPRINT.md`, `01`..`07`, `.blueprint.ir.json`). | The 9-file `/blueprint/` **plus** pre-built repositories for Web, Mobile, and Backend API. |
| **Framework choice** | Includes a default framework in `03-apps-and-architecture.md` that you can **swap to any framework** (`Node`, `Go`, `Python`, `Rust`, `Elixir`, `React`, `Next.js`) before generating. | Pre-built in the pack's canonical stack so it runs in seconds without waiting for code generation. |
| **Best for** | Architects, developers with a custom stack preference, or teams exporting `/blueprint` to `Cursor` / `Claude Code`. | Founders, agencies, and teams who want the entire multi-app system running immediately. |
