Vision Document
1.	Problem: 
The problem being addressed by our solution is one of meeting organisation. Meeting can be hard to organise when many people with different timetables are involved, there is value in creating an app to handle the find of common free times. Such an application would streamline the meeting process.
2.	Initial architecture: 
The application will be made as a desktop app using C# in an object-oriented design. Initially the program will be in console form but if time and skill allows a GUI version may be created. Input will initially be via text file but again if time and skill allow user input into the program will be supported.
The program will be fully front end (possessing no server or online elements). Online elements allowing users to communicate and pass information would be desirable however no members of the team have any knowledge or experience in the area, for this reason the app will be purely front end and all calculations and data will be computed and outputted locally.
3.	Scope/initial requirements: 
The initial requirements of the program are that is must be able to take in at least 5 time tables and produce accurate and understandable output down to half hour interval blocks of time and must support calculations over a full 24/7-time period. (Totalling 336 usable time blocks per week, 24*2*7)
Input must also be in a full 24/7 period with half hour interval blocks.
User specification must include the ability to add preferred or nonpreferred days/times and these variables must be considered during the calculation. These variables must also be present during output, nonpreferred times that overlap will be output last and with a message stating that it is a nonpreferred available time.
User input must not be too ridged (e.g. upper and lower case supported and many different spellings and phrasings for commands supported in input). Error messages must be helpful when an error occurs or input is incorrect.
4.	Release plan:
After the initial design phase (including the production of a UML diagram) the program will be created in an initial console version with text file input. This first iteration will include all the underlying base classes and structure, which must be tested. This first iteration will haven from the 24/04/2017 – 1/05/2017. If time allows a second iteration will be produced. The focus of this iteration would be either to upgrade the console front of the first iteration to a much more user friendly user interface, or to allow for user input of time tables rather than just text file based input. This first iteration will haven from the 1/05/2017 – 8/05/2017. Again, if time allows a third iteration would be worked on to implement the feature not done by the second iteration. This first iteration will haven from the 8/05/2017 – 15/05/2017.
 
5.	Risks:
The only real risk with this project is the experience and skill of the team. Whilst we are confident we can produce the first iteration quickly and without trouble. The second and third iterations may be more challenging. Given the combination of our skill and the time needed to complete out other units these may prove difficult.
6.	Software development process:
We will be following a very conventional model being
	Deign – where UML diagram and initial structure decisions are made
	Development – the app is developed
	Testing – the app is tested using unit testing methods
	Development 2 – any errors or bug found in testing are fixed
