# Organization and Role Requirements
| Name                 | Role                           | Team(s)              |
| -------------------- | ------------------------------ | -------------------- |
| Quenton Barger       | Audio Designer                 | Participant          |
| Charles Johnson      | Project Manager                | -                    |
| Molly Remer          | Lead UI/UX Designer            | -                    |
| Parker Shumard       | Chief Architect                | -                    |
| Daniel Spiesman      | WebRTC/R&D                     | Presenter            |
| Brixtin Walker       | Participant Lead               | Participant          |
| Conner Wattles       | Product Manager / Testing & QA | -                    |
| Kaiden Williams      | Presenter Lead                 | Presenter            |

## Organization Chart

![OrgChart drawio-4](https://github.com/user-attachments/assets/7c23dea5-17c0-443d-a597-4ea2a48b1592)

## Role Requirements

Mic Runner will have four teams. The management team consists of the project manager and chief architect. The participant team is responsible for the web page for participants (i.e., audience members). They will handle both the audio input and web page. The quality team ensures UI/UX consistency across pages and general product quality. Furthermore, they will coordinate product design decisions to reflect real-world needs and/or wants, collecting feedback from real-world testers. The presenter team is responsible for the web page for presenters. They will coordinate the communication between the participant peer and the presenter peer, working closely with the participant team to define the communication interface. Both web page teams have a research member who will focus on issues that will likely be pertinent to the respective pages. 

~~The Book Recommendation App is broken into roughly four teams. The Management Team includes the Project Manager and Chief Architect. The Front End Team is responsible for the mobile front end in Android. The Front End Team will design and implement the Views and Presenters, and work closely with our floater Model Team member. The Back End Team will design and implement a server with APIs accessible to the mobile Front End. The Back End Team will also work closely with our floater Model Team member. Our floater Model Team member is responsible to ensure the integrity and persistence of the model data used on both the Front End and Back End Teams, which is why she will act as a "floater". The Research & Development Team is responsible for implementing features that take more time to develop (not necessarily part of minimum viable product) and to discover tools, such as external API's that may be helpful.~~

Project Manager (Charles):

* Final word on project deliverables
* Manage communication between Participant, Quality, and Presenter Teams
* Responsible for working with the CA to prioritize features and keep the project on schedule

Chief Architect (Parker):

* Final word on technical design decisions
* Responsible for creating coherent design across all features
* Communicates directly with each team and with the PM

UI/UX (Molly):

* Responsible for user interface and experience for participant and presenter views
* Makes design decisions regarding Model classes
* Coordinates with Presenter and Participant team leads to create a smooth user experience
* Final word on UI decisions

Product Manager (Conner):

* Responsible for product testing, deployment, and quality assurance
* Coordinates testing with Participant and Presenter Leads
* Provides real-world feedback to guide feature development, reports to PM and CA

Participant Lead (Brixtin):

* Responsible for the design and implementation of participant web page
* Coordinates with UI/UX lead to create a smooth user experience
* Coordinates with Product Manager to ensure quality
* Coordinates with Presenter Lead to ensure peer-to-peer communication flows between participants and the presenter

WebRTC/R&D (Daniel):

* Responsible for peer-to-peer communication between participants and the presenter
* Researches possible peer-to-peer technologies 
* Responsible for the design and implementation of participant web page

Presenter Lead (Kaiden):

* Responsible for the design and implementation of presenter web page
* Coordinates with UI/UX lead to create a smooth user experience
* Coordinates with Product Manager to ensure quality
* Coordinates with Participant Lead to ensure peer-to-peer communication flows between participants and the presenter

Audio (Quenton):

* Responsible for participant audio 
* Researches ways to avoid audio feedback
* Responsible for the design and implementation of presenter web page

# Minutes

## Jan 30, 2025

### UX goals:
Presenter/moderator:
1. Hosts a room
- presenter can create a room
- choose who can talk based on a user queue
- remove from the queue
- mute/kick controls
- toggle Q/A 

User:
1. Can speak and goes to audio system
- User has a name
- Refresh
- Write a message 
- See what number they are
- Room code
- Can push a button and speak when holding
- Avoid horrible feedback

Peer-to-peer front end with WebRTC (WiFi or bluetooth)

### Tasks
- [x] Set up [git repo](https://github.com/cjvuoksi/Mic-Runner)
- [ ] Research technologies and approaches for Monday (report real-time on discord)
- [ ] Split?
- [ ] Roles

# Pitch
Have you ever been in an audience where one or two microphones are passed around for questions? Imagine a solution that lets audience members use the microphone on their personal smartphone, with their voice broadcast directly over the rooms speakers. This would eliminate the need for "mic runners" or a single physical microphone being passed around. I'm imagining the audience could scan a qr code, or input a room pin and then tap to speak. 

# Possible features
- Real-Time Audio Broadcasting: Audience members can use their smartphones as microphones, streaming their voice to the room's speakers in real-time.
- Feedback and echo cancellation: AEC (acoustic echo cancellation) implementation to ensure clear audio quality
- Push-to-talk: Mics only active when users press a button
- Moderator Controls: muting users, moderating when the audience can speak, queuing questions

# Possible Architectures
- Local Wi-fi based architecture? bluetooth mesh network? for low latency
- WebRTC?

_Proposed by Molly Remer_