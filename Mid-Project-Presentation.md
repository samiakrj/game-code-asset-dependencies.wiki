# Mid-Project Presentation

**Group DP-07** | **Course:** ECSE 458N2 Capstone Design Project | **Date:** September 18, 2026  
**Faculty of Engineering, McGill University**  
**Advisors:** Prof. Lili Wei (McGill University), Prof. Nimmi Weeraddana (University of Calgary) | **Graduate Mentor:** Byron Chen

---

## Overview

This presentation summarizes the Term 1 (ECSE 458N1) foundation and Term 2 (ECSE 458N2) roadmap for **Visualizing Code-Asset Dependencies in Open-Source Video Games**.

## 1. Motivation & Problem Statement

- In production video games, non-code assets (textures, 3D models, audio, animations, scenes, prefabs) vastly outnumber source code — representing **97.2%** of dependency graph nodes (roughly 35:1) in the Ubisoft La Forge study (Sun et al., ICSE-SEIP 2024).
- Traditional static analysis tools only inspect source code (~2.8% of the project), leaving cross-boundary code–asset dependencies invisible.
- Cross-boundary changes carry significantly higher engineering risk than code-only changes:
  - **51%** build failure rate (vs. 41% code-only)
  - **67%** defect introduction rate (vs. 37% code-only)
  - **120,368 files** median blast radius (vs. 0 for code-only)
- Moving or renaming an asset referenced by code escapes compiler checks and causes silent runtime breakage.

## 2. Three-Stage Pipeline & Architecture

Adapted from the Multidisciplinary Dependency Graph (MDG) concept into a loosely coupled two-stage architecture:

1. **Stage 1 — Engine Extraction (Unity-specific)**
   - **Unity Asset Extractor:** Queries Unity's `AssetDatabase` to capture serialized non-code asset dependencies using persistent GUIDs.
   - **Code Parser (Term 2):** Analyzes C# source code to capture code-to-code and dynamic code-to-asset references.
   - Outputs a standardized, engine-agnostic **JSON manifest** schema.
2. **Stage 2 — Standalone Processing & Visualization (Engine-agnostic)**
   - **C# Graph Engine:** Builds directed dependency graphs with dual adjacency lists for forward dependencies, reverse impact analysis, and cycle detection.
   - **GraphViewer UI:** Interactive desktop visualization of asset dependency neighborhoods.

## 3. Term 1 Progress & Validation

- Surveyed open-source game repositories across GitHub and itch.io, justifying the initial focus on **Unity** (57% of collected games).
- Completed the **Asset-to-Asset** dependency extractor, JSON schema, C# Graph Engine, and initial GraphViewer prototype.
- Validated extraction accuracy against manually inspected Unity projects.

## 4. Term 2 Roadmap (ECSE 458N2)

- Build the Roslyn-based **C# Code-to-Code** dependency extractor.
- Merge Asset and Code graphs into a unified **Code-Asset Dependency Graph** (linking serialized fields, `Resources.Load`, `SceneManager`, and `Addressables`).
- Upgrade the desktop visualization platform and validate on both controlled test projects and real open-source Unity games.
