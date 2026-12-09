# Visualizing Code-Asset Dependencies in Video Games (CADEX): Final Report

**Group DP-07** | **Course:** ECSE 458N2 Capstone Design Project (Fall 2026) | **Date:** December 2026  
**Faculty of Engineering, McGill University**  
**Advisors:** Prof. Lili Wei (McGill University), Prof. Nimmi Weeraddana (University of Calgary)

---
## I. ABSTRACT

Video game development involves complex interactions between source code and non-code assets, such as textures, scenes, prefabs, animations, and audio files. Understanding these dependencies is essential for maintaining game projects and assessing the potential impact of modifications. However, conventional software analysis tools primarily focus on source code, often overlooking relationships involving non-code assets.

This project presents CADEX, a dependency analysis and visualization tool designed for open-source Unity video games. Its objective is to provide developers with a unified representation of code-to-code, asset-to-asset, and code-to-asset dependencies. The proposed approach relies on a static analysis pipeline that extracts asset dependencies from Unity project files, analyzes C# source code using Roslyn, and integrates the extracted relationships into a unified dependency graph. An interactive graphical interface allows users to explore dependencies, identify dependent components, and perform change impact analysis through focused subgraphs.

The solution was evaluated using controlled Unity projects with known dependencies and existing open-source games. Testing demonstrated the effectiveness of the approach in identifying statically resolvable dependencies while highlighting limitations associated with dynamic and runtime relationships.

Overall, CADEX provides a practical approach to improving the understanding and maintainability of Unity game projects. By making code-asset relationships more accessible, the tool has the potential to support debugging, refactoring, developer onboarding, and informed decision-making throughout the game development lifecycle without requiring specialized hardware or runtime instrumentation.

## II. ACKNOWLEDGMENTS

## III. LIST OF ABREVIATIONS

## IV. INTRODUCTION

### *A. Problem Description and Motivation*

Modern video games rely on a combination of source code and non-code assets, including textures, audio files, animations, 3D models, scenes, and prefabs. Unlike conventional software systems, game functionality depends heavily on the interactions between these heterogeneous components.

Understanding these dependencies is essential for maintaining and modifying game projects. A seemingly minor modification to a script or an asset may affect several other components, leading to unintended consequences, broken references, or additional debugging efforts.

However, traditional software dependency analysis tools primarily focus on source code, providing limited visibility into relationships involving non-code assets. This makes it difficult for developers to assess the full impact of a modification within a game project.

Our project addresses this problem through the development of CADEX, a dependency analysis and visualization tool for Unity video games. By representing code and asset relationships within a unified dependency graph, CADEX aims to improve project understanding, maintainability, and change impact analysis.

### *B. Intended Users and Applications*

The primary intended users of CADEX are Unity game developers, software engineers, and researchers studying game software architecture.	The tool can support several development activities, including identifying dependencies between project components, investigating the potential consequences of modifications, understanding unfamiliar codebases, and supporting software maintenance and refactoring. CADEX is particularly relevant to open-source game projects, where new contributors may have limited knowledge of the existing project architecture.

### *C. Project Objectives and Scope*

The primary objective of this project is to develop an integrated approach for extracting, representing, and visualizing dependencies between source code and non-code assets in Unity projects.

The specific objectives are to:

* Extract asset-to-asset, code-to-code, and code-to-asset dependencies.  
* Integrate these relationships into a unified dependency graph.  
* Support dependency, dependent, and impact-set queries.  
* Provide an interactive interface for visualizing focused dependency subgraphs.  
* Validate dependency extraction using controlled and existing Unity projects.

The project focuses on static analysis of Unity projects using Unity 2022.3 or later. The solution is designed to operate on a standard laptop without requiring specialized hardware. Dependencies that can only be determined at runtime remain outside the primary scope of the project.			The expected deliverables include a functional dependency extraction pipeline, an interactive visualization application, technical documentation, and validation results demonstrating the capabilities and limitations of the proposed solution.

## V. BACKGROUND

Game engines such as Unity, Unreal Engine, and Godot all provide their own ways of organizing assets and managing how those assets connect to game logic. In Unity, this system is especially structured. Most project content is organized under a central Assets/ folder, which usually contains subfolders such as Scripts, Prefabs, Scenes, Sprites, Audio, Animations, Materials, Models, and Resources, alongside folders like Packages/ and ProjectSettings/. This layout helps separate the different types of files that make up a game while keeping them in a predictable project structure.

A central part of Unity’s asset system is the use of .meta files. Each asset is automatically assigned a globally unique identifier (GUID), and references between assets often resolve through these GUIDs rather than through file names alone. This makes the system more robust, since references can remain valid even when an asset is renamed or moved inside the project. Unity’s AssetDatabase API can use these serialized references to retrieve asset metadata and expose dependency information in editor-based workflows [1].

In practice, scripts can reference assets in several different ways. One common case is through serialized fields, such as inspector-assigned references created with attributes like [SerializeField] [2]. These references are usually stored in scene or prefab YAML files through GUID-based links, which makes them relatively easy to recover through static analysis. Scripts may also reference assets through runtime loading, for example with Resources.Load(), where the connection is made through a string path written directly in code. These cases are often less explicit and can be more difficult to trace reliably. More recent systems such as Addressables add another layer, since they load assets asynchronously through keys and a managed catalog rather than through direct serialized references. As a result, not all dependencies appear in equally visible or equally structured forms [3].

Prefabs and scenes play an important role in tying these relationships together. Prefabs combine scripts and assets into reusable objects, while scenes define complete game environments containing objects, systems, and their associated references. Because of this, a large share of meaningful dependencies is not only found in source code, but also in prefab and scene files themselves. In Unity, many of these files are stored in YAML format, which makes them more accessible for parsing and dependency inspection [4]. At the same time, dependencies created dynamically at runtime remain harder to capture, which means static analysis alone is not always sufficient.

To study these relationships more clearly, it helps to group Unity assets into broad categories based on the role they play in the project. Scripts refer to C# files, often based on MonoBehaviour, that define gameplay logic and connect to other assets through serialized references or runtime loading. Prefabs are reusable game objects that package components, values, and child objects into a blueprint-like structure that can be instantiated multiple times. Scenes act as containers for levels or environments and store the objects, systems, and references that define a playable part of the game.

Other asset categories support the visual and interactive side of the project. Sprites are 2D visual assets, while audio files provide music and sound effects. Animations define how objects change over time, including movement, rotation, or scaling. Materials, textures, and shaders determine how objects are rendered and how surfaces appear in the game world. Models represent 3D geometry, and resources folders often contain assets intended for runtime loading. Since these asset types are referenced and used in different ways, distinguishing between them is important when analyzing code-asset dependencies across a project [3].

