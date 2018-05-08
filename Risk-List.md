| Risk     | Mitigation | Iteration(s) | Notes           |
|----------|------------|-----------|-----------------|
| Inability to assemble a Neural Network training system/framework written in C# with an emulator written in C# without major changes to one or the other | Prioritised the development and investigation of such a system as this is the core blocker to further development; this has formed our TCD. | 1 ||
| Inability to read game stats used as inputs for the NN from games RAM. | Developed system for extracting all game statistics from RAM. | 1 | Solved using RAM maps. |
| Inability to create a performant system that could train a Neural Network using our local systems. | Investigating several avenues of attack including parallelism and the removal of non-essential UI components for training cycles. | 1 | Solved as we can run using CLI |
| Cannot compare results from different neural networks | Need to ensure that the output from all neural networks follows a standard to allow for simple comparison. | 2 ||
| Difficulty in creating a pluggable interface for many neural networks within one codebase. | We are building a general interface for passing training input from emulator to network and from network to controllers. | 2,3 ||
| Implementation of Accord.NET framework could be very difficult and much lower level than SharpNEAT | Investigating and attempting implementation of the framework | 4,5 | Requires a lot of work to implement - ongoing issue due to time constraints |
| Different levels of abstraction of the output require different mapping to the game output (direct control vs. path following vs. strategy selection). ||||
| UI development is difficult to get right and usability of the project is heavily dependant on this piece - as a small team it is not a simple undertaking ||||
|||||