# Quikvote
## Pitch
Struggling to decide what to do with friends? Whether it’s picking a restaurant, movie, or activity, **QuikVote** makes group decisions fast and fair. Simply create a vote room, share it, and let everyone vote simultaneously. Don’t like the options? Add a new one in seconds! Once the votes are in, the results are clear, and you can get on with your plans. Make decisions effortlessly with QuikVote—the quick, easy solution to group indecision!

This was the project I did for CS260. Here's a [demo](https://startup.quikvote.click/). I got some initial features into it, but I had planned more. I might also want to rework the architecture since I wasn't able to use what I would have preferred due to project requirements.

## Summary of features (crossed out ones are already implemented)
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

## Possible Architectures
### Current Architecture
#### Frontend
- React, javascript
- Vanilla CSS

#### Backend
- Node, javascript
- MongoDB
- AWS, EC2

### Preferred Architecture
#### Frontend
- at least typescript, but maybe full blown server-side rendering with htmx or something
- I'm open to CSS libraries/frameworks, but also, if vanilla CSS does the trick without being too annoying, why change it?

#### Backend
- at least typescript, but maybe a different language because I don't really like javascript/typescript (maybe Go, Java, heck even python would be better imo)
- a relational database, because I don't think a NoSQL database (like MongoDB) makes much sense for this project
- AWS is fine I guess, but I'd be open to suggestions

Posted by Josh Hendershot