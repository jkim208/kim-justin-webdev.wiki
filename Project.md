1. Visit programmable web and research an API that might interest you. If you can't find an API of interest, search the web for an API for a domain of interest

> Natureserve species API

> https://www.programmableweb.com/api/natureserve-species

2. In your GitHub wiki, create a web page called Project
3. Provide a 300 to 500 word description of your project

> My project will provide nature enthusiasts and amateur zoologists an easy way to submit organism sightings to a database that practicing conservationists and biologists can access to monitor migration patterns and population statuses of different organisms. Allowing casual users to contribute to sightings of different species, whether it be plants, birds, or fish, may yield new insights regarding the health of these organism groups by detecting aberrant distributions throughout the passing seasons. 

> The Natureserve species API will allow my application to access conservation records of thousands of organisms across North America. Thus, users can find conservation information regarding their organism of interest and even check if the organism they found in the wild matches the image associated with the organism in the API. Users will also be able to access geographic distributions and migratory patterns of their organisms of interest. If a user has an encounter that contradicts the organism’s associated information, that user can flag the encounter which will signal higher level users that there is a topic for further examination. 

> In addition, to keep these casual users engaged, my project will host pages for each user so that he or she can keep track of encountered organisms, write comments of the encounter, post images of the organism taken by a personal camera, and make a “wish list” of organisms he or she wants to find. These users will need to be logged in to make these pages, but anonymous users will still be able to search the API for conservation records, read user pages, and read forum posts. 
> Along with these personal pages, there will be a forum component that will facilitate discussion amongst different users. Higher level users comprised of researchers, professors, and moderators can use these forums as a medium to address conservation concerns to the public users directly. 

4. Include a problem statement

> Conservation Biologists lack the manpower to monitor wildlife and plant populations at a real-time rate. In addition, they would benefit from a web platform that could facilitate communication with the nature-friendly members of the general public. Such topics of discussion could include the implementation of new conservation strategies or the appearance of an invasive species.

5. Include a high level description of your proposed solution

> The solution is a web application that includes a database to store user pages and organism sightings along with a discussion forum feature that allows simple communication amongst other users. 

6. Describe at least 3 potential domain objects

> -	Encounter/sighting of an organism
> -	“Wish list” of organisms that the user is looking for
> -	Discussion thread (part of forums) 

7. Describe at least 3 potential human users for your domain

> - Casual user: Nature enthusiast, birdwatcher, fisherman, hiker
> - Experts in the field: Conservationist, zoologist, ornithologist, marine biologist
> - Moderators

8. For each human user, list at least 3 goals the user could accomplish using your Website

> - Casual
>     - Keep track of personal sightings
>     - Look for organisms of interest using summarized data from other sightings
>     - Access conservation information of an organism
> - Expert
>     - Retrieve aggregate user data of organism sightings
>     - Communicate with other users regarding new conservation strategies and updates
>     - Spot unusual organism activity via a flag system used by both casual and expert users
> - Moderator
>     - Keep discussion forums clean and professional
>     - Monitor user pages 
>     - Check user activity to prevent intentional abuse of the database

9. For each human user, list at least 2 relations with other users

> - Casual user
>     - User can follow the activity of another user
>     - User can message an expert for his or her opinion
> - Experts
>     - User can provide casual users any updates in the field
>     - User can work with a moderator to track any abuses done on the system by another user
> - Moderator
>     - Moderator keeps discussions amongst casual users clean and on-topic
>     - Moderator works with other moderators to agree on forum rules

10. For each human user, list at least 2 relations with domain objects

> - Casual user
>     - Records an organism encounter
>     - Adds an organism of interest to a “wish list”
> - Experts
>     - Checks the discussion thread for questions asked by casual users
>     - Retrieves aggregate information from user encounters
> - Moderator
>     - Moderates discussion threads
>     - Checks that users are not abusing the system by spamming random encounters


11. For each domain object, list at least 2 relations with other domain objects

> - Encounters
>     - Encounter objects can be added to a wish list. Except, these encounters have not occurred.
>     - Each encounter can have its own discussion thread
> - Wish List
>     - A wish list can have a discussion thread as to how the user can achieve these encounters
>     - A wish list consists of wished encounters
> - Discussion Thread
>     - Related threads can link to each other
>     - There can be a thread for each encounter or wish list

12. List any partners that you might work with.
> No partners
