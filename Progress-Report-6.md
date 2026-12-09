# Visualizing Code-Asset Dependencies in Video Games: Progress Report 6

**Group DP-07** | **Course:** ECSE 458N2 (Fall 2026) | **Faculty of Engineering, McGill University**  
**Advisors:** Prof. Lili Wei (McGill University), Prof. Nimmi Weeraddana (University of Calgary)

---

## Meetings

### Group Meetings

- **November 4th:** We reviewed the latest progress on the platform and testing, shared the work completed since the previous update, and discussed the remaining changes and next steps for final integration.
- **November 24th:** We reviewed the final project status, confirmed the remaining work before completion, and discussed upcoming deadlines and organization for the poster, presentation, and final report.

### Advisor Meetings

- **November 11th:** Meeting to present the latest dependency extraction validation, the first Unity Dependency Explorer prototype, recent GraphEngine and dependency-analysis improvements, and possible optimization paths.
- **November 25th:** Meeting to present the final platform updates, demonstrate the new features, review testing and validation results, discuss remaining limitations, and address licensing, publishing, and product identity, as well as upcoming project deadlines.

---

*Thursday November 26th, 2026*

## Recent Progress

Since Progress Report #5, the project has moved into final integration. The Unity Dependency Explorer, built with Avalonia, now connects the Analysis API and all three graph engines in a single platform. Users can explore the Asset, Code, and Code-Asset graphs with search, focused views, transitive dependencies, impact sets, and interactive navigation. The platform also includes Git integration, allowing users to inspect uncommitted changes and track changes across commits. The Code-Asset engine preserves diagnostics and source locations. Additionally, the exporter package installation flow now requests explicit user consent before modifying a Unity project, with clear feedback when Unity needs to be closed before installation can proceed.

We also resolved issues related to graph validation, duplicate neighbors, asset-key resolution, and incomplete extraction results. We validated all three dependency types on custom Unity test projects and existing games. In one controlled project, all 71 expected relationships (23 asset-to-asset, 26 code-to-code, and 22 code-to-asset) were identified. Testing also revealed an issue in the Unity compilation manifest exporter, which was fixed.

Performance improvements started ahead of schedule and are currently under review. The tool now reuses saved graphs for unchanged projects and runs parallel Roslyn analysis without Unity when only C# files change. On LoadyDungeons, analysis takes 0.1 s for unchanged projects and 3–4.5 s after a C# edit, compared to 9–114 s for previous full runs. Since a single C# edit can affect dependencies across multiple files, results are reused at the assembly level rather than the file level.

## Future Plans

The remaining work focuses on finishing performance work, testing the integrated platform, cleanup, and documentation before the final submission.

| Task | Responsible | Expected Outcome | Timeline |
|---|---|---|---|
| Merge the caching and parallel analysis work. Record cold, no-change, and one-file-edit timings. | Youssef | Fast repeat analysis with measured results | Week of Nov 23 |
| Refine the Code-Asset visualization (labels, contrast) and verify diagnostics and source locations in the interface. | Maëlle, Bora | Users can see unresolved or uncertain references | Nov 23 – Dec 4 |
| Write a document of the dependency relationship types validated on our custom Unity games. | Alexander, Samia | A clear record of what the tool has been proven to detect | By Nov 30 |
| Test the integrated platform on more existing Unity games for accuracy, reliability, and performance. | Ray, Samia | Per-project results and a list of known limitations | Nov 30 – Dec 6 |
| Clean up code and documentation. Add a known-limitations section. | All members | Final submission ready | Before final submission |

### Plan Adjustments

The Code-Asset graph integration finished earlier than planned, so caching moved from investigation to implementation. We rejected per-file incremental rebuilds because they can produce wrong edges, and we reuse results per assembly instead. Partial asset rescans are deferred. We will add them only if the new timing measurements show that the Unity stage is still too slow.

---

## Ethical and Equity

### Youssef – Transparency of Saved and Static Results

- **Identification:** Cached graphs can become outdated, and static analysis misses runtime dependencies (such as dynamic string paths). This affects developers refactoring or deleting assets based on tool results.
- **Evaluation:** Mistaking an incomplete or stale graph for a complete one risks accidental deletion of active assets. The fast C#-only path also misses renamed serialized fields until a full run.
- **Actions:** The app now displays graph freshness, includes a Rebuild button, logs diagnostics for unresolved loads, and documents these limits.

### Alexander – Inclusion of Users with Different Technical Backgrounds

- **Identification:** Game teams include artists, designers, and students who manage assets without knowing C# or command-line tools.
- **Evaluation:** Requiring manual installs, terminal commands, or developer jargon excludes non-programmers.
- **Actions:** The Analysis API now auto-installs the Unity exporter, the desktop app uses a simple Browse and Analyze workflow, and guides rely on plain language and diagrams. Next, we will test the workflow with a non-programmer to get opinions on the setup and configuration.

### Maëlle – User Consent and Responsible Project Modification

- **Identification:** The analysis process may require adding an exporter package to a user’s Unity project. Modifying a developer’s project without their knowledge could affect their workflow and reduce trust in the tool.
- **Evaluation:** Silent installation could introduce unexpected files or changes, particularly in projects that are actively being developed or already contain a different exporter configuration.
- **Actions:** The platform was designed to request explicit permission before installing the required package. Users can cancel the operation without modifying their project. Existing installations are preserved rather than overwritten, and clear messages explain when Unity must be closed before setup can continue.

### Bora – Inclusion and Equity Across Different Operating Systems

- **Identification:** Different people and companies use different operating systems to work on their projects. Ensuring everyone can access our tool, regardless of their system, was important.
- **Evaluation:** This limitation can create financial and technical barriers, as users may need to change their operating system; in addition to the time spent on this change, it can also cause incompatibility with other tools they use.
- **Actions:** To address this issue, we have switched from WinForms to Avalonia, which can support multiple platforms. To ensure this inclusive user experience, we are minimizing platform-specific dependencies and testing our application on different operating systems.

### Samia – Transparency and Accountability in Dependency Analysis

- **Identification:** Static analysis cannot detect all dependencies in Unity projects, particularly those created dynamically at runtime. This limitation affects developers who rely on our tool.
- **Evaluation:** Without knowing these limitations, developers may assume that the graph represents all existing dependencies, leading to incorrect decisions when modifying or deleting code and assets.
- **Actions:** We tested the tool on custom Unity projects with known dependency relationships. We are documenting which relationships were successfully detected and which remain unsupported. This helps users understand the limitations of our tool and make informed decisions rather than relying entirely on the graph.

### Ray – Tool Accessibility Concerns for Varying Hardware Capabilities

- **Identification:** Unity is a free-to-use game engine so it could be used by various users including those with or without powerful computing hardware. It’s best to ensure every developer who uses the tool is able to actually run it.
- **Evaluation:** This means creating a platform that’s too computationally-intensive or power-hungry could create barriers for developers who have weaker computers. It can cause slow program execution, or cause the entire system to crash in the worst case scenario, causing developers to lose progress on their work.
- **Actions:** We aim to optimize the platform in terms of performance, ensuring low memory usage wherever possible, using efficient algorithms, and avoiding unnecessary visual features in the UI which could cause slowdowns on older systems.