In many programming languages such as C or Python, source code files directly name the other files they consume, such as with **#include** or **import**. In C#, source files in a project are compiled together into an assembly, and any file in that assembly can use a class and it’s relevant methods from any other file in that assembly. The using line at the top of a C# file imports a namespace (a named group of classes), not a file. This means that the links between files are hidden in the code. For example, if *Player.cs* has a field of type *Inventory*, then *Player.cs* depends on *Inventory.cs*, but no line in the code says so. In Unity, a project's scripts compile into one or more assemblies, and an assembly can only use code from the other assemblies that it references. To find the links between files, a tool must work out what each name in the code refers to. Simply searching the code files for names would not be enough as two classes can have the same name while being in different namespaces, and methods can also have the same name but be in different classes and have different parameters.

Roslyn is part of the Microsoft C# compiler, and can also be used by other programs as a library. It can turn the source code into a syntax tree, and using that, figure out which class a type name means, which method a call runs, and which file declares it. Unity itself compiles C# with Roslyn. CADEX gives Roslyn the same files and settings that Unity uses, so names resolve the same way they do in Unity. CADEX then checks every class declaration, type name, method call and new expression. It records each link to a class from the project's own code as an edge in the code graph. Roslyn knows which file declares each class, so a link between two classes also becomes a link between their files.

The closest existing work is by Sun et al. [6], who built a multidisciplinary dependency graph at Ubisoft that connects code files to art and data assets. In their graph, non-code artifacts made up about 97% of the nodes, and changes that crossed the boundary between code and other disciplines had a larger impact than other changes. Their tool was built for the internal environment of Ubisoft. CADEX applies a similar idea to Unity projects, in a tool that any Unity developer can use.

## VI. REQUIREMENTS AND PROBLEM

### *A. Problem Statement*

As Unity projects increase in size and complexity, managing the project and relationships between different parts of it becomes increasingly difficult. A single change can affect multiple components, potentially breaking the project or introducing unintended features.

Although Unity provides tools to inspect the individual assets and their references, doing this across the entire project requires a significant manual effort, which will become very confusing as the project grows. Furthermore, identifying relationships between source code and assets is very difficult when they are spread across multiple scripts and assets.

Our project aims to develop a dependency analysis and visualization tool that lets Unity developers better understand these relationships using interactive directed graphs. It aims to simplify navigation and support impact analysis to help developers make more informed decisions. 

### *B. Project Requirements*

To address this tooling gap, the project must fulfill a comprehensive set of functional and structural requirements spanning data extraction, graph modeling, and visualization:

* Extraction Pipeline: An automated pipeline must be developed to scan game projects to identify all asset-to-asset and code-to-asset dependencies. Crucially, the extraction tool must produce a structured, engine-agnostic output format (JSON). This ensures that the downstream graph engine remains entirely decoupled from the specific APIs of any single game engine.

* Graph Construction and Querying: The system must construct a robust, directed dependency graph from the extracted data. This graph must support both forward queries (identifying all dependencies required by a specific asset) and reverse queries (identifying the "impact set," or all assets that would break if a specific asset is modified). Furthermore, the graph engine must be designed to handle the complex three-tier GUID resolution challenge inherent to game engines, differentiating between project-specific assets, cached package assets (which require the engine to have been opened), and built-in engine modules.

* Interactive Visualization: The system must provide an interactive visualization platform rather than a simple data dump. This interface must make the dependency graph easily explorable and understandable for developers trying to assess cross-boundary impacts.  
    
* Modularity and Maintainability: The system must separate data extraction, graph construction, querying, and visualization into independent components. This separation must allow individual components to be developed, maintained, and tested without requiring significant modifications to the rest of the system. 

* Transparency of Limitations: Finally, the tool must transparently capture and document its own technical limitations. For instance, the system must acknowledge that API-based extraction (such as Unity's AssetDatabase.GetDependencies()) natively captures serialized inspector references but inherently misses dynamic, runtime loading mechanisms (e.g., Resources.Load or string-based pathing).

## VII. ENGINEERING DESIGN PROCESS AND IMPLEMENTATION

### *A. Overall System Architecture and GraphEngine*

	*1\) Overall System Architecture*  
The application follows a modular architecture in which we have separated the extractors, graph processing, and visualization into separate components. This was done to improve ease of development and testing, with added benefits being maintainability and extensibility for the future.   
By separating the responsibilities of each component, any change made in the future can be made in individual parts of the system without requiring significant changes in other components.

When a user selects a Unity project through the application, a request is sent to our Analysis API. The Analysis API coordinates our extraction process and manages the previously generated analysis results to provide the dependency information to the application. In this process,  asset dependencies are extracted, and #C source code is analyzed using Roslyn. This extracted information is stored in JSON format, which is used to transfer data between our extractors and GraphEngine.

The GraphEngine processes the extracted data and constructs directed dependency graphs. These graphs can then be queried and visualized through the desktop application, which uses Avalonia as its user interface framework and Cytoscape.js for interactive graph visualization.

	*2\) GraphEngine Design*  
The GraphEngine is our next component, which is responsible for building, storing, and querying dependency graphs. These graphs are directed graphs in which assets and code entities are represented as nodes, and directed edges store the dependency relationships between them. 

GraphEngine is divided into three components corresponding to each of our graph types:

- AssetGraphEngine: Represents dependency relationships between Unity assets.  
- CodeGraphEngine: Represents dependency relationships between C# code entities.   
- CodeAssetGraphEngine: Represents dependency relationships between assets and code entities. 

Separating these graphs allowed each engine to fulfill different node properties and relationship types while maintaining the graph query functionality. Common graph traversal functions were shared to reduce code duplication and maintain consistency between the engines.   
	  
	*3\) Graph Traversal and Dependency Queries*  
The GraphEngine uses Breadth-first search (BFS) to traverse indirect dependency relationships. During traversal, it maintains a visited node set that prevents nodes from being repeatedly visited to ensure traversal terminates if circular dependencies exist in the graph.

The GraphEngine provides four main types of queries:

- Direct Dependencies: Finds nodes that the selected node directly depends on.  
- Direct Dependents:  Finds nodes that directly depend on the selected node.  
- Transitive Dependencies:  Finds all nodes that the selected node depends on directly or indirectly.   
- Impact Analysis: Finds all nodes that directly or indirectly depend on the selected node.

	  
Impact analysis is most useful to developers, as it identifies the affected components when developers modify or remove assets or scripts. It lets them make a more informed decision and reduce the risk of introducing unintended issues into the project

### *B. Dependency Extraction and Code-Asset Linking*

This section describes how CADEX extracts the three dependency graphs. Each extractor writes a JSON file that the GraphEngine (Section VII-A) reads.

#### *1\) Asset Graph Extraction*

