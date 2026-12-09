# Poster Presentation — CADEX

**Group DP-07** | **Course:** ECSE 458N2 Capstone Design Project | **Date:** December 4, 2026  
**Faculty of Engineering, McGill University**  
**Advisors:** Prof. Lili Wei (McGill University), Prof. Nimmi Weeraddana (University of Calgary)

---

## 1. Motivation & Objectives *(Samia)*

Video games are built from both source code and non-code assets (audio files, textures, prefabs, scenes, 3D models). Existing analysis tools focus almost exclusively on source code, even though non-code assets represent **97.2%** of dependency graph nodes in studied production games (Sun et al., ICSE-SEIP 2024).

This motivated **CADEX** — a free, open-source desktop tool that helps Unity developers:
- Track **Asset-to-Asset**, **Code-to-Code**, and **Code-to-Asset** dependencies in a unified graph.
- Understand change impact before modifying or refactoring code and assets.
- Identify unused assets and validate dependency extraction on both controlled and real-world Unity projects.

## 2. Modular System Architecture *(Bora)*

CADEX separates extraction, graph processing, and visualization into decoupled components:
1. **Desktop Application (CADEX):** Lets the user select and analyze a Unity project and communicates with the local Analysis API.
2. **Analysis API:** Coordinates the Unity Asset Extractor and Roslyn-based C# Code Analyzer, storing extracted outputs in a standardized JSON format.
3. **GraphEngine:** Ingests the JSON outputs and constructs directed graphs where nodes represent assets or code entities and edges represent dependency relationships.
4. **Visualizer:** Interactively renders the resulting Asset, Code, and Code-Asset graphs.

## 3. Three-Step Dependency Extraction *(Alexander)*

1. **Asset-to-Asset Graph:** Queries Unity's `AssetDatabase` to collect every asset's GUID and serialized dependencies.
2. **Code-to-Code Graph:** Consumes Unity's compilation manifest and uses **Microsoft Roslyn** to analyze C# source code, creating type nodes and edges for inheritance, interface implementation, type references, and method calls.
3. **Code-to-Asset Linking:** Connects C# code nodes to Unity asset nodes via serialized fields and runtime load calls (`Resources`, `SceneManager`, `Addressables`) to produce the unified Code-Asset graph.

## 4. Analysis API, Performance & Safety *(Youssef)*

A single API request triggers extraction and returns all three graphs, designed around two priorities:
- **Speed (Incremental Fingerprinting):** The API fingerprints the project and only re-runs what changed. If only C# code was modified, it skips Unity completely — returning updated results in ~4 seconds instead of ~2 minutes.
- **Safety:** Requests user consent before installing the exporter package into a Unity project, refuses to run with unsaved changes, and never overwrites the last known-good cache on a failed run.
- **UI Migration:** Migrated from the initial WinForms prototype to cross-platform **Avalonia UI** to display all three graphs interactively.

## 5. CADEX Desktop Application *(Maëlle)*

CADEX turns raw dependency data into an interactive exploration workflow:
- Search for any asset or code element and inspect both its outgoing dependencies and incoming dependents (direct and transitive impact).
- Switch seamlessly between the **Asset**, **Code**, and **Code-Asset** graphs.
- Inspect diagnostics, jump to source locations, and filter graphs by **Git changes** (specific commit, since a commit, or uncommitted changes).

## 6. Testing & Validation *(Ray)*

Validation combined two complementary approaches:
- **Controlled Unity Test Projects:** Custom Unity projects with known, documented asset, code, and cross-boundary relationships (e.g., `Resources.Load`, serialized fields, inheritance, calls) verified that CADEX accurately detects all expected dependencies.
- **Real-World Open-Source Unity Games:** Evaluated **20 real Unity games** from GitHub to catch edge cases, verify robustness, and refine UX features such as sorting, filtering, and graph navigation.
- **Known Limitation:** Static analysis cannot resolve purely dynamic runtime asset paths without execution.
