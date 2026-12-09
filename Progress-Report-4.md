# Visualizing Code-Asset Dependencies in Video Games: Progress Report 4

**Group DP-07** | **Course:** ECSE 458N2 (Fall 2026) | **Faculty of Engineering, McGill University**  
**Advisors:** Prof. Lili Wei (McGill University), Prof. Nimmi Weeraddana (University of Calgary)

---

## Meetings

### Group Meetings

- **September 16th:** First group meeting to recap where we are and prepare the mid-project presentation.
- **September 23rd:** Split the tasks for the first sprint for the code–graph extraction, visualization, and testing.
- **September 30th:** Mid-sprint meeting to review what has been completed and what still needs to be done.

### Advisor Meetings

- **September 9th:** Meeting with Prof. Weeraddana and Byron Chen (PhD student mentor) to discuss the mid-project presentation, our current progress, future plans, and a mock presentation to get feedback for the real presentation.
- **September 30th:** Meeting with the advisors Prof. Wei and Prof. Weeraddana. We discussed the current progress so far and presented our revised timeline and strategy. We also showcased our work for the first part of our revised timeline, and took some feedback and suggestions from the supervisors.

---

## Recent Progress

At the end of the first semester, we had completed the extraction and visualization of dependencies between non-code Unity assets. The main remaining work was to add code-to-code and code-to-asset dependencies, combine the different dependency graphs into one system, improve the visualization for large projects, and expand testing to more complex Unity projects.

Since resuming the project, we have focused on building the Code Graph. The goal of this task is to create a graph of dependencies between source code files using Roslyn, Microsoft's C# compiler platform. We combined this with an addition to the Unity Editor extension from the first half of the project to extract information about how Unity compiles the project, as we found that simply relying on Roslyn led to missed relationships. Combining these two systems allows us to produce a more complete graph of the codebase.

We also started planning how to improve the user interface for our project to keep it easy to use. Even with only the asset dependency graph, we found that it was difficult to navigate a graph with thousands of nodes.

Finally, we started working on automated tests using GitHub Actions, which will test the results on small projects where we can easily trace the dependencies by hand. For larger projects, manually verifying every dependency becomes impractical, so we will focus on representative tests and validation on real-world projects.

## Feedback & Adjustments

Feedback from the mid-project presentation focused mainly on future plans and how the components of the project would come together. Specifically, advice was given to improve the customizability and readability of the code and asset graphs, and to find an efficient and readable way to combine them into a single platform. This requires considerations in UI design as well as search and filtering logic, which will allow users to specify the complexity of the output visualization. At our September 30 meeting, our advisors also noted that achieving a 100% accurate dependency graph would be unrealistic, which shaped our approach to testing. Different projects and development practices may lead to different types of dependencies.

In response, we are prioritizing the integration of the Code Graph and Non-Code Asset Graph alongside improvements to the user interface and validation. We also made one scope adjustment: extending the system to a second engine such as Godot or Unreal is no longer a planned milestone and will only be explored if time permits. This lets us focus on completing and validating the full Unity pipeline.

## Learning & Reflection

One skill we need to develop is understanding how to effectively visualize large and complex dependency graphs while keeping them clear and easy to navigate. This is important because our tool must represent different types of dependencies without overwhelming users with too much information.

To develop this knowledge, we plan to explore different visualization techniques, and study how similar projects handle large, multi-level graphs made up of complex nodes and edges. Specifically, we are comparing layout approaches (layered vs. force-directed), grouping nodes into collapsible clusters (for example, by folder or asset type), and web libraries such as Cytoscape.js and D3.js. We will test these on our larger Unity projects and compare readability and performance.

A major part of this is understanding where visualization is most beneficial. For example, code-to-code dependencies might already be relatively familiar to developers through existing code navigation tools, whereas code-to-asset relationships may be more difficult to trace because Unity manages many asset references through its AssetDatabase and serialized metadata. Making these relationships visible could therefore provide particular value to developers.

This knowledge will directly influence our UI design and how complex or simple the end result should be. Rather than displaying every node at once, we aim to let users search for relevant elements, filter the types of dependencies shown, and focus on specific parts of the graph. We will use these approaches to make the tool more practical for navigating large projects.

## Plans for the Remainder of the Semester

For the next phase, we plan to merge the Code graph and Asset graph by building edges between code files and the assets they reference. We will use Roslyn to identify where these references occur, allowing us to connect code nodes to the corresponding asset nodes.

We also plan on designing a better UI, with helpful features such as search, filtering, and toggling which types of data to show. In parallel, we will continue validating the extractor on controlled and real-world Unity projects and address performance issues on larger projects. This phase may require additional learning in graph visualization and performance optimization.

Compared with the approach proposed at the end of the first semester, the overall objective remains the same, but our priority is now the completion, usability, and validation of the full Unity pipeline before considering expansion to another engine.

### 10-Week Plan

| Timeline | Objective | Description |
|---|---|---|
| Weeks 1–2 | Build the Code Graph | Roslyn-based C# dependency analysis |
| Weeks 3–5 | Connect code and assets | Resolve cross-boundary links and merge graphs |
| Weeks 6–7 | Improve the Visualization | Web viewer, search, filtering and impact analysis |
| Weeks 8–10 | Deliver and validate | Test on real projects and document limitations |