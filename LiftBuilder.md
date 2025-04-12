## Overview

Working out can be difficult, especially when you don't have a planned workout routine. A lot of people hitting the gym just move about without a real plan, but this strategy doesn't produce long-term gains.

Enter **LiftBuilder**, an application that powers decision-making at the gym. Using queries to LLMs like Claude and OpenAI, LiftBuilder takes advantage of the volumes of workout-related data to generate a workout to fit each user's needs. It carefully curates workout plans based on the needs of each user.

## Team

* Talmage Bird
* Nikolas Earl
* Rebekah Erikson
* Sam Gwilliam
* Austin Warnick


## Deliverables

1. [[Organization Chart and Role Requirements]]
2. [Project Requirements](https://docs.google.com/document/d/1WE6B4IY-HXAaGDWZcPiXICtM__c9MmIW7PW1nwTynbQ/edit?tab=t.0)
3. [Pert Chart](https://drive.google.com/file/d/1xy4_ePrJZ395N5d0Bjh2LiinNfAHCmoS/view?usp=drive_link) and [Gantt Chart](https://drive.google.com/file/d/11u_A8WcxvSru5D7C1XqqD2FtTkhnVBfw/view?usp=drive_link)
4. [Architecture and Design](https://docs.google.com/document/d/1LhOe4F8hRORDkBFIpDk4_4XIPCOY4aLkZRvy-HwGYOs/edit?usp=sharing)
5. [SQA/Test Plan](https://docs.google.com/document/d/1GM_BKv14sN03eQ-4lmgpkppfyLWUjF2vooJUK_ssKkU/edit?usp=sharing)

## Status Reports

* [Status Report 1](https://docs.google.com/spreadsheets/d/1hXEGcN74SQBD3tVeyNf6Fitl6PntemhAe1iiayTCMHU/edit?usp=sharing) 
* [Status Report 2](https://docs.google.com/spreadsheets/d/1nEyQEIFT-HA_azb43IwnL6GhpR8o9FbKSX9bZpUdrwo/edit?usp=sharing)
* [Status Report 3](https://docs.google.com/spreadsheets/d/1mOn5IVw0DatPXi15ePOU5RDFW9_hliAPua2FWmc8ooQ/edit?usp=sharing)
* [Status Report 4](https://docs.google.com/spreadsheets/d/1W_ouOPDlouXn3jUwsxB7bQoxZC2kwoGOd-Cbxu5WRn0/edit?usp=sharing)
* [Status Report 5](https://docs.google.com/spreadsheets/d/1lHLn3xVrtpnVQ2oQ2cqF9-5-fNzqEhc-uKlpgsgEgwI/edit?usp=sharing)
* [Status Report 6](https://docs.google.com/spreadsheets/d/1xAD-D-kePjDf70TD7Z58vTos_FVEtvYLdE19nD9-m_s/edit?usp=sharing)
* [Status Report 7](https://docs.google.com/spreadsheets/d/1YEQjMa1gAj9tytKZRWdTKTpkO693ZFmmnMwUgprixRk/edit?usp=sharing)
* [Status Report 8](https://docs.google.com/spreadsheets/d/1Np5UwdqkleM108Egic_AXBNxKOB9bBdnn3hobEeaepI/edit?usp=sharing)
* [Status Report 9](https://docs.google.com/spreadsheets/d/1qZTgWr8gF20W91LmLPL0DHDGzalFKkAUFtvLchBsEwE/edit?usp=sharing)
* [Status Report 10](https://docs.google.com/spreadsheets/d/1yVqcscrtPLxZFuBso4CYTvzO2o4UEtVrj4MCDtkk5M0/edit?usp=sharing)
 [](https://docs.google.com/spreadsheets/d/1a5Wd5tY-8ZFKadEEDGwNnaHHVBaTnz4-v7FUMu77LAg/edit?usp=sharing)



***


<details> 
<summary>
<h2>Pitch</h2>
</summary>

### Background

Working out is difficult these days, especially when you don't have a workout routine planned out for you. I work out as much as I can, and I'll usually just jump around and work on whatever I want to work on, but this strategy hasn't netted me many gains or results. There is a breadth of knowledge out there about what kind of exercises and movements will net the best results, but a lot of that knowledge is gatekept or scattered by the services that charge you subscription fees. I want to use open source software to help me easily generate a workout that meets my needs for any given day.

### Idea

Luckily, large language models like Claude and ChatGPT have access to large amounts of workout-related data. This data can be pulled out through careful queries to these models, and it can be compiled into a user interface that is descriptive and friendly. Enter LiftBuilder, a single-page application that uses LLM APIs to power decision making for a workout matrix given a list of supported workout movements and types.


### Features

#### Planned

- User Profiles with standard username/password authentication
- Profiles store workout preferences, workout history, and data to quantify what works and what doesn't
- Interface to show a workout plan and its inherent details

#### Possible

- An interactive workout interface to keep track of lift status (like in the Hevy app)
- A basic prompt interface with a pre-seeded LLM chat geared towards fitness and wellness
- Stronger authentication with sso like Google and Facebook or with passkeys

### Architecture

#### Frontend

##### Planned

- React, NodeJS, Static Site with Vite packaging
- Hosted in GitHub Pages for now?

##### Possible

- Hosting in AWS, Azure, or some other cloud platform
- Flutter, React Native, or some other native device app framework
- PHP and all the stuff that comes with it? 

#### Backend

##### Planned

- Hosted on AWS in a containerized Fargate module
- Redis LLM query cache with MySQL RDS for user storage
- Rest API to connect back and front-end

##### Possible

- Azure or other cloud platform
- Another cache db of some kind to manage llm queries
- Neo4j graph persistence to generate user profiles


*Proposed by Nikolas Earl*
</details>
