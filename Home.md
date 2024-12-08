# About this App
This app was developed using Kotlin and was created for Software Development Tools end of year assignment.\
It is based off of the Notes-Api app that was being worked on in class.\
This app, the Computer-Program-App, is based on a many to many relationship, that being one to many computers are associated with one to many programs, with an association class called computerProgram.

# What does it do
A user can run the app by downloading it, and running the Main.kt file in there development environment. This will create a simple menu for the user to interact with. The user then has a number of options, which they can select by entering the numbers 1 to 14, along with 0 to exit.\
Options 1 to 4 are for the Program menu, creating, listing, updating and deleting a program.\
Options 5 to 8 are for the Computer menu, creating, listing, updating and deleting a computer.\
Options 9 to 14 are for the computerProgram association menu, for creating an association, listing them all, all programs associated with a specific computer or all computers associated with a specific program, deleting an association and updating an association.

#  What was made for this
The main file to run the program, and its associated functions.\
Three controller classes, ComputerController, ProgramController, ComputerProgramController.\
Three models, Computer, Program, ComputerProgram.\
Junit test classes for ComputerController and ProgramController.\
Dokkahtml support and Kdoc comments.

# What was missed
If I were to do this assignment again, what would I add:\
I wanted to have better functionality for the association class, to check file sizes and be able to work out if a computer did not have enough storage then it would not create the association.\
I also wanted to have persistence between different runs of the system, so the user could save their computers/programs/associations.
