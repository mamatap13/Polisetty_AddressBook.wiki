# Polisetty_AddressBook Wiki
## A. Description
### 1. State of System: 
This project is a working application that allows a user to create an instance of an Address Book. A user can load from a file, add, remove, find, and list address entries by navigating through the application menu.
### 2. List of Classes:
#### AddressBookApplication class
- main class to run the project
#### AddressBook class
- creates an instance of an AddressBook collection and contains methods to populate/interact with the collection
- uses a TreeMap implementation to keep entries sorted in the natural ordering of its keys, also uses a case-insensitive comparator
- TreeMap achieves runtime efficiency of O(log n) for loading, addition, find, and removal 
#### AddressEntry class
- creates an instance of of an AddressEntry that is added to the AddressBook
#### Menu class
- contains prompts to the user to set AddressEntry elements

## B. JavaDoc URL: Posting of JavaDoc code to your server account. Turn in URL to website. Every class, its variables and methods MUST be documented/described --not just listed.

## Section C: UML/Design: contains the following
C.1) UML Class Hierarchy Diagram: showing Hierarchy and Cardinality and Object Associations for this project.

## D. Working Screenshots: 
#### [Word Document here](https://github.com/mamatap13/Polisetty_AddressBook/blob/master/Project1_WorkingScreenshots.docx)
#### Work Instance 1: Read in entries from the database followed by listing. 
![](/screenshots/workinstance1_1.png)
![](/screenshots/workinstance1_2.png)
#### Work Instance 2: Addition of new AddressEntry object followed by listing
![](/screenshots/workinstance2_1.png)
![](/screenshots/workinstance2_2.png)![cat](http://upload.wikimedia.org/wikipedia/commons/thumb/6/60/Neighbours_Siamese.jpg/640px-Neighbours_Siamese.jpg)
#### Work Instance 3: Do a removal of an entry followed by a listing
![](/screenshots/workinstance3_1.png)
![](/screenshots/workinstance3_2.png)
#### Work Instance 4: Do a find using input that should retrieve at least one entry. And then do a find using input that should retrieve no entries.
![](/screenshots/workinstance4_1.png)
![](/screenshots/workinstance4_2.png)





## Section E: Commit Hisotry Screen shots showing the GitHub repository commits, Show Code tree

## F. YouTube Link [here](https://youtu.be/Nu7NdEdf8X0)