Unity gives every imported file a permanent identifier, called a GUID, and stores it in a .meta file next to the asset. When a saved asset refers to another asset, for example a prefab that uses a material, Unity stores the GUID of the other asset. The Editor's AssetDatabase API can list these references for any asset [1]. CADEX uses this API in an exporter that runs inside the Unity Editor.

The exporter has three steps. First, it selects the assets under Assets/ and Packages/, and ignores the built-in Unity resources. Second, it records the GUID, name, path, and type of each asset, and asks the AssetDatabase for its direct dependencies. Indirect dependencies are not stored, because the GraphEngine calculates them during queries. A dependency outside the selection is removed, so every edge points to a node in the graph. Third, it writes the result to asset-graph.json. Each asset becomes a node, and each dependency becomes a directed edge that means “this asset uses that asset.” The same code runs when CADEX starts Unity in the background and when the project is already open in an Editor, so the output is the same in both cases.

#### *2\) Code Graph Extraction*

The code graph is built with Roslyn [5]. As explained in Section V, Roslyn resolves names correctly only if it receives the same inputs as the Unity compiler. The extraction is therefore split into two parts. Inside the Editor, the exporter uses Unity's CompilationPipeline API to record each assembly in a compilation manifest: its source files, references, precompiled libraries, language version, source generators, and compiler options. Outside Unity, the .NET extractor reads this manifest and creates one Roslyn compilation for each assembly, after the assemblies that it references. It also runs the source generators, so the generated code is analyzed too. If the code does not compile, the extraction stops and reports the errors, because names in such code cannot be resolved reliably.

The extractor then creates one node for each class, struct, interface, enum, record, and delegate that is declared under Assets/, under Packages/, or in generated files. A partial class that is split across several files becomes one node with several declarations. Each node ID combines the assembly name with the full name of the type, so types with the same name in different namespaces or assemblies stay separate. Next, the extractor examines base types, type names, method calls, and object creations, and asks Roslyn what each one refers to. When the target is a project type, it records one of the five kinds of edge in Table VII.B.1. Each type edge is also converted to a file edge, from the file that contains the code to the file that declares the target. The result is saved to code-graph.json.

Table VII.B.1: Kinds of edge in the code graph.

| Relationship | Meaning |
| :---- | :---- |
| Inherits | A class or interface explicitly names a base class or base interface. |
| Implements | A class or struct explicitly implements an interface. |
| ReferencesType | The code names a project type, for example as the type of a field or parameter, or as a generic type argument. |
| Calls | The code calls a method that Roslyn can resolve. |
| Creates | The code creates an object of a project type. |

#### *3\) Code-Asset Linking*

The code-asset graph connects the two other graphs without adding new nodes: each edge joins an asset GUID to a code type ID. Neither Unity nor Roslyn can find these links alone. Unity knows what is saved in scenes and prefabs, but not the code that uses it. Roslyn knows the code, but not which asset a field holds or which asset a load key names. CADEX therefore combines both sources and writes code-asset-edges.json, which contains the three kinds of edge in Table VII.B.2.

Table VII.B.2: Kinds of edge in the code-asset graph.

| Relationship | Direction | Meaning | Example |
| :---- | :---- | :---- | :---- |
| UsesScript | Asset → code | A scene, prefab, or ScriptableObject uses a project script. | Player.prefab has a Player component. |
| ReferencesAsset | Code → asset | A serialized field holds an asset that was assigned in the Inspector. | bulletPrefab is set to Bullet.prefab. |
| LoadsAsset | Code → asset | A call to a Unity loading API names an asset. | Resources.Load\<GameObject\>("Prefabs/Bullet") |

The linking has three steps. First, the Unity exporter opens every scene, prefab, and ScriptableObject. It records each project script on it, the serialized fields that hold assets, and the saved values of fields that can contain load keys. It also records the data necessary to match keys to assets, such as the Addressables entries, the Build Settings scenes, and the AssetBundle assignments. Second, Roslyn finds the serialized fields in the code and every call to a supported loading API of Resources, AssetDatabase, Addressables, SceneManager, or AssetBundles. Because Roslyn resolves which method is called, a project method that is also named Load is not mistaken for Resources.Load. The extractor then tries to calculate each key without running the game. It follows constants, read-only fields, string concatenation, unchanged local variables, simple helper methods, and wrapper methods. If only part of a key is known, such as "Enemies/" \+ enemyName, it records a pattern.

Third, the extractor checks that the Unity data was made from the same asset graph, and then links the two data sets. A load edge is resolved when the key names exactly one asset of the requested type, and potential when several assets can match. Potential edges are marked, and a pattern that matches more than 100 assets gives no edge. Each edge lists every site where the reference occurs, with its method, line, and key. When a reference cannot be linked, a diagnostic gives the reason.

#### *4\) Limitations*

Because the extraction is static, it has limits. It does not detect assets that custom or third-party systems load. Keys that depend on runtime data, such as user input, cannot be resolved and produce only a diagnostic, and partly known keys can give potential edges to assets that the game never loads. Calls made through reflection or SendMessage are not found, and neither are methods connected to Inspector events, because Unity stores these links in scenes and prefabs. A project that does not compile cannot be analyzed. Finally, each file is one node, so sub-assets such as the meshes in a model do not appear separately, and an asset edge does not show which field creates the reference.

### *C. Analysis API and Engineering Design Decisions*

This section presents the Analysis API, the local service that runs the extractors in the correct order and gives the results to the CADEX interface described in Section VII-D. It also explains the main design decisions, the alternatives that were rejected, and the trade-offs that the team accepted.

#### *1\) Role and Interface*

The extractors run in two different environments: the asset scan runs inside the Unity Editor, and the Roslyn analysis runs in a normal .NET process. Before the API existed, a user had to start the exports from Unity menus and then run a command-line tool. The API replaces these steps with one request, POST /api/unity/analysis, which takes the path of a Unity project and produces the three graphs. Other routes let a client download the graphs, follow the progress of an analysis, compare results, and map Git changes to graph nodes.

If the project is open in an Editor that has the exporter, the API sends a command to that Editor through files in the project's Library folder. Otherwise, it starts the matching Editor version in batch mode, because Unity does not let two Editors open the same project. Files are used because Unity reloads all C# code after each compilation, and a command saved to disk survives this reload.

#### *2\) Design Decisions and Trade-offs*

The team compared alternatives against three goals: correct results, short wait times, and no damage to the user’s project. Table VII.C.1 summarizes the decisions that had the largest effect on the system.

Table VII.C.1: Main design decisions of the Analysis API.

| Decision | Rejected alternative | Reason | Accepted cost |
| :---- | :---- | :---- | :---- |
| Local HTTP API | Command-line tool only | The interface framework was still undecided. HTTP could serve a web or a desktop client. | Data must pass through JSON. |
| API hosted inside the desktop application | Separate API process | Users start one program instead of two. | The interface and the API share one process. |
| Static analysis only | Capture during Play Mode | Play Mode finds only what one play session reaches, and it must run the game. | References created at runtime can be missed. |
| Reuse of results per assembly | Reuse per file | An edit in one file can change dependencies in other files. | One edit repeats the analysis of a whole assembly and its dependents. |
| Change detection from file size and write time | Hash of all file contents | It does not read every file in a large project. | A new write time alone can start unnecessary work. |

