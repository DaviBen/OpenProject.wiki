Classes:
* Main (Initialises the objects and keeps the program running along)
* Loader (Load in the time table data from a text file, or if we have the time from user input)

phong: If we are unable to produce a gui similar to what Ben uses at work then we can leave instructions in the text file with the default format?

Lewis: Sounds like a good way to provide structured input if we cannot add a GUI
eg. This text file will show you how to input your availability... 'data to input'
* Timetable (The object in which the timetable data will be stored, each timetable contains a 2d Array? of hours to represent the data)

phong: so something like avail[,] = [time, yes/no]. eg. [1230, 1]. time in 24 hrs for ease of implementation.

Lewis: Yea like that but instead of a bool I for the availability, I think an enum for yes/not-preferred/no 
* Hour(?) (contains the data of a single unit of time, e.g. if busy or not. Stored in a 2d array for timetable data)

phong: I think 30 mins blocks will allow for more flexibility

Lewis: Good Idea
* Comparer (Takes in a set of time tables and reads their arrays of hours and spits out the output based upon available times found)



-Lewis (I will make a UML diagram of this when we get a full idea of the structure)