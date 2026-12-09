# CADEX — Visualizing Code-Asset Dependencies in Video Games

**Capstone Design Project (ECSE 458N1 / ECSE 458N2) | McGill University | 2026**  
**Advisors:** Prof. Lili Wei (McGill University), Prof. Nimmi Weeraddana (University of Calgary) | **Graduate Mentor:** Byron Chen  
**Team (Group DP-07):** Samia, Youssef, Alexander, Ray, Bora, Maëlle

---

## Project Overview

Video games rely heavily on non-code assets (textures, 3D models, audio, animations, prefabs, scenes) alongside source code, yet most static analysis tools only inspect source code. **CADEX** is a free, open-source desktop application and analysis pipeline for **Unity** projects that extracts and visualizes:

1. **Asset-to-Asset Graph** — serialized asset relationships extracted via Unity's `AssetDatabase` and persistent GUIDs.
2. **Code-to-Code Graph** — C# type and call relationships extracted via Unity's compilation manifest and **Microsoft Roslyn**.
3. **Unified Code-Asset Graph** — cross-boundary links connecting C# code to Unity assets (serialized fields, `Resources`, `SceneManager`, `Addressables`).

Powered by an incremental local **Analysis API**, a reusable C# **GraphEngine**, and a cross-platform **Avalonia** desktop interface (with Git-diff filtering and impact analysis), CADEX helps developers understand change blast radius and spot unused assets safely.

---

## Documentation & Deliverables

### Major Reports

| Document | Term | Date | Link |
|---|---|---|---|
| **Mid-Project Report** | ECSE 458N1 (Winter 2026) | April 17, 2026 | [[View Report\|Mid-Project-Report]] |
| **Final Report** | ECSE 458N2 (Fall 2026) | December 2026 | [[View Report\|Final-Report]] |

### Progress Reports

| Report | Term | Date | Link |
|---|---|---|---|
| Progress Report 1 | Winter 2026 | February 6, 2026 | [[View\|Progress-Report-1]] |
| Progress Report 2 | Winter 2026 | February 26, 2026 | [[View\|Progress-Report-2]] |
| Progress Report 3 | Winter 2026 | March 26, 2026 | [[View\|Progress-Report-3]] |
| Progress Report 4 | Fall 2026 | October 8, 2026 | [[View\|Progress-Report-4]] |
| Progress Report 5 | Fall 2026 | October 29, 2026 | [[View\|Progress-Report-5]] |
| Progress Report 6 | Fall 2026 | November 26, 2026 | [[View\|Progress-Report-6]] |

### Presentations

See the **[[Presentations]]** index for full details on all capstone presentations and advisor meeting slide decks:

| Presentation | Date | Link |
|---|---|---|
| **Mid-Project Presentation** | September 18, 2026 | [[View Summary\|Mid-Project-Presentation]] |
| **Poster Presentation (CADEX)** | December 4, 2026 | [[View Summary\|Poster-Presentation]] |
| **Advisor Meeting Slides (Meetings 1–7)** | Mar – Nov 2026 | [[All Slides\|Presentations]] |

### Meeting Minutes

| Date | Type | Link |
|---|---|---|
| February 17, 2026 | Advisors + Team | [[View\|Meeting-2026-02-17]] |
| March 10, 2026 | Advisors + Team | [[View\|Meeting-2026-03-10]] |
| March 24, 2026 | Advisors + Team | [[View\|Meeting-2026-03-24]] |

### Research & External Resources

| Resource | Link |
|---|---|
| Reference Paper (Sun et al., ICSE-SEIP 2024) | [ACM Digital Library](https://dl.acm.org/doi/10.1145/3639477.3639726) |
| Game Research Database (Google Sheets) | [View Spreadsheet](https://docs.google.com/spreadsheets/d/1uDJe7bV9aU-6j_LZWZlii9sd-A37Jt7QXnyLJcq4Rho/edit?gid=156070602#gid=156070602) |
| Reference Paper Summary | [MDG Paper Summary (Google Doc)](https://docs.google.com/document/d/1jBTkzgAtKn9syiWZhtb-4-ObwPlxND1BPyWDqGgLLTY/edit?usp=sharing) |

---

## Team Roles (Group DP-07)

| Member | Role |
|---|---|
| Samia | Project Manager |
| Youssef | Research & Benchmark Lead |
| Alexander | Software Analysis Lead |
| Ray | Front-end / Backend Lead |
| Bora | Dataset & Asset Curation Lead |
| Maëlle | Documentation & Testing Lead |
