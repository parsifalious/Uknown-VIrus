Unknown Virus scenraio

1. What was done

Created and added a custom nine-phase scenario for DPG Simulator called Unknown Virus. It starts with the outbreak of an unknown respiratory illness in December 2019 and continues with the difficulties of the COVID-19 research response. The player is responsible for the fictional BioHope Research and the creation of an open digital platform, OpenVax, to share research information and facilitate responsible collaboration around vaccines. The emphasis is on digital public infrastructure, rather than the manufacturing or approval of a vaccine.

The scenario includes 36 new projects (P36–P71), with four projects in each of nine phases, and nine new narrative events (E46–E54), one for each phase. It is associated with SDG 3: Good Health and Well-being. The starting in-game money is 1800. I also included English language project titles and descriptions, event narratives, choices, and outcomes. The scenario will appear in the game menu as Unknown Virus.

2. How it has been designed and implemented

I read through the provided scenario config and CSV data structures and decided not to modify the game engine but to stick with the existing data-driven format. The scenario configuration is located in Data/Scenarios/Scenario_UnknownVirus.txt. The existing configuration fields of the game are used for its `PhaseProjects` and `ScenarioEvents` fields, with the nine event IDs assigned to them, and the four project IDs assigned to its `PhaseProjects` field.

The values for the projects were added to Data/Projects.csv, their English titles and descriptions were added to Data/en/Projects.csv. The following data were added to Data/Events.csv: event phases, triggers, choice outcomes, and parameter changes. English event titles, descriptions, choices, and result texts were added to Data/en/Events.csv. The scenario is stored in the file `Data/en/Scenarios.csv` under the ID 6 and the filename `Scenario_UnknownVirus.txt`. Existing records were kept.

A new event is linked to a new phase and the same scheduling fields are used as in the previous events: FromStart=TRUE and Day=15. Each event offers two options and utilizes existing game parameters such as the money and research/market insight values. I did not add new game code or new syntax for event-condition.

3. Why these design and logic choices were made

COVID-19 research response offers a familiar historical context for making decisions under uncertainty, working together, allocating resources, interpreting evidence, and building trust. The player is not directly producing a medical product, but rather OpenVax is a Digital Public Good, providing research supporting information and tools to be more openly available. This contributes to the health-related SDG 3.

The nine phases range from early outbreak investigation and sequence sharing to research coordination, pandemic-scale operations, funding pressures, trial-data privacy, safety signals, evidence review, and equitable access. Four projects per phase means a steady workload and the player can focus on technical development, usability, adoption, and governance. Choices of events involve compromises between short-term resources and long-term openness/privacy/credibility. The events are not based on calendar dates as the game is phase/day scheduled.

The game has six staff specializations: Management, Development, Design, Product, Marketing, and QA, but only 5 are observed. The scenario does not require the use of all six roles. The suggested role assignments are only planning guidance and no new staff mechanics were added.

4. Individual contribution

All of this project is solo work and I chose and edited the scenario concept, checked the proposed nine-phase scenario plot, coordinated the incorporation of scenario data into the game, placed the scenario files, corrected the scenario title displayed, and ensured the scenario was found in the game. I also asked for and examined structural checks of the scenario data, and created submission materials using AI support. There were no other members of the student team.

 . AI tools: how and why they were used

I have used OpenAI ChatGPT a lot as a development assistant. It assisted in outlining the scenario and its 9 phases, wrote the English description for 36 projects and 9 events, suggested the two event selection options and their story consequences, created and edited the scenario files in CSV/JSON format, explained how to install the data files and update the scenario title, reviewed the provided files for missing IDs, references, and formatting issues, and wrote and edited this report.

The AI-generated content was not used to replace the manual authorship of each line of the text, but rather as a starting point and technical assistance. Finalized the topic and integration, installed the scenario in the game, and fixed the title of the menu. The report explicitly states that AI has been used for assistance.

6. Validation and limitations

Structural validation showed that there are 36 unique project IDs, 9 unique event IDs, that these IDs are present in the gameplay CSV files and the English-language text CSV files, and that the scenario JSON parses. English scenario registry contains the title and scenario filename. The situation was noticed in the game's menu following the correction of the title.

A full 9-phase playthrough was not done. Hence, end-to-end balance, running engine event display timing and successful completion of each phase are not guaranteed. The text for the scenarios was written in English, but it was not fully translated into other supported languages. The compiled engine and code in the outside of `Data` were not changed.