# Intended Progress

The team's goal for the fifth sprint was to implement the nand2tetris suite. This included a new loader for the code base, new components that it requires, and a test suite for debugging and implementation. In addition to that, one of the most important things we needed to do as an open source project is to update the documentation for the users, as well as the contributors. This meant updated documentation for high level code elements, as well as the README.

# Progress Reflection
Kevin felt like progress was good, as we had designated tasks for the sprint and not just working all together on one thing. Progress was good, then more problems came from them and felt like we were in iteration hell. While new things were successfully being implemented, there were plenty of problems that came from it. He is worried that the total progress is not as much because of the problems the team ran into.

Grant is happy with the overall progress of the sprint. Grants primary goal was to get the Nand2TetrisLoader Prod ready, and while some critical bugs were found early in the sprint that required major refactoring, it is now functional on N2T primitives along with unit tests. 

Justin felt like progress was good, even though his designated tasks were basically just documentation and reformatting some files to allow for better user understanding and interaction. While this was not very productive coding wise I believe that these changes will allow for users to better understand and actually use Willow in the long run.

# Problems Encountered 
Kevin did not run into any problems while implementing the nand2tetris test suite, however The Sponsor found a problem within the splitter implementation from last sprint. He designed a circuit that broke it and has spent most of this sprint fixing that problem. It has become complex and there are a lot of problems with the wire widths so he is working hard on fixing it.

Grant ran into a number of problems early on in the sprint. Almost all of the bugs revolved around N2T "slice notation" e.g. bus[5], bus[2..8]. The previous implementation failed to wire slices of internal element buses to outer chip I/O shells. There were also time-consuming red-herring bugs that turned out to be faulty truth tables within unit test, and pin order mismatches between N2T and Willow constructors (e.g. Multiplexor's select_bit[0] -> input_but[0]). As of now all unit tests now pass except for multi-bus mux/dmux, though this should be resolved within the final hours of the sprint. 

Justin did not run into any problems while documenting any of the files, however, when he started designing demo circuits to show at the presentation he realized that he needed to remember what he learned in 350 to make circuits that would show the benefits of Willow over working through these by hand.

# Projected Progress
Kevin's projected progress is being able to clean up the ongoing problem of the splitter. If he can get that fixed, then he'll be satisfied handing the project back to the sponsor.

Grants projected progress is to get the final circuit tests to pass, and pull into prod/main. 

Justin projected progress is finishing the ReadMe and file documentation and the three example circuits and tests to allow users to get a glimpse at what a working test and circuit look like before they make their own. When these are completed he will be satisfied handing the project back to the sponsor.

# Burndown Chart
<img width="1147" height="571" alt="Screenshot 2025-11-23 at 11 12 49 AM" src="https://github.com/user-attachments/assets/fc4d38c0-1a03-47fe-b3b7-a136bffc2f40" />

# Teamwork Reflection 
Kevin finds the teamwork to be continuously better due to us figuring out the flow of things and how we work. After the project was better flushed out, the team became very productive and meshed well.

Grant is very satisfied with the teamwork on this project. There has been excellent communication and delegation of work. While most of our individual work had clear division from one another that did not require direct collaboration, every team member consistently delivered on their assigned tasks. 

Justin finds the teamwork to be even better than last sprint since we are all working on our respective parts allowing for quick completion of the tasks.

# Conclusion
The project is wrapping up and members are working on cleaning up and fixing any last minute problems. What is left to do is to plan out the poster and get demos for the final presentation. 