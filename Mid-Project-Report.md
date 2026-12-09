# Visualizing Code-Asset Dependencies in Video Games: Mid-Project Report

**Group DP-07** | **Course:** ECSE 458N1 Capstone Design Project (Winter 2026) | **Date:** April 17, 2026  
**Faculty of Engineering, McGill University**  
**Advisors:** Prof. Lili Wei (McGill University), Prof. Nimmi Weeraddana (University of Calgary)

---
## I.  ABSTRACT
**Abstract-** Modern video games are multidisciplinary software systems in which non-code assets such as textures, audio, animations, prefabs, and scenes routinely outnumber source-code files by one to two orders of magnitude, yet traditional software analysis tools remain almost exclusively code-focused. Prior work on AAA titles has shown that cross-boundary changes, modifications that span the code/asset frontier, carry substantially elevated build-failure and defect rates, but equivalent tooling for open-source game projects does not yet exist. This capstone adapts the Multidisciplinary Dependency Graph (MDG) concept for open-source video games, beginning with Unity and targeting Unreal Engine and Godot in future work. During this semester, the team curated a dataset of approximately 130 open-source Unity repositories, developed a Unity Editor extraction tool built on the AssetDatabase API that serializes per-asset GUID dependencies to an engine-agnostic JSON format, and implemented a standalone C# graph engine supporting forward, reverse, transitive, impact-set, and cycle-detection queries through a GUID-keyed adjacency list. A prototype Windows Forms visualizer built on the Microsoft Automatic Graph Layout library was used to validate the engine interactively. The extraction pipeline was tested on 50 candidate repositories with a 70% end-to-end success rate, and manual spot-checks against Unity's Inspector confirmed high agreement for serialized references while flagging dynamic runtime references as the main outstanding gap. This semester's work completes Phase 1 (Non-Code Graph Construction) of the reference methodology and establishes the foundation for code-to-asset graph merging and multi-engine support in the second semester.

## II.  ACKNOWLEDGEMENTS
The authors would like to sincerely thank Prof. Lili Wei and Prof. Nimmi Weeraddana for their guidance, support, and insightful feedback throughout the progress of this project. The authors also extend their gratitude to Mr. Byron Chen for his valuable assistance and advice.

## III.  LIST OF ABBREVIATIONS
**API** - Application Programming Interface

**BFS** - Breadth-First Search

**CGC** - Code Graph Construction

**DFS** - Depth-First Search

**GUID** - Globally Unique Identifier

**JSON** - JavaScript Object Notation

**MDG** - Multidisciplinary Dependency Graph

**MGC** - Merged Graph Construction

**MSAGL** - Microsoft Automatic Graph Layout

**NCGC** - Non-Code Graph Construction

**UI** – User Interface

## IV.  INTRODUCTION
Video games are a particular kind of software because they depend on much more than source code. Alongside scripts and game logic, they also include a wide variety of assets, such as textures, audio files, animations, 3D models, and scenes. These assets are not simply added after the code is written: they are part of how the game functions, and they are often directly connected to gameplay systems, visual feedback, and engine behavior. Even though these interactions are central to how games are built, they remain harder to inspect and analyze than traditional code-level relationships.

This project was motivated by the need to better understand how code and assets depend on one another in real game development contexts. These dependencies can have a direct impact on project organization, maintenance, scalability, and even stability, especially when projects grow larger and asset management becomes more complex. In many cases, it is not easy to trace where an asset is referenced, how it is used by scripts, or how a change in file structure may affect the rest of the project. As a result, developers may face broken references, inefficient resource management, or difficulties when trying to extend and reorganize a game.

To address this, the project focuses on developing ways to identify and represent code-asset dependencies in open-source video games. During this semester, a broader dataset of games built with different engines was collected, and Unity projects were selected for closer analysis. Unity was chosen as a practical starting point because of its wide adoption and its relatively standardized way of linking code and assets; the intent is to extend the approach to Unreal Engine and Godot in subsequent phases of the project.

Different approaches were then explored to extract these dependencies. One method scans project scripts and metadata files to detect literal associations between code and assets, while another uses built-in Unity functionality to recover dependencies and asset types more directly. These approaches are being compared in terms of accuracy and usefulness in order to determine which one provides the strongest basis for the final system.

At its current stage, the project has produced a starter-version tool that extracts dependencies between game asset files, together with a first interactive platform for visualizing them. While still limited in scope, this early iteration serves as a foundation for a broader, engine-agnostic system. The eventual goal is to extend support beyond Unity to engines such as Unreal Engine and Godot, allowing developers across different ecosystems to better understand the structure of their projects and manage their assets more efficiently.

## V.  BACKGROUND
### A.  Unity's Asset System
Game engines such as Unity, Unreal Engine, and Godot all provide their own ways of organizing assets and managing how those assets connect to game logic. In Unity, this system is especially structured. Most project content is organized under a central Assets/ folder, which usually contains subfolders such as Scripts, Prefabs, Scenes, Sprites, Audio, Animations, Materials, Models, and Resources, alongside folders like Packages/ and ProjectSettings/. This layout helps separate the different types of files that make up a game while keeping them in a predictable project structure.

A central part of Unity's asset system is the use of .meta files. Each asset is automatically assigned a globally unique identifier (GUID), and references between assets often resolve through these GUIDs rather than through file names alone. This makes the system more robust, since references can remain valid even when an asset is renamed or moved inside the project. Unity's AssetDatabase API uses these serialized references to retrieve asset metadata and expose dependency information in editor-based workflows [1].

In practice, scripts can reference assets in several different ways. One common case is through serialized fields, such as inspector-assigned references created with attributes like [SerializeField]. These references are usually stored in scene or prefab YAML files through GUID-based links, which makes them relatively easy to recover through static analysis. Scripts may also reference assets through runtime loading, for example with Resources.Load(), where the connection is made through a string path written directly in code. These cases are often less explicit and can be more difficult to trace reliably. More recent systems such as Addressables add another layer, since they load assets asynchronously through keys and a managed catalog rather than through direct serialized references. As a result, not all dependencies appear in equally visible or equally structured forms [1].

Prefabs and scenes play an important role in tying these relationships together. Prefabs combine scripts and assets into reusable objects, while scenes define complete game environments containing objects, systems, and their associated references. Because of this, a large share of meaningful dependencies is found not only in source code but also in prefab and scene files themselves. In Unity, many of these files are stored in YAML format, which makes them more accessible for parsing and dependency inspection [2]. At the same time, dependencies created dynamically at runtime remain harder to capture, which means static analysis alone is not always sufficient [1].