#### *3\) Reuse of Previous Results*

The first version of the API ran Unity and Roslyn for every request, even when nothing had changed. To prevent this, the API now records a fingerprint of the project, which consists of two SHA-256 hashes:

*S* \= SHA-256(paths of all files; sizes and write times of non-C# files)

*C* \= SHA-256(paths, sizes, and write times of C# files)

The structure hash *S* changes when an asset, a setting, or a package changes, or when a C# file is added or removed. The code hash *C* also changes when an existing C# file is edited. As shown in Fig. VII.C.1, the API compares both values with those of the last published graphs and selects the smallest amount of work that is safe. A different Unity version or a new build of the tool always causes a full analysis.

Figure VII.C.1 Selection of the necessary work and publication of the results.

Two further optimizations reduce the Roslyn time. The API analyzes source files in parallel and merges the results in a fixed order, so the output does not depend on thread timing. It also keeps the results of each assembly in memory. The cache key of an assembly includes the keys of the assemblies that it references, so a change in a shared library also invalidates every assembly that uses it.

Table VII.C.2 gives the times measured on LoadyDungeons. After a C# edit, results are available in less than 5 s with the assembly cache, and in about 10 s without it. Because they come from one project, they show the effect of the cache, not a general speed-up.

Table VII.C.2: Analysis time on LoadyDungeons.

| Project state | Work performed | Time (s) |
| :---- | :---- | :---- |
| No change | Fingerprint comparison | 0.1 |
| C# edit, assembly cache available | Roslyn on changed assemblies | 3–4.5 |
| C# edit, assembly cache empty | Roslyn on all assemblies | 10 |

#### *4\) Reliability and Security*

Developers may delete files based on the graphs, so an incomplete result must never replace a valid one. Each analysis therefore writes its graphs to a new folder, and the API switches to this folder with one atomic update only when all the work succeeds. A failed or cancelled analysis leaves the previous graphs unchanged. Because the API can start programs and read local folders, it listens only on the loopback address, rejects requests from unknown browser origins, and refuses network paths. Errors use the standard problem-details format [7], so the interface can show a clear message.

#### *5\) Iterations and Remaining Limitations*

Testing also exposed a design error: Unity modifies files such as packages-lock.json during an export. The fingerprint was first recorded before Unity ran, so the next request detected these changes and started an unnecessary full analysis. The API now records the fingerprint after Unity finishes.

Two limitations remain: a change that keeps both the size and the write time of a file is not detected, and the C#-only path can miss a renamed serialized field. In both cases, the user can select Rebuild to force a full analysis.

### *D. CADEX Platform and User Interface*

#### *1\) Platform Architecture and Technology*

For the last part of the project, we put together everything and built a single platform, CADEX (Code Asset Dependencies Explorer). The goal was to allow users working on a Unity project to explore its dependencies without running our analysis scripts or digging through JSON files. In the first semester, we had a basic visualization prototype built with Windows Forms (WinForms) and Microsoft Automatic Graph Layout (MSAGL). It was good enough to check what our graph engine was producing. But once we started testing larger projects and more types of dependencies, the representation was not clear for large graphs since we tried to represent everything at once. We went back and forth between a web app and a desktop app. In the end we picked Avalonia, mostly because we could keep our existing C#/.NET code and it also runs on several operating systems. For the graph display we went with Cytoscape.js, which gave us more freedom on how graphs look and how users interact with them, and we embedded it in the app through NativeWebView. We made a point of keeping the graph logic and the visualization apart. The graph engines work out the relationships between elements and answer dependency queries, and the interface only displays what they return. That way, we can change the interface without touching how dependencies are analyzed.

#### *2\) User Workflow and Main Features*

To get started, the user picks a local Unity project or selects a previously opened project and clicks Analyze. The platform calls the Analysis API, which coordinates the extraction process and generates the dependency graph data. If the project was already analyzed, the previous results are reused when possible, so the full analysis doesn't have to run again. The user can follow the progress of the analysis, cancel it if needed, or use the Rebuild option to regenerate all the graphs. The Changes tab also shows which nodes have been added or removed since the previous analysis.

When the analysis is done, the user can switch between the three graphs (Asset Graph, Code Graph and Code-Asset Graph) depending on what kind of dependencies they are looking for. There is a search bar to find an asset or code element by name, path, type or ID, as well as filters to hide specific Unity packages or disconnected nodes.

Once an element is selected, the user can see its dependencies, its dependents, its transitive dependencies and its impact set. The results are available both in the graph and in the corresponding lists. For example, if a developer wants to remove or change an asset, looking at its dependents shows which other elements use it, and the impact set gives an idea of which parts of the project could be affected by the change. Fig. VII.D.2  shows the final CADEX interface and how the features are laid out.

Figure VII.D.2 Final CADEX user interface

Near the end of the semester, we added Git integration. Users can now find the elements linked to uncommitted changes, to a specific commit, or to everything changed since a given commit. The Explorer can be filtered to show the corresponding nodes, which are also highlighted with a gold border in the graph. We thought this would be useful in real projects, where developers regularly modify their projects and need to understand how these changes could affect other elements. Other functionalities were also implemented to make the platform easier to use on a regular basis, including keyboard shortcuts, customizable interface settings and the possibility of removing saved graphs, cache files and the exporter package installed by CADEX when it can be safely removed.

#### *3\) Visualization and Interaction Design*

Showing large dependency graphs was one of our biggest challenges. When we tried the first prototype on bigger Unity projects, too many nodes and edges on screen made the graph unreadable. We had the dependencies, but the picture didn't help much in understanding them. We looked at several alternatives: other graph layouts, dependency matrices, lists, and focused graph views. We ended up deciding that showing the whole graph wasn't the right approach. It made more sense to let the user pick an element and only show the relationships that matter for what they are investigating. So in the final platform, what you see depends on the selected node and the type of query. To explore another part of the project, the user just selects another node. The search bar and filters help find elements quickly, without scrolling through the whole list of nodes. Node types look different from one another, and arrows show the direction of each dependency. In the Code-Asset Graph, we added labels on the edges to show what kind of relationship links the code to the asset. Users can click on nodes and edges, zoom, drag the graph around, and fit it to the visualization area. There are also panels with more details about the selected nodes and edges. We added right-click menus to open a file, go to its folder or copy its path, because we wanted users to be able to jump from the visualization straight to the real files in their Unity project instead of searching for them by hand.

#### *4\) Usability, Safety and User Consent*

We wanted CADEX to be easy to use, even for people who have never used command-line tools or don't know how our analysis works. Selecting a project and launching the analysis is kept simple, and the app shows status messages and error notifications so the user knows what is going on and what to do if something goes wrong.

One problem came up with the Unity exporter package that our analysis needs. At first, the Analysis API installed it automatically if it was missing from the project. We weren't comfortable with that, since the tool would be modifying someone's project without them knowing. We added a check before the analysis starts. If the package isn't installed, a window asks the user whether they want to install it or cancel. If they cancel, nothing is installed and the project stays as it was. The installation code already existed in the Analysis API, so we reused it and only had to build the consent step in the interface. The user consent workflow is shown in Fig. VII.D.2.1.

Figure VII.D.2.1 Analysis initiation and user consent workflow implemented in CADEX before installing the required Unity exporter package.

We also had to handle the case where the project is already open in Unity, because the package can't be installed safely then. In that case, the platform asks the user to save their work, close the Unity Editor and click Analyze again. Both notifications are shown in Fig. VII.D.2.2.

  
(a) Exporter package installation consent   
  
(b) Unity Editor closure notification   
Figure VII.D.2.2. User consent and safety mechanisms in CADEX. (a) User consent before installing the required Unity exporter package. (b) Notification requesting the user to close the Unity Editor before continuing the analysis.

Finally, we wanted users to understand what the results actually mean. As mentioned earlier, our analysis is static, so some dependencies that only appear at runtime can't be detected. To help, we show diagnostic information and source locations when they are available, so users can see where a dependency comes from and spot references that couldn't be fully resolved. Users can also rebuild the graphs to refresh the results. It matters that they know these limits, especially if they rely on the tool to decide whether to change or remove something in their project.

## VIII. ENGINEERING TOOLS AND METHODOLOGIES

The design in Section VII was shaped by the capabilities and limits of the selected tools. This section assesses these tools, explains how the team adapted to their limitations, and describes the development process.

### *A. Selection and Assessment of Tools*

The team preferred tools that use the same language as Unity projects, have no license cost for this project, and can run on a developer's own computer. C# and .NET 10 were therefore used for all the main components, which lets the extractors, the graph engine, the API, and the interface share code and data types. Table VIII.A.1 compares the principal tools.

Table VIII.A.1: Assessment of the principal engineering tools.

| Tool and use | Reason for selection | Limitation | Effect on the design |
| :---- | :---- | :---- | :---- |
| Unity AssetDatabase [1]: asset dependencies | It uses the same import data as Unity, so GUIDs and asset types are reliable. | It runs only inside the Editor and does not see assets loaded from code. | An exporter package was needed, and Roslyn was added to find load calls. |
| Roslyn [5]: C# analysis | As the C# compiler, it resolves overloads, generics, and inherited members, unlike a text search. | It cannot know values that exist only at runtime. | Uncertain targets are marked as potential, and unresolved keys produce diagnostics. |
| ASP.NET Core and OpenAPI: Analysis API | It integrates with .NET and generates interactive Swagger documentation. | A long request gives no progress information by itself. | A separate progress route was added. |
| Avalonia [8]: desktop interface | It offers richer components, styles, and libraries than WinForms, which makes interface development easier. | It has no built-in component for interactive graphs. | The graph is drawn in an embedded web view. |
| Cytoscape.js [9]: graph display | It provides layouts, zoom, and selection for network graphs. | Large graphs become difficult to read. | The view is limited to 60 nodes and 180 edges around the selection. |
| MSTest and GitHub Actions: automated tests | Every pull request is built and tested on a clean Windows machine. | The test machine has no Unity Editor. | A simulated Editor is used, and real Unity tests run locally. |

### *B. Accuracy, Reliability, and Adaptations*

Roslyn gives accurate results only when it receives the same inputs as the Unity compiler. This was the most important lesson about tool integration. An early version that analyzed source files alone missed relationships because it did not know the assemblies, references, and compiler symbols that Unity uses. The team therefore extended the exporter to save this information in a compilation manifest.

Tests on open-source games then revealed two problems with the manifest. First, the extractor rejected the whole SS3D project because one of its assemblies used a compiler response file, a text file that contains compiler options. This was corrected by using Roslyn's own parser to read these files. Second, the analysis of Team-Capture failed because Unity reported logical package paths that looked like real file paths but did not exist on disk. The exporter now converts them to physical paths. Both problems showed that a small controlled project is not sufficient to assess a tool, and they supported the decision to test on real games (Section IX).

Tool limitations also influenced the results. Because static analysis cannot determine every runtime value, CADEX cannot claim to find all dependencies. Reflection and SendMessage, for example, remain outside its scope. In addition, the project was developed and released for Windows. Avalonia and .NET make a version for other systems possible, but such a version has not been validated.

Some tools were replaced when they no longer met the project's needs. The WinForms and MSAGL viewer from the first semester was suitable for verifying the graph engine, but WinForms provides only basic components, so a modern interface would have required much custom work. Avalonia was easier to work with because it offers flexible layouts and styles, as well as useful ready-made components and libraries. The first Python scripts, which searched project files for references, were no longer needed after the Unity and Roslyn extractors were complete. The team removed the old viewer and these scripts, which reduced the amount of code to maintain.

### *C. Development Methodology*

The team followed an iterative process organized around regular meetings with the advisors. Each iteration had the same cycle: select tasks, implement them, test on Unity projects, present the results, and adjust the plan. GitHub issues recorded tasks and defects, and most changes were integrated through pull requests with a description of the tests performed. This process let members work in parallel on the extractors, the graph engine, and the interface, since the JSON graph formats defined a clear boundary between them.

GitHub Actions supported this process by building the code, running the tests, and checking the documentation for each pull request. In the run for version 1.0.0-beta, 317 of 326 tests passed and none failed. The other 9 were skipped because they require Unity, so a successful automated run alone does not prove that the Unity integration works. These tests and a check of the complete desktop application must be run locally before a release.

Finally, DocFX generated the documentation website from the guides and source comments, and Velopack created the Windows installer. Automating these steps made each release repeatable and let the team provide CADEX as an installable product instead of a collection of scripts. The next section presents the test methods and evaluates the results.

## IX. TESTING, RESULTS, EVALUATION

### *A. Testing Objectives, Procedures, Conditions & Performance Metrics*

The validation stage of the project is split into three main stages: Extraction accuracy testing, extraction efficiency testing, and real-world usability testing.

The dependency extractor’s accuracy is tested by evaluating games with known dependencies, in this case, the team has created a controlled Unity game with 71 expected relationships. This game is a theoretical sample, and not a playable, working title. The controlled game contains a set of scripts and assets arranged to follow the typical structure of a real Unity game. The project implements 23 asset-to-asset, 26 code-to-code, and 22 code-to-asset dependencies; they cover all static dependency types which should be detectable by the three dependency extractors. The extraction results are validated against the expected results to validate the accuracy of the platform. Ideally all 71 relationships are successfully extracted from the controlled game.

The efficiency of the extractor is tested by experimenting with various real-world games and recording the extraction time in seconds. Additionally, analysis performance in cases of C# script edit is also evaluated, considering the platform is designed to perform quick re-analysis in these cases, the analysis time should be significantly shorter when a full analysis in Unity is not required.

The usability testing uses numerous real-world Unity games, miscellaneous unexpected errors, bugs, and general concerns are recorded to improve the UI, UX, or extraction results. Note that this portion of testing does not produce measurable numerical results, instead it is designed to capture unexpected difficulties occurring during the use of the entire system. 

### *B. Testing Results*

Testing on the controlled Unity game yielded 100% extraction rate, with all 71 dependencies being successfully exported in the correct format in the three output .json files.

Testing Unity games yielded an extraction speed of 9s-114s for full analysis, in the event of a C# script edit, re-analysis of modified code takes 3s-4.5s, with unmodified portions of the game successfully skipped. Analysis of unchanged games finishes in 0.1s since the results from the previous extraction can be reused.

Usability testing with 20 real-world Unity games revealed several problems with the initial platform implementation, firstly, real games can sometimes contain more than 20,000 asset and code nodes. This makes in-depth inspection difficult, since only a searching function was put in place, developers cannot reliably find problematic nodes. Secondly, browsing extraction data revealed that the majority of nodes in real games are unconnected, these independent nodes are mostly irrelevant to users of the tool, because the platform was designed to visualize dependency nodes. Thirdly, real-world testing revealed that developers often use Unity editor packages to assist in game development, but these scripts only exist within the editor, and are not part of the playable game. This part of testing revealed that more filtering options need to be added to make the platform easier to use, hiding irrelevant information from being displayed.

### *C. Interpretation of Results Against Requirements, Discrepancies & Limitations*

The accuracy testing with our controlled Unity game appears successful at first glance, every dependency relationship was extracted by the platform, indicating a valid result. However, the test does not necessarily correlate to accuracy in real Unity games. Theory suggests that testing a known game with documented dependencies is a good way to examine accuracy, however this logic collapses when we consider that the game was designed with the extractor in mind. In other words, the team has designed a perfect test subject to use within the platform, and obviously this kind of testing would be accurate, since it only contains dependencies that we know the dependency extractor is designed to detect. This effectively means that a kind of circular logic was created by designing the controlled Unity game, and that the platform was designed to fulfill a set of tests which are designed to suit the platform itself, and not to verify a kind of ground-truth in game.  
This method of testing fails to consider that there may or may not be obscure ways developers may connect code and assets in real Unity games, even though various dependency types are proven to be detectable, the user of the platform will be completely unaware if something flies under the radar.

Efficiency analysis was deemed successful, considering the platform is proven to detect partial changes to the project, and only re-analyze the modified portions, thus saving time and avoiding full analysis again when the majority of the game remains unchanged. The 0.1s output time for unchanged games also prove that the platform is able to save previous graphs and re-use them to save time.

Usability testing results inspired significant additions to the final platform, although the results were not numerical, the inconveniences that were encountered pushed the team to add more filtering options to the final platform. This includes a way to hide all unconnected nodes, and a package manager option where the user can hide all nodes associated with certain packages, such as those only used for development purposes. Additionally, nodes related to the asset dependency extractor Unity plugin were hidden automatically.

### *D. Conclusion About Testing & Limitations and Potential Improvements*

The three testing phases reveal that the platform is successful in extracting most static dependency types in Unity games, however it’s difficult to conclude whether or not the results are 100% accurate, as there is no way to obtain a set of ground-truth dependencies for a given real-world game. Testing with a known and controlled game yields satisfactory results, however the effectiveness of this remains questionable, because the controlled game is designed to match the capabilities of the extractor, it’s difficult to say if it actually covers all possible dependency cases. Possible improvements could improve alternative ways to detect the access of certain assets and scripts within memory and device storage, this could also contribute to finding dynamic runtime dependencies, however implementation of this will be exponentially more difficult.

The usability testing has yielded meaningful results, UI/UX features were added based on real-world use of the platform. Future improvements could involve testing even more Unity games, further refining the user experience and making the platform more customizable for different use-cases.

## X. IMPACT ON SOCIETY AND THE ENVIRONMENT

As mentioned above, the system is software-based, however, it has environmental and societal implications through its development, use, and hardware.

From an environmental perspective, the project has both negative and positive impacts. On the negative side, collecting, storing, and analyzing open-source game datasets require servers and computers that consume electricity, which may come from non-renewable sources. In addition, the hardware used for the tool, including laptops and servers, relies on rare earth minerals and other non-renewable materials during manufacturing. The environmental impact of this hardware also extends throughout its lifecycle, from raw material extraction, manufacturing, and transportation to its eventual disposal or recycling. However, the final platform operates locally and does not require dedicated cloud infrastructure or specialized hardware for its analysis. Because this project develops a visualization tool, its continued use may also increase energy consumption. On the positive side, this system may also have indirect environmental benefits. Compared with manual dependency analysis, it may reduce repeated work and longer processing times, partly offsetting its environmental cost. This effect could be even more pronounced if a large-scale industrial system were considered.  It may also improve game development and debugging by clarifying code-asset dependencies, reducing redundant assets and unnecessary storage. Over time, this may reduce computational needs, lower energy use, and support more sustainable software engineering practices. During this project, several optimizations were implemented to reduce unnecessary computational work, including caching previously generated dependency graphs, reusing analysis results at the assembly level, and performing parallel code analysis. Furthermore, the platform displays focused subgraphs rather than rendering the entire dependency graph at once, limiting unnecessary rendering operations. Over time, these improvements may reduce computational needs, lower energy use, and support more sustainable software engineering practices. 

From a safety and risk perspective, there are technical risks linked to the reliability of the tool. The correctness of the visualization system is critical, otherwise, it may produce incorrect or misleading representations of dependencies. This could lead developers to make poor design decisions, potentially affecting the overall architecture of the game. Even a single bug may propagate errors, increase costs, and extend development and debugging time. Ensuring the accuracy and robustness of the tool is therefore essential to minimize these impacts on users and to maintain reliable software development practices. To reduce these risks, the final platform provides diagnostic information, source locations where available, and the possibility of rebuilding dependency graphs. Since static analysis cannot detect all runtime dependencies, the limitations of the analysis are explicitly documented to prevent users from interpreting incomplete results as exhaustive. In addition, the platform requires explicit user consent before installing the Unity exporter package, ensuring that developers retain control over modifications to their projects. The team also faces risks while working on this project. Handling datasets from open-source games requires care with licensing and copyright laws, as mistakes could cause legal or ethical issues. Developing a complex visualization tool may also lead to technical problems or delays. The project must also follow good practices, such as accessibility and professional standards, to meet technical and ethical requirements.

From a societal perspective, the project has positive and negative effects. It aims to improve video game development by clarifying the relationships between code and assets. This helps developers better understand complex systems and work more efficiently by reducing debugging, analysis, and development time. As a result, it can lower development costs and improve the player experience by improving video game quality. Because the tool is open-source, it can benefit developers worldwide, especially small independent studios with limited access to commercial tools. It can also support education by helping students and new developers better understand code-asset interactions and encouraging learning and knowledge sharing. In addition, the graphical user interface makes dependency analysis more accessible to users with different technical backgrounds, including programmers, artists, and game designers, without requiring extensive programming knowledge or command-line experience. By providing a common visualization of code and asset relationships, the platform may also improve communication and collaboration between these different disciplines.However, the project may also have negative societal effects because the dataset can be biased. By focusing on recent and popular Unity games, it excludes other engines and less popular projects, which may limit the generalizability of the results. In addition, reliance on automated visualization tools may reduce developers’ own critical analysis, so human oversight remains important.

In conclusion, this project has both environmental and societal impacts. It involves energy use, dependence on non-renewable hardware resources, and possible technical or ethical risks, but it can also improve developer productivity, support efficient game development, and software quality. The engineering decisions implemented throughout the project demonstrate efforts to reduce unnecessary resource consumption, improve accessibility, ensure transparency, and protect user autonomy. Recognizing both sides is important to ensure that the system is developed and used responsibly.

## XI. ENGINEERING ECONOMICS AND PROJECT MANAGEMENT

### *A. Engineering Economics*

#### *1\) Development Costs and Resource Utilization*

The development of CADEX incurred no direct monetary expenses. All team members used their personal computers, and the software tools and development environments required for the project were available at no additional cost. A database of existing open-source Unity games was also established using publicly available GitHub repositories, providing access to testing resources without acquisition costs.

The primary cost of the project was therefore the time invested by the six team members. Depending on the development phase, each member dedicated approximately five to nine hours per week to research, implementation, debugging, testing, documentation, and project coordination.

#### *2\) Economic Feasibility and Cost-Benefit Analysis*

CADEX was designed to provide an accessible solution for dependency analysis without requiring specialized hardware or dedicated infrastructure. Its public GitHub repository further facilitates access to the tool and enables future contributions.

From an economic perspective, CADEX has the potential to reduce the time developers spend manually investigating dependencies, understanding unfamiliar projects, and assessing the consequences of code or asset modifications. These benefits could translate into reduced debugging and maintenance efforts, although the associated time savings were not quantitatively measured within the scope of this project.

The use of static analysis represents an important trade-off between implementation complexity, computational requirements, and dependency coverage. While this approach avoids the additional infrastructure and execution requirements associated with runtime analysis, it cannot guarantee the detection of all dynamic relationships.

#### *3\) Deployment and Maintenance Costs*

Since CADEX operates locally and is available through a public repository, its deployment does not require dedicated servers or recurring infrastructure expenses. Future maintenance costs would primarily involve development time for bug fixes, compatibility with newer Unity versions, dependency updates, and improvements to extraction accuracy and visualization capabilities.

### *B. Project Management*

#### *1\) Work Breakdown Structure and Resource Allocation*

The project was divided into several interconnected work packages. The initial phase focused on investigating existing research and dependency analysis approaches, followed by the construction of a database of open-source Unity games. Development then progressed through asset-to-asset extraction, code-to-code extraction, code-asset dependency extraction, graph integration, and visualization. Testing was conducted throughout these stages rather than being reserved for the final phase.

Tasks were distributed according to the technical and organizational responsibilities of each team member, as summarized in Table 11.

**TABLE 11. PROJECT RESOURCE ALLOCATION**

| Team member(s) | Primary responsibilities |
| ----- | ----- |
| Alexander, Youssef | Tool development and dependency extraction |
| Ray | Testing and validation |
| Maëlle | Project management, testing, and visualization research |
| Samia | Project management, testing, and team coordination |
| Bora | Testing and graph visualization implementation |

This distribution enabled parallel development while maintaining collaboration between implementation, testing, and visualization activities.

#### *2\) Project Schedule and Milestone Management*

The team adopted an iterative project management approach based on two-week development cycles. GitHub issues were created at the beginning of each cycle to define tasks and expected deliverables.

During the second semester, internal team meetings were held weekly to review individual progress, discuss technical findings, identify obstacles, and coordinate the work required before the next meeting with the project supervisors. Supervisor meetings were scheduled every two weeks, with additional internal meetings organized when necessary to finalize deliverables before presenting them.

The initial research phase required a substantial time investment due to the complexity of code-asset relationships and the need to investigate suitable extraction methodologies. Nevertheless, the team successfully met its agreed-upon milestones throughout the project.

Although academic commitments, including midterm examinations, occasionally required meetings to be postponed, these scheduling adjustments did not prevent the team from completing the deliverables agreed upon with the supervisors.

#### *3\) Risk Management and Corrective Actions*

One of the most significant challenges encountered during the project was establishing a reliable validation methodology. The existing Unity projects collected in the database contained tens of thousands of nodes, making exhaustive manual verification of their dependency graphs impractical.

To address this challenge, the team developed controlled Unity projects containing known dependencies. A documented ground truth was established to track the expected relationships and compare them against the extracted results. This approach made systematic verification possible while reducing the time required for manual testing.

However, controlled projects do not fully reproduce the complexity of real-world games. Although successful extraction on smaller projects provides evidence of the correctness of the implemented mechanisms, it does not guarantee equivalent accuracy across all larger projects. The use of Roslyn provides an established foundation for C# static analysis, but dynamic references remain an inherent limitation of the overall approach.

Another technical challenge involved compilation manifest issues encountered when analyzing existing Unity projects. These issues required additional investigation and debugging to improve the reliability of the code extraction pipeline.

By conducting testing throughout development and documenting known limitations, the team was able to identify problems progressively and implement corrective actions without compromising the main project objectives.

#### *4\) Communication and Coordination*

GitHub served as the primary platform for version control, task tracking, and collaborative development. Discord was used for internal communication and team meetings, while meetings with the project supervisors were conducted through Zoom.

Project management activities included defining deliverables, monitoring task completion, coordinating meetings, adjusting priorities, and preparing progress updates for the supervisors. The combination of weekly internal meetings, biweekly supervisor feedback, and GitHub issue tracking provided a structured yet flexible framework that allowed the team to accommodate academic commitments while maintaining consistent progress toward the final deliverables.

## XII. TEAMWORK

## *A. Individual Contributions*

Throughout the two semesters, tasks were distributed among the six team members according to their skills, interests and the needs of the project. Although each member had specific responsibilities, several tasks required collaboration between members, particularly during the integration and testing of the final platform. Table XII.A.1 summarizes the main contributions and associated deliverables of each team member.

Table XII.A.1. Individual contributions and associated deliverables.

| Team member | Roles and responsibilities | Specific contributions | Associated deliverables |
| ----- | ----- | ----- | ----- |
| Samia | Project management, research, testing and team coordination | Research on existing approaches, collection of Unity projects, task coordination, progress monitoring and testing | Unity game database, project planning, and testing results |
| Maëlle | Platform development, visualization research, testing and project management | Investigation of visualization approaches, development and integration of the user interface, integration of the Code-Asset Graph, implementation of the user consent mechanism, manual testing and project coordination | CADEX user interface, interactive graph visualization, consent and safety features, progress reports |
| Youssef | Software development, dependency extraction and backend integration | Development of extraction tools and the Analysis API, analysis optimization, caching, reliability improvements and technical documentation | Analysis API, optimized analysis pipeline and technical documentation |
| Alexander | Technical research and dependency extraction | Investigation of Unity asset structures, development of dependency extraction mechanisms and identification of relationships between code and assets | Dependency extractors, code-asset linking and technical documentation |
| Ray | Testing and validation | Development of controlled testing scenarios, verification of extracted dependencies, testing on existing Unity games and identification of usability issues | Controlled Unity test project, validation results and usability feedback |
| Bora | Graph engine development, system architecture and testing | Implementation of graph structures and dependency queries, graph visualization integration and validation of graph behavior | GraphEngine, dependency and impact queries, system architecture and visualization components |

## *B. Collaboration and Effectiveness*

Throughout the project, we worked on different components in parallel while regularly discussing our progress and technical decisions as a team. This was particularly important because the different parts of our system were closely connected. For example, the development of the platform depended on the results produced by the extractors, the GraphEngine and the Analysis API.

Regular internal meetings allowed us to share our findings, discuss possible solutions and adjust our priorities when needed. GitHub also helped us review each other's work and integrate changes into the project. Testing required collaboration between members, as issues identified in one component often required modifications in another.

One of the main challenges was coordinating the integration of components that were developed separately while managing our other academic commitments. Regular communication and a flexible distribution of tasks helped us address these difficulties. However, defining some of the interfaces between components earlier in the project and introducing more integration tests from the beginning could have made the final integration easier.

Overall, this project helped us develop both our technical and teamwork skills. We learned to work with different approaches, explain our technical decisions, share knowledge and consider how our individual work could affect the rest of the system. Working together over two semesters also helped us understand the importance of communication and coordination when developing a complex software application.

## XIII. CONCLUSION

This project results in a free and open-source tool capable of scanning and visualizing three types of dependencies within Unity games, this includes asset-asset, code-code, and code-asset. The tool also shows the impact of changes before modifications are committed to a node. The current release supports static analysis with provable results as indicated by testing with a controlled Unity project, implementing 71 dependencies, all of which are detectable by the platform. Unresolved and uncertain dependencies are documented in diagnostics, and a caching feature was also implemented to reuse and update previously generated results. Most functional requirements of this project were met. Unfortunately, the accuracy of the dependency extractor cannot be 100% verified on real-world games, this is because ground-truth generation of dependency information is difficult, we can only conclude that the exported results make sense, but further investigation is needed to ensure 100% accuracy.

To accommodate non-functional requirements, the platform was designed to have re-usable modules such as the visualization platform, features were added to improve performance and readability, and the project was tested to work successfully on 20+ real-world Unity games to verify its reliability, and to eliminate any bugs or usability issues.

Throughout development, the engineering process was modified to accommodate various concerns such as the resulting impact on society, the environment, as well as problems pertaining to engineering economics and team collaboration & management. The dependency viewer platform was computationally optimized to improve efficiency, resulting in less environmental consequences, as well as making the tool more accessible for those with weaker computers or development platforms. The safety and societal consequences were also explored, the capabilities, limitations, and correctness of the platform was verified and clearly stated in documentation. The team also acknowledges that the open-source tool can have positive and negative impacts.

The economic impact of the project was determined to be of low significance, considering this is a software platform, no real economic commitment was made, other than time investment into developing the product. Additionally, future distribution and maintaining of the project will also be low cost considering this.

## XIV. REFERENCES

[1] Unity Technologies, “AssetDatabase,” *Unity Scripting API*, version 2022.3. [Online]. Available: https\://docs.unity3d.com/2022.3/Documentation/ScriptReference/AssetDatabase.html. Accessed: Dec. 7, 2026.

[2] Unity Technologies, “Script serialization,” *Unity Manual*, version 2022.3. [Online]. Available: https\://docs.unity3d.com/2022.3/Documentation/Manual/script-Serialization.html. Accessed: Dec. 7, 2026.

[3] Unity Technologies, “Asset workflow,” *Unity Manual*, version 2022.3. [Online]. Available: https\://docs.unity3d.com/2022.3/Documentation/Manual/AssetWorkflow.html. Accessed: Dec. 7, 2026.

[4] Unity Technologies, “UnityYAML,” *Unity Manual*, version 2022.3. [Online]. Available: https\://docs.unity3d.com/2022.3/Documentation/Manual/UnityYAML.html. Accessed: Dec. 7, 2026.

[5] Microsoft, “The .NET Compiler Platform SDK (Roslyn APIs),” *Microsoft Learn*. [Online]. Available: https\://learn.microsoft.com/en-us/dotnet/csharp/roslyn-sdk/. Accessed: Dec. 6, 2026.

[6] G. Sun, M. Meidani, S. Habchi, M. Nayrolles, and S. McIntosh, “Code impact beyond disciplinary boundaries: Constructing a multidisciplinary dependency graph and analyzing cross-boundary impact,” in *Proc. 46th Int. Conf. Softw. Eng.: Softw. Eng. in Practice (ICSE-SEIP)*, Lisbon, Portugal, 2024, pp. 122–133, doi: 10.1145/3639477.3639726.

[7] M. Nottingham, E. Wilde, and S. Dalal, “Problem details for HTTP APIs,” IETF, RFC 9457, Jul. 2023. [Online]. Available: https\://www.rfc-editor.org/rfc/rfc9457. Accessed: Dec. 6, 2026.

[8] Avalonia, “Avalonia documentation.” [Online]. Available: https\://docs.avaloniaui.net/. Accessed: Dec. 6, 2026.

[9] M. Franz, C. T. Lopes, G. Huck, Y. Dong, O. Sumer, and G. D. Bader, “Cytoscape.js: A graph theory library for visualisation and analysis,” *Bioinformatics*, vol. 32, no. 2, pp. 309–311, 2016, doi: 10.1093/bioinformatics/btv557.

## XV. APPENDIX
