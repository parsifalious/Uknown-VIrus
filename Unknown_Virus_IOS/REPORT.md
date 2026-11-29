# DPG Simulator - Unknown Virus

## 1. Project Overview

For my bonus assignment, I created a new scenario for DPG Simulator called **Unknown Virus**.

The story begins in December 2019, when an unknown virus starts spreading. The player manages a fictional company called BioHope Research. The company's goal is to develop OpenVax, an open digital platform that helps researchers share information and support vaccine development.

The scenario is related to Sustainable Development Goal 3 (Good Health and Well-being).

## 2. What I Created

I added a new scenario that includes:

- 9 game phases
- 36 new projects
- 9 new events
- Two choices for each event
- Different consequences based on the player's decisions

Each phase represents a different stage of the pandemic. The player faces challenges such as funding, data privacy, research cooperation, and public trust.

I wanted to make the scenario interesting and show how technology can help solve real-world problems.

## 3. Implementation

First, I explored the existing game files to understand how scenarios, projects, and events work.

Then, I created a new scenario configuration file and added new projects and events to the existing CSV files.

I worked with the following files:

- `Data/Scenarios/Scenario_UnknownVirus.txt`
- `Data/Projects.csv`
- `Data/Events.csv`
- `Data/en/Projects.csv`
- `Data/en/Events.csv`
- `Data/en/Scenarios.csv`

I connected the projects and events to the scenario phases. I also configured each event to appear on day 15 of its phase.

All changes were made inside the Data folder. I did not change the original game mechanics or engine.

## 4. Why I Chose This Scenario

I chose this topic because the pandemic showed how important technology and cooperation are during a global crisis.

I wanted players to understand that developing a digital product is not only about making money. It also involves making responsible decisions, protecting personal data, and helping people.

Some decisions may bring financial benefits, while others may be better for society. The player needs to find a balance between them.

## 5. Individual Contribution and AI Usage

I completed this project individually.

I chose the scenario topic, developed the main idea, worked with the game files, reviewed the content, and tested the scenario.

I used ChatGPT to help generate ideas, draft project and event descriptions, understand the file structure, and fix technical issues.

I reviewed and edited the English texts to make them clearer and more natural.

## 6. Testing and Results

After adding the scenario, I tested it in the game.

During testing, I found a problem with the Scenarios.csv file. Incorrect CSV formatting prevented the scenario from appearing in the game menu. After fixing the file, the scenario appeared correctly.

I successfully completed all nine phases without any major problems.

The scenario is currently available in English. Other language versions have not been added.

Overall, the project helped me understand how to contribute to an existing open-source game and add new content without changing its original mechanics.