To study these relationships more clearly, it helps to group Unity assets into broad categories based on the role they play in the project. Scripts refer to C# files, often based on MonoBehaviour, that define gameplay logic and connect to other assets through serialized references or runtime loading. Prefabs are reusable game objects that package components, values, and child objects into a blueprint-like structure that can be instantiated multiple times. Scenes act as containers for levels or environments and store the objects, systems, and references that define a playable part of the game.

Other asset categories support the visual and interactive side of the project. Sprites are 2D visual assets, while audio files provide music and sound effects. Animations define how objects change over time, including movement, rotation, or scaling. Materials, textures, and shaders determine how objects are rendered and how surfaces appear in the game world. Models represent 3D geometry, and resource folders often contain assets intended for runtime loading. Since these asset types are referenced and used in different ways, distinguishing between them is important when analyzing code-asset dependencies across a project [3].

This classification is the one we use throughout the project. It gives a clearer way to organize the different kinds of dependencies we encounter and helps explain why some links are easier to recover than others. More broadly, it also reflects how Unity projects are actually built: not as code alone, but as systems in which scripts, assets, prefabs, and scenes all work together. Analogous structures exist in Unreal Engine and Godot, and adapting the extraction logic to those engines is part of the project's longer-term plan.

### B.  Related Work
Several existing tools and research efforts address portions of the dependency-analysis problem that this project targets, though none of them combine the three elements the team considers essential: cross-boundary (code-and-asset) coverage, an interactive visualization layer, and engine-agnostic portability. The most directly relevant prior art falls into three broad categories.

***Unity-specific asset analyzers.*** Commercial and open-source tools exist inside the Unity ecosystem, but they are almost exclusively focused on finding unused or duplicated assets rather than on modelling and exploring the dependency graph itself. *Asset Hunter PRO* [5] is a Unity Asset Store plugin that reports unreferenced assets, build-size contributions, and duplicates, and in more recent versions includes a limited dependency-graph view. *Unity Dependencies Hunter* [6] is an open-source single-file editor script that walks the AssetDatabase, builds an in-memory reference map, and flags assets with no incoming references. Both tools operate only within a live Unity project, surface results inside editor windows rather than as a queryable graph, and make no attempt to capture code-to-asset relationships. Neither is engine-portable.

***General-purpose software dependency tools.*** Outside the game domain, dependency analysis for traditional software is a mature field. Tools such as NDepend for .NET, JArchitect for Java, and the Dependency Diagram feature in Visual Studio [7] extract code-to-code dependency graphs at namespace, class, and method granularity and support rich query and visualization interfaces. GraphViz and Mermaid are widely used for rendering predefined edge lists, while JavaScript libraries such as D3.js and Cytoscape.js provide interactive layouts for custom graph front-ends. All of these operate purely on source code and are blind to the non-code artifacts that dominate a game project; applying them directly to a Unity repository would reproduce precisely the 2.8%-of-the-picture problem identified by the MDG paper [4].

***Academic work on dependency visualization.*** In the research literature, software dependency graphs have been studied extensively for program comprehension, refactoring support, and architecture recovery. Recent work has explored embedding-based techniques for identifying “bad” dependencies in large codebases and for navigating file-level graphs at multiple levels of abstraction [8]. However, the overwhelming majority of this work targets general-purpose software, and the specific challenge of multidisciplinary (code \+ asset) dependency analysis for video games remained essentially unaddressed until Sun et al.'s MDG paper [4], which this project takes as its primary reference. The MDG paper itself was conducted on a single proprietary AAA title (built on Ubisoft's Snowdrop engine) and explicitly identifies interactive visualization and generalization to other engines as open directions, precisely the gap this capstone aims to fill.

## VI.  REQUIREMENTS AND PROBLEM
### A.  Problem Statement
Modern video games are complex, multidisciplinary software systems that combine traditional source code with a vast array of non-code assets. Because most existing analysis workflows are centered on code, this leaves a significant blind spot in project analysis. According to the Multidisciplinary Dependency Graph (MDG) study by Sun et al. [4], non-code assets account for approximately 97.2% of the nodes in a production game's dependency graph. Consequently, conventional code-only analysis tools miss nearly the entire structural reality of a game project.

This lack of visibility becomes especially problematic when modifications cross the code-asset boundary, such as code changes that affect asset behavior or asset modifications that break code expectations. The MDG study demonstrated that these cross-boundary changes carry significantly higher build failure and defect introduction rates compared to isolated changes [4]. Despite this heightened risk, developers of open-source game projects currently lack dedicated tooling to understand how their source code references and depends on non-code assets, making project maintenance, refactoring, and scaling inherently fragile and error-prone.

### B.  Project Requirements
To address this tooling gap, the project must fulfill a comprehensive set of functional and structural requirements spanning data collection, data extraction, graph modeling, and visualization:

* **Dataset Construction:** The team must build a diverse dataset of open-source video games. This dataset must encompass a wide variety of project scales and structures in order to effectively identify common asset-code dependency patterns across real-world projects.

* **Extraction Pipeline:** An automated pipeline must be developed to scan game projects (starting with Unity, with future expansion to Unreal Engine and Godot) to identify all asset-to-asset and code-to-asset dependencies. Crucially, the extraction tool must produce a structured, engine-agnostic output format (JSON). This ensures that the downstream graph engine remains entirely decoupled from the specific APIs of any single game engine.

* **Graph Construction and Querying:** The system must construct a robust, directed dependency graph from the extracted data. This graph must support both forward queries (identifying all dependencies required by a specific asset) and reverse queries (identifying the "impact set," or all assets that would break if a specific asset is modified). Furthermore, the graph engine must be designed to handle the complex three-tier GUID resolution challenge inherent to game engines, differentiating between project-specific assets, cached package assets (which require the engine to have been opened), and built-in engine modules.

* **Phased Implementation:** To ensure structural clarity, Phase 1 of the project (Non-Code Graph Construction, NCGC) must explicitly exclude C# scripts from the asset graph. Code Graph Construction (CGC) and the subsequent Merged Graph Construction (MGC) are required phases planned for the project's second semester.

* **Interactive Visualization:** The system must provide an interactive visualization platform rather than a simple data dump. This interface must make the dependency graph easily explorable and understandable for developers trying to assess cross-boundary impacts.

