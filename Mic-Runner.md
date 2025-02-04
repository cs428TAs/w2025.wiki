# Team
| Name                 | Role                           | Assignment(s)        |
| -------------------- | ------------------------------ | -------------------- |
| Quenton Barger       | Audio Designer                 | Participant          |
| Charles Johnson      | Project Manager                | Participant          |
| Molly Remer          | Lead UI/UX Designer            | Both                 |
| Parker Shumard       | Chief Architect                |                      |
| Daniel Spiesman      | WebRTC/R&D                     |                      |
| Brixtin Walker       | Participant Lead               |                      |
| Conner Wattles       | Product Manager / Testing & QA |                      |
| Kaiden Williams      | Presenter Lead                 |                      |

Role Requirements

Project Manager (Charles):

* Manage communication between Participant and Presenter Teams
* Responsible to work with the Chief Architect to prioritize features and keep the project on schedule
* 

Chief Architect (Parker):

* Final word on technical design decisions
* Responsible for creating coherent design across all features
* Communicates directly with each team and with the PM

UI/UX (Molly):

* Responsible for user interface and experience for participant and presenter views
* Makes design decisions regarding Model classes
Coordinates with UX/Front End to create a smooth user experience
Responsible for persistence of data (Choosing SQL, or noSQL database, etc.)
UI/UX/Front End Person (Trevor):

Responsible for the design and implementation of mobile application including View and Presenter classes
Coordinates with Model person to create a smooth user experience
Coordinates with Back End about the availability of API's to populate data
Back End Persons (Alex & Rachael)

Responsible for the implementation of a web server to populate our mobile front end with data
Work together with Model Person to accurately represent model data and create API's for the front end
Work together with Research & Development Team to find external tools that may be helpful and implement additional features
Expected to either partner program or divide labor between themselves.
Recommendation Algorithm (Emily):

Responsible to research ways to recommend books to users (i.e. data analysis, social-based, machine learning, etc.)
Also responsible for additional features, time permitting, such as group chat
Works closely with External API Manager
External API Manager (Taetem):

Responsible to research external APIs and tools that can benefit the team (i.e. Amazon Web Services, Common Sense Media)
Also responsible for additional features, time permitting, such as text analysis
Works closely with Recommendation Algorithm Person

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