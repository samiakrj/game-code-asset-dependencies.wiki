# Visualizing Code-Asset Dependencies in Video Games: Progress Report 3

**Group DP-07** | **Course:** ECSE 458N1 (Winter 2026) | **Faculty of Engineering, McGill University**  
**Advisors:** Prof. Lili Wei (McGill University), Prof. Nimmi Weeraddana (University of Calgary)

---

## Meetings 

### Group Meetings
- **March 9th:** Discussed each team member’s data collection, as well as the future steps and meeting preparation. 
- **March 24th:** Compared and discussed the game analyses, prepared for the meeting, and discussed the approach for the future steps. 

### Advisor Meetings
- **March 10th:** Meeting focused on refining the timeline for the rest of the semester, and discussing Unity’s project structure, asset referencing, and the next approach for analysis and selection.
- **March 24th:** Meeting focused on revisiting progress since March 10, justifying the choice of Unity, discussing the research article on dependencies between source code and non-source-code assets, presenting Unity analysis scripts and a game analysis demo, and defining the next steps.

---
 
*Friday March 26th, 2026*
 
## Recent Progress 

Since the previous report, the project has significantly progressed from the initial data collection phase to a more focused analysis stage. We created a dataset of open-source games, with each team member collecting approximately 20 games. We recorded key attributes such as engine, language, date of last update, number of GitHub stars, and other useful information in a document.

After that, we created a smaller subset to analyse manually. For it, we chose only Unity games, excluded repositories whose last update was before 2024, and removed repositories with fewer than 100 GitHub stars. This helped us focus on games that were more active and more relevant for our project.

We each performed an analysis on 1 game to understand how the projects were structured and how code references assets, and realized that it was going to be very long, especially if the subset increased. We then came up with the first version of the Unity Analysis Scripts, which helped us analyze asset references and organize the results in a more efficient way.

## Future Plans

We will validate and refine our Unity analysis scripts by comparing script results with our manual analysis. One team member will also begin studying a research paper provided by our supervisor to adapt its code-asset link analysis method, which will involve searching for existing Unity dependency tools or developing our own.

For the next advisor meeting, we are also going to prepare a better presentation of the scripts in order to explain how the program works and how it gets its outputs, instead of only showing the results, in order to get more feedback on our approach.

We will also continue our analysis by studying more games in order to build an analyzed dataset of around 100 open-source games and better identify common asset referencing patterns.

In addition, we will have to develop a taxonomy to categorize asset types and their code referencing patterns. For that, we will look at some papers provided by our advisor about asset categorization, which could be very helpful for our understanding. 

Finally, we are going to prepare the mid-project report due on April 17th, with a first draft that our advisor can review so that we have time to improve it before the final submission.

### Possible Timeline 

- **March 24 – March 31:** Validate and refine the Unity analysis scripts, compare script outputs with manual analysis, and improve understanding of how results are extracted.
- **March 31 – April 7:** Prepare a clearer presentation of the scripts for the advisor meeting and continue analyzing additional games.
- **April 7 – April 14:** Expand the analyzed dataset, explore different game genres, and begin developing a taxonomy of asset types and referencing patterns.
- **April 14 – April 17:** Draft, revise, and finalize the mid-project report.

---

## Ethics and Equity

One ethical dilemma that we encountered was bias in the dataset that we are building to use for the analysis. When searching for candidate games, we noticed that the popularity (number of stars) of a project was directly linked to its quality, which if we systematically filtered games by this could lead us to excluding less popular titles. To address this, we decided to manually search for less popular games that still met high coding standards, but the dataset remains biased towards higher-download-count titles. In addition, another bias in our dataset is that more than 50% of the games consist of titles developed with Unity. This was more difficult to address, as we found more Unity titles than Unreal/Godot. We also found a large number of games developed without the 3 main engines; including too many of those in the dataset would make the project more difficult to develop, as it would have to consider every possible way of linking assets and code. Due to this, we decided to keep the Unity games as a high number in our dataset, due to it having a more standardized approach to code-asset linking.

Another possible dilemma that we found, relating especially to the domain of software engineering, is that of accessibility. A company might want to get their product into the market as fast as possible, but by doing this might not think about how for example people with vision or mobility troubles might be unable to use their software, so they would have to choose whether they want to delay their product and risk getting beat by a potential competitor, or alienate a part of their potential userbase. In addition, not following accessibility standards can lead to fines. In our view, this highlights that ethical engineering isn't just about the technical code, but also about ensuring that the final product remains inclusive and does not prioritize market speed over the basic needs of a diverse user base.