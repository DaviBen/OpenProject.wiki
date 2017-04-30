![UML Diagram](https://github.com/DaviBen/OpenProject/blob/master/OpenProject/Resources/images/CompareUML.png)

Details on each class

**Program**
* Contains the main function that guides the program
* This main function creates a loader class object
* Starts by asking the user to enter the file name of a time table text file
* Main then calls the loader object with the GetTimeTable method (passing in a file name given by the user)
* It receives back a TimeTable object created by loader using the test file
* The user is prompted to enter another file name (repeat the above)
* When at least 2 have been successfully loaded the user can enter more or can now use the compare command
* The compare command will create and then call a Compare object witch will do the main calculation and spit back a string for the main to output

**Loader**
* When first created will initialise it's content list
* Called by the GetTimeTable method which takes in a string (filename)
* GetTimeTable then calls the Read private method (passing in the file name given to it)
* Read will use the file name to read the contents of the file into the content list
* After a successful read method, GetTimeTable will call Deformat
* Deformat will take the contents of the content list and remove any formatting to turn them into usable values
* After a successful Deformat method, GetTimeTable will call LoadTimeTable
* LoadTimeTable will take the newly Deformated content and turn it into a TimeTable object which it then passes back to GetTimeTable which in turn passes it back to Main

**TimeTable**
* Contains a 2D array of Blocks (half hour intervals)
* In the contructor it will initialise the array then set all the blocks to being empty (not taken)
* Will contain a method of telling it to set a certain element (block) to taken or non-preferred status
* Contains another method taking in an hour and time then returning the corresponding Blocks status 

**Block**
* represents a half hour interval, stored in a 2D array in TimeTables
* Uses the avalibility enum as its status, has property to return this value

**Comparer**
* Created by program, takes in a list of timetables and then calls the compare method passing them over
* The compare method will construct a string based upon overlapping free times for each timetable (nested for/foreach loops)

**Possible variations**
* Comparer could create a timetable then have another class/method to output a timetable
