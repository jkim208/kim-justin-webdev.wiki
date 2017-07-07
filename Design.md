[[https://github.com/jkim208/kim-justin-webdev/blob/master/public/project/project2UML.png]]

Class diagram for my project via Violet UML. 


This design features three person users that act on different (sometimes the same) domain objects. 
A message feature allows hobby users to interact with each other and field experts in a private way, while a discussion forum comprising multiple threads allows entire groups of all users to read and write comments. Hobby users can record organism sightings to keep track of and discuss what organisms they encounter. Empty encounter domain objects which only have organism IDs can be added to the bucket list object to record organisms that a particular user wishes to find. Encounter domain objects will utilize the API to obtain relevant organism information and statistics. 