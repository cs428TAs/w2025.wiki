# Team
| Name                 | Role                           | Assignment(s)        |
| -------------------- | ------------------------------ | -------------------- |
| Quenton Barger       | Audio Designer                 |                      |
| Charles Johnson      | Project Manager                |                      |
| Molly Remer          | Lead UI/UX Designer            |                      |
| Parker Shumard       | Chief Architect                |                      |
| Daniel Spiesman      | WebRTC/R&D                     |                      |
| Brixtin Walker       | Web Development                |                      |
| Conner Wattles       | Product Manager/Presenter      |                      |
| Kaiden Williams      | Testing/QA                     |                      |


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