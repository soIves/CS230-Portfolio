# CS 230 Portfolio

**Student:** Dalton Watson  
**Course:** CS 230 – Operating Platforms

## Module Eight Journal: Portfolio Reflection

### Briefly describe the client and the software requirements.

The client for this project was The Gaming Room. They wanted to expand their game, Draw It or Lose It, beyond its original Android platform so it could be played through a web-based application on different devices. The design needed to support games, teams, and players while keeping names and IDs unique. It also needed to maintain one shared game service, manage the timed rounds, and keep the game state consistent for everyone playing.

### What did you do particularly well in developing this documentation?

I think I did a good job organizing the information and explaining the main requirements and technical considerations. I compared platform options and made a recommendation instead of just listing advantages and disadvantages. I also covered important areas such as the operating system, memory and storage, networking, and security. I tried to keep the recommendations connected to what the client actually needed.

### What about the process of working through a design document was helpful to you?

Working through the design document helped me understand why it is important to plan a system before jumping into development. Breaking the project into requirements, components, and technical decisions made it easier to see how everything would fit together. It also helped identify issues early, such as keeping game information synchronized and handling players who lose their connection.

### If you could choose one part of your work to revise, what would you improve?

I would improve the explanation of how the different parts of the system communicate with each other. I would also add more detail about what happens when a player disconnects or when the application needs to handle multiple server instances. Those situations can affect the experience for everyone in a game, so explaining them more clearly would make the design stronger.

### How did you interpret and implement the client's needs? Why is it important to consider the user's needs when designing?

I focused on the client's goal of making Draw It or Lose It available on more platforms while keeping the gameplay consistent. That meant considering how games, teams, and players would be managed, how the timed rounds would work, and how the server would keep the same game information available to everyone. I also considered reliability and security. User needs matter because a system can meet its technical requirements but still be frustrating or difficult to use if the actual experience is not considered.

### How did approaching the design document from the beginning affect your approach to designing software?

Starting with a design document gave me a clearer process to follow. In future projects, I would begin by gathering requirements, identifying constraints, and figuring out the main components and how they relate to each other. I would compare possible technologies, plan how information moves through the system, and think about security and possible failures before writing code. This approach should make development more organized and reduce the amount of rework later.

## Project Artifact

The completed Gaming Room software design document is included in this repository:

- [CS 230 Project Three Software Design Document](CS230_Project_Three_Software_Design_Document_Dalton_Watson.docx)
