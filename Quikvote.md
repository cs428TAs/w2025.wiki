# Table of Contents
- [Pitch](# Pitch)
- [Summary of features](# Summary of features (crossed out ones are already implemented))
- [Current Architecture](# Current Architecture)
- [Team](# Team)
 - [Organization Chart](# Organization Chart)
 - [Roles](# Role Responsibilities)
- [Requirements](# Requirements)
- [Status Reports](# Status Reports)

# Pitch
Struggling to decide what to do with friends? Whether it’s picking a restaurant, movie, or activity, **QuikVote** makes group decisions fast and fair. Simply create a vote room, share it, and let everyone vote simultaneously. Don’t like the options? Add a new one in seconds! Once the votes are in, the results are clear, and you can get on with your plans. Make decisions effortlessly with QuikVote—the quick, easy solution to group indecision!

This was the project I did for CS260. Here's a [demo](https://startup.quikvote.click/). I got some initial features into it, but I had planned more.

# Summary of features (crossed out ones are already implemented)
- ~Basic username/password auth~
- ~Sharable rooms where multiple people can vote simultaneously~
- ~History of results (only for rooms you create)~
- Anonymous users (ie. you don't have to sign-in to use it)
- Ability to see who has/has not voted
- More details on results (eg. how close the scores were, who voted what)
- Make rooms more sharable (eg. links, pre-formatted messages, etc)
- Ability to easily rejoin rooms after disconnect
- Room admin options:
  - Additional voting/counting methods (eg. rank voting, approval voting, etc)
  - Optional time limit
  - Ability to kick users
  - Automatically kick users after period of inactivity
  - etc

# Current Architecture
## Frontend
- React, javascript
- Vanilla CSS

## Backend
- Node, javascript
- MongoDB
- AWS, EC2

# Team
- Connor Ellis
- Josh Hendershot
- Austin Hillyard
- Clara Li
- Matthew Nelson
- Garett Whimple

## Organization Chart
![Quikvote org chart](https://github.com/user-attachments/assets/12b1a408-a6e1-43e7-a828-9fad8ead6cb5)

## Role Responsibilities
| Role | Description |
| --------|---------- |
| Project Manager | Responsible to writing and uploading the week status report. Facilitates task responsibilities and cooperation between developers. Helps manage project schedule. Assists where needed in development. |
| Chief Architect | Makes executive decisions on application architecture and technologies. Helps provide interfaces between components and modules. |
| Front React Developer | Develops frontend code, especially client-facing elements |
| Database Developer | Creates an interface for the database for the backend. Manages database implementation and functionality. |
| Backend Developer | Responsible for the backend development of the application, including implementing API routes for all frontend needs. |
| AWS Tech | Manages AWS resources and configurations. Responsible for ensuring uptime, security, and scalability from said resources. |
| Pipeline Developer | Setting up a CI/CD pipeline with GitHub actions that deploy the website continually. Also implementing a linting/ type checking system |
| Testing Specialist | Responsible for creating testing infrastructure as well as the actual tests for both the front the front end and back end  |

# Status Reports

|Week #| File |
|---|---|
|1| [Feb 3 - Feb 8](https://docs.google.com/spreadsheets/d/1lBKaezIj6AnhSl-XFYGY43lEZvi5Ce5d/edit?usp=sharing&ouid=114517962585612245154&rtpof=true&sd=true) |
|2| [Feb 9 - Feb 15](https://docs.google.com/spreadsheets/d/1wkMmSuplgj7wfN-E8XKiTV8053_wLC5i/edit?usp=sharing&ouid=114517962585612245154&rtpof=true&sd=true)