* **Transparency of Limitations:** Finally, the tool must transparently capture and document its own technical limitations. For instance, the system must acknowledge that API-based extraction (such as Unity's AssetDatabase.GetDependencies()) natively captures serialized inspector references but inherently misses dynamic, runtime loading mechanisms (e.g., Resources.Load or string-based pathing).

## VII.  DESIGN AND RESULTS
This section describes the design work completed during the first semester of the project, covering the decisions made, the results obtained, and an assessment of the tools and their integration.

### A.  System Architecture Overview
This project adapts the Multidisciplinary Dependency Graph (MDG) concept introduced by Sun et al. (ICSE-SEIP '24) for open-source video games, with Unity selected as the initial target engine and support for additional engines planned as future work. The MDG paper, produced in collaboration with Ubisoft La Forge, demonstrated that non-code assets constitute 97.2% of nodes in a production game dependency graph, and that changes crossing the code/asset boundary carry significantly elevated risk (51% build failure rate, 67% defect introduction rate) [4]. Our project's goal is to construct an equivalent graph for open-source game projects (beginning with Unity, with Unreal Engine and Godot targeted for subsequent expansion) and to provide an interactive visualization for exploring it, an area explicitly identified as future work by the original authors.

The system designed this semester is a two-stage pipeline: (1) an engine-side scan tool that extracts asset dependency data from within the target engine and serializes it as JSON, and (2) an offline graph engine (written in C#) that ingests that JSON, constructs an in-memory directed graph, and exposes traversal and analysis operations. During this first semester, the engine-side scan tool was implemented specifically as a Unity Editor window; equivalent implementations for Unreal and Godot are planned for the second semester. A lightweight Windows Forms visualizer was additionally developed to verify the graph engine's output interactively. The separation of the extraction and graph stages was a deliberate architectural decision: the Unity Editor API requires asset queries to run inside the Unity process, while the graph layer benefits from being standalone, testable, and engine-agnostic.

The overall architecture of the two-stage pipeline (Extraction → JSON → Graph Engine → Visualization) is illustrated in Fig. A.1 of the Appendix.

**TABLE I.**  *Pipeline stages and their associated components.*

| Stage | Component | Technology |
| :---- | :---- | :---- |
| 1. Extraction | ScanDependenciesMenu (Unity Editor window) | C# / Unity Editor API (AssetDatabase) |
| 2. Serialization | AssetInfo / AssetInfoList JSON model | JsonUtility (Unity), plain .json file |
| 3. Graph Construction | GraphEngine \+ Graph \+ CycleDetector | C# (.NET), System.Text.Json |
| 4. Visualization | GraphViewer (Form1 \+ GraphCanvas) | C# WinForms \+ Microsoft MSAGL (GDI) |

### B.  Design Decisions
### *1\) Scoping to Unity as a Starting Point*

An early and significant decision was to begin the extraction pipeline with Unity projects only, rather than attempting to support multiple engines simultaneously. The initial dataset contained games built on multiple engines (Unity, Unreal, Godot, and engine-less projects). Unity represented the largest single-engine subset of the collected repositories, making it the most data-rich starting point. Additionally, Unity enforces a standardized, well-documented asset referencing system based on GUIDs stored in .meta files and exposed through the AssetDatabase API.

Extending the pipeline to Unreal Engine or Godot will require writing equivalent extraction tools for those engines, but the graph construction, traversal, and visualization components will require no modification. This expansion to other engines is planned as future work in the second semester.

The filtering criteria applied to select Unity games from the initial dataset were:

* **Engine:** Unity only.

* **Last GitHub commit:** 2024 or later (to ensure active, maintained projects).

* **Minimum GitHub stars:** 100 (as a proxy for code quality and project maturity).

### *2\) Identifier Strategy: GUIDs over File Paths*

When designing the AssetInfo data model, the team had to choose between representing dependencies by file path or by Unity GUID. File paths are human-readable but fragile: they change when a developer reorganizes a project. Unity's AssetDatabase assigns a stable GUID to every asset at import time, persisted in the corresponding .meta file. The team therefore chose GUIDs as the primary identifier for both nodes and edges in the dependency graph. File paths are retained as supplementary metadata for display and filtering purposes, but all structural relationships are expressed as GUID references.

This decision is reflected in both the scan script (AssetInfo._guid, AssetInfo._dependencies[]) and the graph engine (GraphNode.Id, AddEdge(fromId, toId)), ensuring that the two components share a consistent identity model across the JSON boundary.

### *3\) Phase 1 Focus: Non-Code Assets Only (NCGC)*

This semester's implementation corresponds to the first of three construction phases described in the Multidisciplinary Dependency Graph (MDG) paper by Sun et al. (ICSE-SEIP '24), specifically the Non-Code Graph Construction (NCGC) phase. The goal of this phase is to build a graph of non-source-code assets and the dependency relationships between them, textures, audio clips, prefabs, scenes, materials, animations, and so on, without yet incorporating code-to-asset or code-to-code edges.

Accordingly, C# script files (.cs) are explicitly excluded from the graph at two points in the pipeline: during the initial asset enumeration in GetTotalAssets, and again when resolving per-asset dependency lists in ScanAssets. The AssetDatabase.GetDependencies() call would otherwise include script files in the dependency closure, which would inflate the graph with code nodes and conflate the two distinct phases of the MDG construction. Keeping this phase strictly to non-code artifacts produces a cleaner, more interpretable initial graph and aligns with the structure of the reference methodology.

The remaining two phases from the reference methodology are planned for the second semester. Together they will produce the full MDG as described in the paper, enabling the cross-boundary impact analysis that is the central research contribution of the reference work.

### *4\) Separation of Scan and Save Operations*

The Unity Editor scan window was designed with an explicit three-step user workflow: (1) *Get Total Assets*, (2) *Start Scan*, and (3) *Save Scan*. This was a deliberate UX decision to allow incremental validation. The operator can first confirm the total asset count before committing to a full scan, and can choose not to save if the output appears incorrect. Progress is displayed via an EditorGUI.ProgressBar.

### *5\) Graph Representation: Adjacency List via Dictionary*

The Graph class uses an adjacency list data structure, implemented as a Dictionary\<string, GraphNode\> keyed by GUID. An adjacency list was chosen over an adjacency matrix because the dependency graph is sparse, and because it allows O(1) node lookup by GUID while keeping memory proportional to the number of actual edges rather than the square of the number of nodes.

Each GraphNode maintains two explicit adjacency lists: Dependencies and Dependents. Maintaining both directions explicitly allows neighbour lookups in either direction without a full graph scan, which is important for the planned interactive visualization where a user may hover over a node and immediately see its direct dependencies or dependents.

As the pipeline is extended to support Unreal Engine and Godot in future work, the same adjacency list structure will be reused without modification. The graph layer is entirely decoupled from the extraction source: it only requires a valid JSON file conforming to the AssetListDto schema, regardless of which engine produced it.

### C.  Results Obtained
### *1\) Dataset Construction*

Each team member collected approximately 20–30 open-source Unity games from GitHub, producing a raw dataset of roughly 130 candidate repositories. The full dataset was stored in a shared Google Sheets document with the following attributes recorded per repository: game engine, primary programming language, last commit date, number of GitHub stars, and a short description. After applying the scoping filters (Unity, updated 2024 or later, 100+ stars), the team arrived at a curated subset for analysis. Each team member performed a manual analysis on at least one game in order to understand the project structure and asset referencing patterns before the automated tools were developed.

### *2\) Scan Tool Output*

The ScanDependenciesMenu tool was executed on several open-source Unity repositories. It produces a JSON file of the following structure:

{  
  "items": [  
    {  
      "_guid": "a1b2c3d4e5f6...",  
      "_name": "PlayerSprite.png",  
      "_path": "Assets/Sprites/PlayerSprite.png",  
      "_type": "UnityEngine.Texture2D",  
      "_dependencies": []  
    },  
    {  
      "_guid": "f6e5d4c3b2a1...",  
      "_name": "PlayerPrefab.prefab",  
      "_path": "Assets/Prefabs/PlayerPrefab.prefab",  
      "_type": "UnityEngine.GameObject",  
      "_dependencies": ["a1b2c3d4e5f6..."]  
    }  
  ]  
}  
The tool successfully extracted asset metadata and first-level (non-transitive) dependencies from the analyzed repositories. Assets with no dependencies (e.g., leaf textures and audio clips) correctly produce an empty dependencies array. Compound assets such as prefabs, scenes, and materials correctly list their component dependencies. The output format is compact, self-contained, and directly consumed by the GraphEngine without any intermediate transformation.

### *3\) Graph Engine Results*

The GraphEngine component was tested against the JSON files produced by the scan tool. The Build() method successfully populated the in-memory graph, and the following graph operations were validated on the test data:

* GetDependencies(id): returns direct dependencies of a node.

* GetDependents(id): returns direct reverse dependencies (which assets reference this one).

* GetTransitiveDependencies(id): BFS over the full downstream dependency closure.

* GetImpactSet(id): BFS over the full upstream set (assets that would be affected by a change to this asset).

* CycleDetector.DetectCycles(): DFS-based cycle detection across the full graph.

The ValidateGraph() method caught orphaned GUID references in one of the scanned projects. The CycleDetector returned no cycles on the scanned repositories.

### *4\) GraphViewer: AI-Assisted Verification Tool*

To verify that the GraphEngine was producing correct results, an AI-assisted development approach was used to build a lightweight Windows Forms visualizer (GraphViewer). The visualizer was developed with significant AI assistance as a rapid verification tool rather than as the final deliverable visualization platform. It loads a scan JSON file, builds the graph via the GraphEngine, and renders an interactive node-link diagram using Microsoft's Automatic Graph Layout library (MSAGL, GDI renderer).

The interface is structured as a three-panel layout: a left panel lists all assets (name and type) sorted alphabetically; the centre panel renders the graph using a Sugiyama layered layout algorithm; and a right panel displays the selected asset's metadata alongside four tabbed query results (direct dependencies, direct dependents, transitive dependencies, and impact set). Nodes are colour-coded by their relationship to the selected asset: blue for the selected node, green for direct dependencies, red for direct dependents, and grey for transitive nodes.

The GraphCanvas component builds a focused subgraph per selection, including the root node, its full transitive dependency closure, and its full impact set, rather than rendering the entire graph at once. This keeps the view comprehensible even for projects with hundreds of assets. The tool successfully confirmed that the dependency data extracted by the scan tool and modelled by the graph engine was structurally correct: the relationships visible in the MSAGL layout were consistent with what manual inspection of the Unity project files would predict. A representative screenshot of the prototype in operation is shown in Fig. A.2 of the Appendix.

The team conducted a validation exercise comparing the scan tool outputs against manual inspection of the same repositories. For a small number of assets selected across different types (textures, prefabs, audio clips, scenes), the dependency lists produced by the script were compared to the relationships observed directly in Unity's Inspector and in the raw .meta files. Results were broadly consistent; the main discrepancy observed was with dynamically loaded assets (assets referenced via string paths in Resources.Load() calls), which AssetDatabase.GetDependencies() does not capture because they are not expressed as serialized inspector references. This limitation was documented and is planned to be addressed in the next semester through supplementary static analysis of script files.

### D.  Tool Assessment and Integration
### *1\) Unity AssetDatabase API*

The primary extraction tool is Unity's built-in AssetDatabase API, accessed through a custom Editor Window (ScanDependenciesMenu). This was chosen over third-party Unity asset analysis plugins because it provides direct, authoritative access to the dependency information computed by Unity's own import pipeline, requires no additional dependencies, and integrates naturally into the Unity Editor workflow. The API is well-documented and stable across the Unity versions represented in the dataset.

The main limitation identified is that AssetDatabase.GetDependencies() operates on serialized references only. Assets referenced dynamically at runtime (via Resources.Load, Addressables, or AssetBundles) are invisible to the API. This means the current tool captures a significant but incomplete subset of the true runtime dependency graph. The suitability of the API for the project's goals is therefore high for static analysis purposes, but a complementary static code analysis pass will be needed to capture the dynamic cases.

No modifications were made to the Unity API itself. The team wrapped the API calls in a custom EditorWindow class with a progress bar and a configurable save path, adding a usability layer over the raw API.

### *2\) C# GraphEngine*

The graph construction and analysis layer was implemented from scratch in C# (.NET) rather than adopting an existing graph library. This decision was made to keep the dependency footprint minimal and to ensure full control over the data model, which must mirror the GUID-centric identity scheme of the Unity side. The implementation covers the core operations needed for the visualization (direct neighbours, transitive closure, impact set) and includes a cycle detector. The custom implementation is suitable for the scale of the project (hundreds to a few thousand nodes).

### *3\) JSON as the Integration Boundary*

The two main components (scan tool and GraphEngine) communicate through a JSON file on disk. This loose coupling was chosen deliberately: it means the scan tool and the graph engine can be developed, tested, and run independently. The JSON schema is defined by AssetInfo/AssetInfoList on the extractor side and mirrored by AssetDto/AssetListDto on the graph engine side. The same integration boundary is intended to apply to future Unreal and Godot extractors: each engine needs only to emit JSON in this schema, and no change to the graph or visualization layers is required.

This integration approach is suitable for the current scale of the project. For very large games the JSON file could become large (potentially several MB), but this is not a concern for the repositories currently in the dataset.

### *4\) GraphViewer Visualizer*

The GraphViewer was developed with significant AI assistance as a rapid verification tool to validate the graph engine's output, rather than as the final production visualization. The technology choices were made on the basis of speed of development and tight integration with the existing C# codebase, not on the basis of end-user suitability.

MSAGL's Sugiyama layered layout algorithm proved well-suited for rendering asset dependency subgraphs: it produces clear hierarchical layouts that naturally express the directed flow from dependent assets down to their dependencies. The GDI-based GViewer component provides built-in zoom and pan. The main limitation is that WinForms is a Windows-only desktop framework, which constrains the tool's accessibility. The production visualization platform for the second semester will be re-evaluated against web-based alternatives (e.g., a JavaScript graph library) to allow browser-based access.

No modifications were made to the MSAGL library itself. The team configured layout parameters (NodeSeparation, LayerSeparation, LayerDirection) and applied custom node colouring and edge width logic on top of the standard API to produce the colour-coded subgraph view.

### *5\) Future Extraction Expansion*

The current extraction pipeline covers only Unity and only non-code assets (NCGC phase). Two significant expansions are planned for future work. First, the scan tool will be extended or replicated for additional engines: Unreal Engine (which uses a different asset referencing system based on .uasset binary packages) and Godot (which uses text-based .tres/.tscn files with ext_resource references). Because the GraphEngine is engine-agnostic, these new extractors need only produce JSON in the same schema. Second, the code analysis layer (CGC phase) will be implemented: this involves parsing C# assembly definitions and namespace/class dependencies, and then merging the code graph with the asset graph at MonoBehaviour/ScriptableObject boundary nodes, replicating the MGC phase of the MDG paper and performing an equivalent integration for Unreal Engine and Godot. Together these expansions will enable the full cross-boundary impact analysis that is the central goal of the reference methodology.

### *6\) Modifications Made*

The following modifications and additions beyond off-the-shelf tool usage were implemented:

* **Custom EditorWindow (ScanDependenciesMenu):** a new Unity Editor window was written from scratch to orchestrate the scan, provide a progress bar, and allow configurable output paths.

* **Script and folder filtering:** logic was added to both the enumeration and dependency-resolution phases to exclude C# scripts and directory entries, neither of which is surfaced by the raw AssetDatabase API in a pre-filtered form.

* **GUID-based dependency resolution:** AssetDatabase.GetDependencies() returns file paths, not GUIDs. A conversion step (AssetPathToGUID) was added to translate each dependency path into a GUID before storage, aligning the extraction output with the graph engine's identity model.

* **AI-assisted GraphViewer tool:** a WinForms visualizer was developed with significant AI assistance to enable interactive verification of the graph engine output. It uses the Microsoft MSAGL layout library and implements a focused subgraph view with colour-coded node roles (selected, dependency, dependent, transitive).

* **ValidateGraph():** a post-build validation step was added to the graph construction process to detect and report orphaned GUID references, which are not flagged by the Unity API.

### E.  Validation and Testing
To assess the correctness and robustness of the extraction pipeline, the team carried out three complementary validation exercises this semester: (i) a repository-level robustness test measuring how reliably the pipeline runs end-to-end across a diverse set of open-source Unity projects; (ii) a structural inventory of the non-code asset and C# reference patterns observed across the successfully analyzed repositories; and (iii) a per-project correctness comparison between the automated asset-analysis script and a manual inspection of the same project. Full testing of the merged code-asset graph (including quantitative precision/recall figures) is planned for the second semester, once the Code Graph Construction phase is implemented.

### *1\) Repository-Level Robustness*

The extraction pipeline was run against 50 candidate open-source Unity repositories drawn from the curated dataset. A run was counted as successful when the pipeline cloned the repository, located the Unity project root, and produced a well-formed scan JSON file without errors.

**TABLE III.**  *Repository-level robustness of the extraction pipeline (n \= 50).*

| Outcome | Count | % of total |
| :---- | :---- | :---- |
| Successful analyses | 35 | 70.0 % |
| Failed analyses / clone | 15 | 30.0 % |
|      - Nested Unity project (Assets/ not at root) | 10 | 66.7 % of failures |
|      - Clone failed (network / repo unavailable) | 4 | 26.7 % of failures |
|      - Encoding failure | 1 | 6.7 % of failures |

The dominant failure mode (two-thirds of all failures) was the pipeline's current assumption that the Unity Assets/ folder sits at the repository root. Repositories that nest the Unity project in a subdirectory are rejected outright. This is a known limitation of the current heuristic rather than a fundamental issue, and is one of the concrete hardening tasks scheduled for the beginning of next semester. Clone failures (four repositories) were external to the pipeline (transient network errors and one deleted repository) and the single encoding failure was traced to a file containing non-UTF-8 bytes in an asset path; a targeted fix is planned. Within this constraint, a 70% end-to-end success rate on unmodified third-party repositories is a reasonable baseline for a first-semester prototype.

### *2\) Asset Inventory Across Scanned Repositories*

For the repositories that did analyze successfully, the extraction tool recorded an inventory of files by asset category. Table IV summarizes a representative cross-section of the dataset, chosen to span the full range of project scales encountered (from sub-100-file micro-projects such as unity-tetris and unity-flappy-bird through mid-scale demos like boss-room and darklings up to large projects such as antura and daggerfall-unity). These numbers confirm that the dataset is deliberately diverse: it is not a collection of similar projects, which is useful both for stress-testing the pipeline and for observing how code-to-asset ratios vary across project scales.

**TABLE IV.**  *File-level asset inventory across a representative subset of scanned repositories.*

| Project | Total | C# | Prefabs | Images | Audio | Materials | Scenes |
| :---- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| daggerfall-unity | 3,889 | 945 | 43 | 68 | - | 21 | 3 |
| boss-room | 2,533 | 204 | 328 | 231 | 68 | 130 | 8 |
| antura | 89,587 | 1,376 | 2,755 | 1,320 | 31,598 | 1,062 | 82 |
| darklings | 5,187 | 443 | 605 | 387 | 149 | 127 | 15 |
| unity-metroidvania | 1,361 | 135 | 56 | 125 | 2 | 8 | 5 |
| undercooked | 1,101 | 135 | 68 | 60 | 32 | 58 | 37 |
| solitaire | 2,306 | 884 | 7 | 72 | 7 | 2 | 3 |
| unity-flappy-bird | 44 | 5 | 1 | 9 | 0 | 2 | 1 |

The inventory spans nearly four orders of magnitude in total file count (from 44 to 89,587), which is exactly the kind of heterogeneity that exposes scalability issues. It also clearly illustrates the motivation for the project: in several of these repositories (e.g., boss-room, darklings, antura), non-code assets outnumber C# files by well over an order of magnitude, consistent, at open-source scale, with the 97.2% figure reported for AAA titles in the reference MDG study [4].

### *3\) Code Reference Pattern Analysis*

A separate scan was run over the C# scripts in the successfully analyzed repositories to measure how often each mechanism of code-to-asset reference occurs in practice. This is a key input for designing the upcoming Code Graph Construction (CGC) phase, because it tells the team which reference mechanisms the CGC parser will need to support in order to cover the bulk of real-world usage.

**TABLE V.**  *Distribution of code-to-asset reference mechanisms observed across the scanned C# scripts. Percentages are normalized over the three mechanism categories shown.*

| Reference mechanism | Occurrences | Share |
| :---- | :---- | :---- |
| Inspector-bound fields ([SerializeField] / public) | 1,143 | 71.1 % |
| Resources.Load / runtime string-path loading | 338 | 21.0 % |
| Instantiate / prefab instantiation | 127 | 7.9 % |
| **Total classified references** | **1,608** | **100.0 %** |

Two results matter for the roadmap. First, inspector-bound fields dominate by a wide margin (71.1%), which validates the decision to centre the Phase 1 extractor on the AssetDatabase API, this mechanism is captured natively. Second, runtime string-path loading (Resources.Load and related calls) accounts for a non-trivial 21%, which is precisely the class of reference the AssetDatabase API does not see. Covering this share is therefore the single highest-value feature for the CGC phase next semester, and will require a syntactic/static pass over the C# source rather than an API call.

### *4\) Automated vs. Manual Comparison*

Finally, a per-project spot-check was conducted on a single repository by running the asset-analysis script and then independently repeating the same measurements by hand. Table VI summarises the outcome across eight categories covering both asset-level and code-level measurements.

**TABLE VI.**  *Automated script output vs. manual inspection on a single repository.*

| Measurement | Script | Manual | Match |
| :---- | :---- | :---- | :---- |
| Unity version detected | 6000.2.12f1 | 6000.2.12f1 | Correct |
| Total files counted | 391 | 391 | Correct |
| Summary by category | Same | Same | Correct |
| Special folders (Resources, StreamingAssets) | Not found | Not found | Correct |
| C# scripts scanned | 109 | 109 | Correct |
| Inspector-bound asset fields | Same | Same | Correct |
| SerializeField fields | 12 | 11 | Small discrepancy |
| Public asset fields | 1 | 1 | Correct |
| Component lookups | 3 | 3 | Correct |

Eight of the nine measured categories matched exactly; the single outlier is the SerializeField count (12 automated vs. 11 manual). Inspection of the single off-by-one case traced it to a field declared with both the [SerializeField] attribute and a public access modifier, which the automated script counts once under SerializeField and the manual reviewer classified instead under public asset fields. This is a classification edge case rather than a structural error, and the underlying reference is captured correctly in both counts.

### *5\) Cross-Tool Consistency Check*

A separate consistency check compared the filesystem-level asset-analysis script against the Unity-API-driven scan tool on the same repository. The two tools operate on different data sources (raw filesystem traversal vs. AssetDatabase queries) and therefore provide independent measurements of the same project. Key observations:

* Shared imported-asset counts align for the majority of extensions. After the Unity project was opened and its import cache refreshed, the Daggerfall test case matched on 28 of 30 shared extensions.

* Opening the project in the Unity Editor triggered the import pipeline to generate missing Addressables-side files and .meta entries, which were not present in a freshly cloned repository. This is an important workflow note: the scan tool requires the Unity project to have been opened at least once.

* Both outputs reflect the same core asset families, textures, prefabs, shaders, scenes, fonts, and text/data resources, giving mutual confidence in the categorisation.

* The two mismatches at Daggerfall are .csv (10 script vs. 11 manual) and .json (5 vs. 10). Both fall outside Unity's normal GUID import scope: the affected files sit in .Schemas/ and one isolated CSV case, which Unity does not register in AssetDatabase and which therefore legitimately appears only in the filesystem-level view.

* The asset-analysis script additionally reports .meta, .cs, and extension-less files, whereas the scan tool omits files that Unity does not import into the AssetDatabase. This is a feature rather than a defect: the scan tool intentionally provides the GUID directly, which is the identifier used downstream by the graph engine.

These differences are expected given the different data sources, and the observed agreement on the core asset categories confirms that the scan tool's view of the project is consistent with what the filesystem independently reports. Any future discrepancies surfaced by this cross-check will feed directly into the Phase 2 extraction work.

## VIII.  PLANS FOR NEXT SEMESTER
By the end of this semester, the team will already have a solid base from which to continue the project. There is now an initial extraction script, some early validation, a larger dataset of analyzed Unity games, and a first visualization pipeline. Consequently, next semester will not be about starting from zero, but about making the current pipeline more stable, more reliable, and easier to use, while broadening its scope in several key directions.

The first priority will be to strengthen the extraction script. Even if it already works on many Unity repositories, the recent dataset expansion showed that there are still several weak points, especially when projects have less standard structures or when references are more dynamic and harder to trace. One of the first tasks next semester will therefore be to review the current outputs carefully, fix the cases that still break the pipeline, and improve the script where the results are incomplete or inconsistent.

A major extension will also be to move beyond the current asset-to-asset dependency extraction for the visualization. The extraction side currently captures relationships between non-code assets, but the project goal is broader than that. Next semester, the tool should therefore be extended so that it can also analyze code-to-asset dependencies more directly, aligning with the Code Graph Construction (CGC) and Merged Graph Construction (MGC) phases of the reference MDG methodology.

Another important step will be to make the extraction approach less Unity-specific. Unity was the natural starting point because it is the largest and most standardized part of the dataset, but the longer-term goal is for the extraction tool to also work on Godot and Unreal projects. This means that, beyond strengthening the current Unity pipeline, next semester should also include work on how equivalent dependency information can be extracted from those engines in a compatible format.

At the same time, the team will need to make the dataset easier to interpret. Running the script on many games is useful, but that alone is not enough if the outputs stay difficult to compare. Part of the work next semester will therefore be to clean and organize the results more clearly, identify unusual cases, and make sure the repositories selected actually reflect different kinds of Unity projects rather than repeating the same patterns.

The visualization side will also need to be pushed further. There is now a first working visualization pipeline, but it still needs to become more useful as an actual tool. In particular, the team will need to decide what level of detail should be shown, how to keep larger graphs readable, and how to make the output easier to explore without making it too crowded. This will probably require a few iterations, since a representation that works for a small project may not work the same way for a larger one. Web-based rendering alternatives will be considered in addition to the current WinForms prototype, in order to make the tool accessible beyond a single platform.

Another task for next semester will be to clarify the taxonomy used in the analysis. As more repositories are processed, the team should arrive at a clearer idea of which asset categories and dependency styles matter most in practice. This should help both with improving the script and with explaining the results more clearly in the final report.

To make the roadmap above concrete, Table VII breaks the semester into seven milestones, each with an explicit decision point and a fallback plan if the primary track encounters blockers. The sequencing is intentional: the earliest milestones consolidate what already exists (so the rest of the semester can build on a stable base), the middle milestones add the two missing MDG phases (CGC and MGC), and the later milestones push the tool outward to additional engines and to a more accessible visualization front-end. Exit criteria are defined in terms of observable outcomes rather than effort, so that slippage in one track triggers a known fallback rather than a cascade of delays elsewhere.

**TABLE VII.**  *Milestone plan for the second semester, with decision points and fallback strategies.*

| Weeks | Milestone | Exit criterion / decision point | Fallback |
| :---- | :---- | :---- | :---- |
| 1–2 | Harden the Unity extraction pipeline (fix nested-project detection, encoding, and dynamic-reference edge cases). | End-to-end success rate ≥ 90 % on the 50-repository benchmark (up from 70 % this semester). | If hardening plateaus below 90 %, freeze the extractor and narrow the benchmark to a curated subset; document the unsupported project shapes. |
| 3–5 | Code Graph Construction (CGC) prototype: parse .asmdef files, C# using/namespace graph, and string-path loads (Resources.Load). | CGC prototype produces a code-only graph on ≥ 3 reference repositories and captures ≥ 80 % of Resources.Load references observed in Table V. | If full namespace/class parsing proves too costly, fall back to syntactic class-name matching (the approach used in the reference MDG work). |
| 6–7 | Merged Graph Construction (MGC): connect CGC and NCGC graphs via MonoBehaviour / ScriptableObject boundary nodes. | At least one end-to-end cross-boundary query (e.g., “which prefabs break if this script is removed”) returns the expected result on a hand-verified case. | If full merge is not reachable, expose the two graphs side-by-side in the visualizer and tag boundary nodes manually. |
| 8–9 | Begin a second-engine extractor (Unreal or Godot) that emits JSON conforming to the existing AssetListDto schema. | Second-engine extractor produces a valid scan JSON that the unmodified GraphEngine can load for ≥ 1 sample project. | If both engines prove infeasible in the time window, deliver one engine only and document the schema contract as a porting guide. |
| 10–11 | Upgrade the visualization layer: evaluate a web-based front-end (D3.js / Cytoscape.js) against the WinForms prototype; add filtering, search, and subgraph pinning. | New front-end renders a merged graph of ≥ 500 nodes with usable interactivity on a reference machine. | Retain and polish the WinForms prototype; add filtering/search there as a minimum-viable fallback. |
| 12–13 | End-to-end system test across all supported engines; write the final report and prepare the capstone deliverables. | All three MDG phases operational on at least one Unity repository and the full testing plan executed. | If any phase is incomplete, document the gap honestly, present partial results, and prioritise reproducibility of what does work. |

Because the development process remains iterative and depends on the results obtained at each milestone, the schedule above is an approximate roadmap: individual weeks may slip, but the decision points and fallbacks are intended to keep overall progress bounded. In particular, the Weeks 3–7 block (CGC \+ MGC) is the most technically demanding and the most likely to require a fallback; if it does, Weeks 8–11 still deliver meaningful value, since a multi-engine NCGC extractor with a polished visualizer would already be a substantially more capable tool than what exists at the end of this semester.

## IX.  IMPACT ON SOCIETY AND THE ENVIRONMENT
As mentioned above, the system is software-based, however, it has environmental and societal implications through its development, use, and hardware.

From an environmental perspective, the project has both negative and positive impacts. On the negative side, collecting, storing, and analyzing open-source game datasets require servers and computers that consume electricity, which may come from non-renewable sources. In addition, the hardware used for the tool, including laptops and servers, relies on rare earth minerals and other non-renewable materials during manufacturing. Because this project develops a visualization tool, its continued use may also increase energy consumption. On the positive side, this system may also have indirect environmental benefits. Compared with manual dependency analysis, it may reduce repeated work and longer processing times, partly offsetting its environmental cost. This effect would be even more pronounced if a large-scale industrial system were considered.  It may also improve game development and debugging by clarifying code-asset dependencies, reducing redundant assets and unnecessary storage. Over time, this may reduce computational needs, lower energy use, and support more sustainable software engineering practices.

From a safety and risk perspective, there are technical risks linked to the reliability of the tool. The correctness of the visualization system is critical, otherwise, it may produce incorrect or misleading representations of dependencies. This could lead developers to make poor design decisions, potentially affecting the overall architecture of the game. Even a single bug may propagate errors, increase costs, and extend development and debugging time. Ensuring the accuracy and robustness of the tool is therefore essential to minimize these impacts on users and to maintain reliable software development practices. The team also faces risks while working on this project. Handling datasets from open-source games requires care with licensing and copyright laws, as mistakes could cause legal or ethical issues. Developing a complex visualization tool may also lead to technical problems or delays. The project must also follow good practices, such as accessibility and professional standards, to meet technical and ethical requirements.

From a societal perspective, the project has positive and negative effects. It aims to improve video game development by clarifying the relationships between code and assets. This helps developers better understand complex systems and work more efficiently by reducing debugging, analysis, and development time. As a result, it can lower development costs and improve the player experience by improving video game quality. Because the tool is open-source, it can benefit developers worldwide, especially small independent studios with limited access to commercial tools. It can also support education by helping students and new developers better understand code-asset interactions and encouraging learning and knowledge sharing. However, the project may also have negative societal effects because the dataset can be biased. By focusing on recent and popular Unity games, it excludes other engines and less popular projects, which may limit the generalizability of the results. In addition, reliance on automated visualization tools may reduce developers’ own critical analysis, so human oversight remains important.

In conclusion, this project has both environmental and societal impacts. It involves energy use, dependence on non-renewable hardware resources, and possible technical or ethical risks, but it can also improve developer productivity, support efficient game development, and software quality. Recognizing both sides is important to ensure that the system is developed and used responsibly.

## X.  TEAMWORK
During this first semester, the distribution of work was overall fairly balanced. At the beginning especially, a significant portion of the work was shared, because the team first needed to better understand the project, explore Unity, and start building the dataset. Everyone contributed to collecting repositories, with each member finding around 20 to 30 open-source games, and everyone also did some research on Unity and on how assets are referenced in game projects. As the semester progressed and the project became more concrete, the work was divided more clearly depending on each person's role and on what needed to be prepared for each subsequent meeting.

**TABLE II.**  *Member roles and main contributions during the first semester.*

| Member | Role | Main Contribution |
| :---- | :---- | :---- |
| Maëlle | Documentation & Testing Lead | Contributed to script validation and testing-related work. |
| Samia | Project Manager | Helped coordinate the project, distributed tasks, and worked on dataset expansion. |
| Alexander | Software Analysis Lead | Worked on visualization and contributed to the analysis side of the project. |
| Youssef | Research & Benchmark Lead | Created the dependency extraction scripts and prepared the script explanation. |
| Ray | Front-end / Back-end Lead | Contributed to dataset expansion and supported implementation-related tasks. |
| Bora | Dataset & Asset Curation Lead | Worked on script validation and repository organization. |

In terms of collaboration, communication worked well most of the time, especially through messaging for quick questions, updates, and task assignments. One difficulty, however, was that the team did not always meet often enough outside the usual biweekly rhythm, which sometimes made it harder to share progress early and catch issues sooner. For next semester, one clear improvement will be to have shorter but more regular check-ins as a team, even if they are brief, so that everyone stays aligned and the different parts of the project can move forward in a more connected way.

## XI.  CONCLUSION
This semester successfully established the full technical foundation required to visualize multidisciplinary dependencies in video games. The team began by curating a robust dataset of approximately 130 open-source games, providing a rich testing ground for the tools. From there, a working extraction pipeline for Unity projects was developed and validated. Utilizing Unity's AssetDatabase API, this tool accurately extracts dependency data and serializes it into a decoupled, engine-agnostic JSON format. A major insight gained during this phase was the necessity of prioritizing globally unique identifiers (GUIDs) over traditional file paths to ensure the stability of the dependency graph, as well as the importance of handling the three-tier GUID resolution system (project assets, package cache, and editor internals) to accurately map dependencies.

Following the extraction phase, a custom C# graph engine was developed to ingest the JSON data and construct an in-memory directed graph. By implementing an adjacency list architecture, the engine efficiently supports a wide range of analytical queries, including forward dependency lookups, reverse impact set analysis, transitive closure calculations, and cyclic dependency detection. The team successfully completed Phase 1 of the reference MDG methodology (Non-Code Graph Construction), demonstrating that the extraction and graph modeling are structurally sound. Manual validation confirmed a high degree of accuracy for serialized references, while also clearly defining the primary technical gap for the future: capturing dynamically loaded assets. Additionally, a prototype WinForms visualizer was built to interactively verify the graph engine's output, confirming that the data structure accurately reflects the reality of the scanned game projects.

Looking ahead to the next semester, the priority is to transition from the foundational non-code asset graph to the complete, cross-boundary tool envisioned in the project objectives. The team will focus on strengthening the reliability of the extraction tool and implementing Phase 2 (Code Graph Construction) and Phase 3 (Graph Merging) to finally map code-to-asset relationships. Furthermore, the engine-agnostic extraction methodology will be adapted to support Godot and Unreal Engine projects, so that the final deliverable provides value across the broader game development ecosystem rather than being confined to a single engine.

## XII.  REFERENCES
[1]Unity Technologies, “AssetDatabase API,” *Unity Documentation*. [Online]. Available: [https\://docs.unity3d.com/ScriptReference/AssetDatabase.html](https://docs.unity3d.com/ScriptReference/AssetDatabase.html)

[2]Unity Technologies, “Script Serialization,” *Unity Documentation*. [Online]. Available: [https\://docs.unity3d.com/560/Documentation/Manual/script-Serialization.html](https://docs.unity3d.com/560/Documentation/Manual/script-Serialization.html)

[3]Unity Technologies, “Introduction to Assets,” *Unity Documentation*. [Online]. Available: [https\://docs.unity3d.com/Manual/AssetWorkflow.html](https://docs.unity3d.com/Manual/AssetWorkflow.html)

[4]G. Sun, M. Meidani, S. Habchi, M. Nayrolles, and S. McIntosh, “Code Impact Beyond Disciplinary Boundaries: Constructing a Multidisciplinary Dependency Graph and Analyzing Cross-Boundary Impact,” in *Proc. 46th Int. Conf. Softw. Eng.: Softw. Eng. Pract. (ICSE-SEIP)*, Lisbon, Portugal, 2024, pp. 122–133, doi: 10.1145/3639477.3639726.

[5]kristianhj, “Asset Hunter PRO,” *Unity Asset Store*. [Online]. Available: [https\://assetstore.unity.com/packages/tools/utilities/asset-hunter-pro-135296](https://assetstore.unity.com/packages/tools/utilities/asset-hunter-pro-135296)

[6]A. Perov, “Unity Dependencies Hunter,” GitHub repository. [Online]. Available: [https\://github.com/AlexeyPerov/Unity-Dependencies-Hunter](https://github.com/AlexeyPerov/Unity-Dependencies-Hunter)

[7]Microsoft, “Create dependency diagrams from your code - Visual Studio,” *Microsoft Learn*. [Online]. Available: [https\://learn.microsoft.com/en-us/visualstudio/modeling/create-layer-diagrams-from-your-code](https://learn.microsoft.com/en-us/visualstudio/modeling/create-layer-diagrams-from-your-code)

[8]Y. Pan, J. Hu, H. Qu, J. Liang, and M. Xu, “Visual exploration of dependency graph in source code via embedding-based similarity,” *Journal of Visualization*, vol. 24, no. 3, pp. 535–551, 2021, doi: 10.1007/s12650-020-00727-x.

## XIII.  APPENDIX
This appendix collects supporting figures referenced throughout the body of the report.

**Fig. A.1.**  *Two-stage architecture of the dependency visualization pipeline. Stage 1 performs Unity-side asset extraction via the AssetDatabase API, producing a JSON manifest; Stage 2 is an offline C# graph engine and WinForms visualizer that consumes the JSON and renders an interactive node-link view.*

**Fig. A.2.**  *GraphViewer prototype rendering a focused subgraph for a selected asset (BubblePiecePrefab.prefab) from an open-source Unity repository. The centre panel shows the MSAGL Sugiyama layout with colour-coded node roles (selected, dependency, dependent, transitive); the right panel lists transitive dependencies for the selected node.*
