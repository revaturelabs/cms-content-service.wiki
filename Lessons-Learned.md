We have learned many sorts of technologies and methods to construct this project. While making the project, we also learned many lessons besides development knowledge.

One thing we learned is that we should have two databases, one for testing purpose and one for development purposes. There was an issue where the shared database was being manipulated from both sides to where it caused unexpected results. (i.e. database wiping, more dummy modules)

Hibernate Mapping was another lesson we learned where we should make it more intuitive for everyone reading the project. The hibernate mapping had a through table instead of a strict join table that caused us to have extra implementations for this structure.

We learned to establish a concrete naming for all the variables everyone should be aware of. From the start, we had naming issues with many variables within the project. There were a lot of inconsistencies about naming one of our component modules that created a lot of confusion between team members. 

Another thing we learned is that we need to use Spring Boot 2.0 to utilize JUnit 5. We wanted to use JUnit 5 for ordering tests, but the Spring Boot wasn't compatible with it so that we needed to use Spring Boot 2.0.

So in general, we learned that all the team members understand the overall architecture instead of the part they are specifically working on. 

Another thing is the importance of communications. Even the smallest change to the structure of the project should be notified to everything as soon as possible so each part can comply with the change immediately.