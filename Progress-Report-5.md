# Visualizing Code-Asset Dependencies in Video Games: Progress Report 5

**Group DP-07** | **Course:** ECSE 458N2 (Fall 2026) | **Faculty of Engineering, McGill University**  
**Advisors:** Prof. Lili Wei (McGill University), Prof. Nimmi Weeraddana (University of Calgary)

---

## Meetings

### Group Meetings

- **October 20th:** Group meeting to review each member’s progress, discuss the current status of the different project components, and assign the next tasks for the upcoming sprint.

### Advisor Meetings

- **October 28th:** Meeting to present our latest progress on code extractor testing, merged graph implementation, and visualization research. We discussed the next steps for the final platform and received feedback and guidance.

---

## Status and Developments

Since Progress Report #4, our team has made significant progress in developing and integrating the project's core components.

We tested the code-to-code dependency extractor on controlled Unity projects and real games to identify extraction inconsistencies and limitations, particularly in detecting dynamic dependencies. Based on these findings, we improved detection coverage by handling edge cases and missed references uncovered during testing. We also had advancements with the merged graph implementation by implementing code-to-asset linking, we developed a local API to streamline graph generation, and centralized project documentation in a searchable DocFX site.

The main technical challenges involved detecting indirect dependencies, handling inconsistencies in Unity-generated file paths, and finding an effective way to visualize large, complex graphs.

In parallel, we researched different graph visualization approaches and potential frameworks for the final application. Avalonia emerged as a possible option, although its suitability for a web-based application remains uncertain. Further investigation is needed before making a final technology decision.

Overall, our work has increasingly focused on integration, validation, and preparing for the visualization phase.

## Progress and Next Steps

| Task | Responsible Students | Progress since Report #4 | Next Expected Outcome |
|---|---|---|---|
| Merged Graph Implementation | Alexander & Youssef | Opened pull request for code-to-asset dependency exporter, added API & documentation | Finalize and integrate the merged graph implementation, complete API validation, and ensure the backend is ready for the final platform. |
| Visualization Framework Brainstorming & Research | Bora & Maëlle | Finished prototype visualization platform, researched solutions for final UI framework and investigated ways to make the graph more readable & cleaner | Finalize the frontend architecture and begin integrating the selected visualization approach into the final platform. |
| Code Graph Extractor Testing & Validation | Ray & Samia | Tested the code on a custom, known Unity project, as well as real world complex Unity games to find bugs, extraction inconsistencies | Resolved the main identified issues and completed validation on representative Unity projects to confirm readiness for final integration. |

### Changes to the Plan

The overall project objectives remain unchanged, but the frontend approach is still being reassessed. We are currently comparing a fully web-based platform with an Avalonia desktop application, as both could support our final visualization needs. We are also considering how complex we want the application to be, since some code-to-asset relationships involve assets created or selected while the game is running and cannot be determined with certainty through static analysis alone.

---

## Professionalism: Responsibilities of the Engineer

Progress report 2 highlighted several professional responsibilities:

- Protecting the public and its interests by developing reliable, maintainable, secure, and transparent software. Reducing software flaws and inefficiencies.
- Respect intellectual property rights, ensuring games’ source code is obtained legally and used appropriately.
- Maintaining research integrity and honesty, documenting testing and implementation methods, be realistic about the project’s capabilities.
- Follow the team contract and responsibilities that were agreed upon, distribute tasks fairly amongst team members, maintain open communication.

### Individual Reflections

**Ray:**

The current development stage of the project mainly involves testing, validation, and refining the current code to get closer to the final objective. The tests must be structured to account for many distinct data points (in this case, a number of games with different code structures and asset relationship styles), this ensures the project works well with most existing Unity games, making it a near-universal tool which benefits the interests of all Unity game developers. This remains necessary and even more games of varying scales and styles will be tested in the future to ensure proper compatibility of our platform.

**Maëlle:**

A key professional responsibility at this stage is being aware of our technical limits and taking responsibility for the decisions we make. During the project, I realized that we should not choose a technical solution too quickly without fully understanding its limits. For example, when comparing different options for the final platform, we need to check their performance, scalability, and how well they fit with our current system. Asking for feedback from our advisors and comparing different solutions helps us make better decisions. Going forward, we also need to stay clear about what has been tested and what is still uncertain.

**Alexander:**

An important professional responsibility is to properly evaluate all possible options for solving a problem, instead of simply choosing the first or easiest one. While working on the project, I realized that it is necessary to evaluate and properly analyse the various upsides and downsides of each implementation possibility in order to choose as a team the option that best matches the needs of our project. In order to fulfill this professional responsibility, we evaluated as a team the various options and frameworks we could use in order to create a responsive and modern UI for the system, as well as decide whether to keep the backend logic bundled with the UI or separated.

**Youssef:**

My main professional responsibility is to give users reliable information about the relationships our tool displays. Testing showed me that some links can be identified from saved project files, while others depend on what happens during gameplay. If we present uncertain results as complete, developers could remove a file that their game still needs. This reinforced the importance of being honest about the tool’s limits. I have added checks and documentation so users can distinguish identified relationships from possible ones. I will continue testing on different projects and documenting missing cases to help users make informed decisions and avoid preventable errors.

**Samia:**

An important professional responsibility at this stage is ensuring proper testing and validation before considering our tool reliable. Through extensive testing on a controlled Unity project, I realized that detecting dependencies is not always straightforward, especially when relationships are established dynamically at runtime. This experience reinforced the importance of not assuming that successful tests mean the extractor covers every possible case. To address this, I created test scenarios with known dependencies, compared expected and actual results, and worked on improving the detection of missing relationships. Moving forward, further testing and clear documentation of remaining limitations will be essential to ensure developers can trust and correctly interpret our tool's results.

**Bora:**

At this stage, one of our responsibilities is to ensure reliability and risk management. Our graph engine needs to correctly identify direct and indirect dependencies. An incorrect or missing relationship could cause users to underestimate the results of editing or deleting a certain part of their code or assets. During development, I have realized that small errors in graph construction or dependency trees can affect the reliability of the whole system. This experience showed the importance of identifying potential risks early. To reduce these risks, I have implemented unit tests, dependency validation, and a cycle detector. We still need to test on a larger variety of projects to identify limitations.