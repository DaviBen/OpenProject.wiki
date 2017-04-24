Actual UML diagram available in Slack and on request (can only upload images to GitHub wiki via link)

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

# Work in progress
