1. Visit programmable web and research an API that might interest you. If you can't find an API of interest, search the web for an API for a domain of interest

> Petfinder API

> https://www.petfinder.com/developers/api-docs

2. In your GitHub wiki, create a web page called Project
3. Provide a 300 to 500 word description of your project

> My project will provide pet enthusiasts an easy to use web platform to keep track of adoptable pets, post pages describing their own pets, and follow pet stores and shelters for pet-related services. General users and business/shelter owners alike will appreciate the convenience of having an application that simplifies the process of communicating with each other and obtaining the goods and services that users need for their pets. In addition, general users that do not have the ability to adopt a pet personally can still follow adoptable pets and track that pet's journey to a new home. 

> The petfinder API will allow my application to access pet records for which general users can search through and track. The API supports multiple methods from finding a single pet to accessing a list of shelters or breeds. The response for the pet.find method includes images for which users can view or share.

> In addition, general users will be able to host pages so that they can keep track of pets, either their own or from the petfinder API. Users can upload their own images of their personal pets for others to view and share. They can also follow other users and write comments on their pet pages. These users will need to be logged in to make these pages and be able to follow or comment on them, but anonymous users will still be able to search the API for pet records, read user/pet pages, and go through pet store products. 

> Representatives for pet stores and shelters will be able to create their own customized store page that can list off what products and services are available for purchase and what pets are available for adoption. General users can search for these store pages by zip code and follow/unfollow them. 

4. Include a problem statement

> Prospective pet adopters and pet enthusiasts will appreciate a platform that simplifies the pet searching process while also encouraging social interaction among other pet owners, shelter employees, and pet product suppliers. This social aspect facilitates an improved pet owning experience by having pet professionals and product suppliers available to help meet pet-related needs and by giving pet owners a way to share their pets' stories.

5. Include a high level description of your proposed solution

> The solution is a web application that offers users a place to keep track of nearby adoptable pets, share images and comments on their own pets, and stay connected to shelters/businesses and other users with their interesting pets. 

6. Describe at least 3 potential domain objects

> -	Comment System: Comments on pet/user/shelter pages
> -	Following List: List of pets/users/shelters being followed
> -	User page: Profile page with name, description, current pets, images, etc.

7. Describe at least 3 potential human users for your domain

> - General user: registered user
> - Shelter Representative: can add pet profiles that may not be provided by the api
> - Pet Store Representative: offer products and services on a store page

8. For each human user, list at least 3 goals the user could accomplish using your Website

> - General user
>     - Keep track of adoptable pets
>     - Make pages for each personal pet
>     - Follow other users, shelters, and stores
> - Shelter Representative
>     - Customize their shelter profile page
>     - Add customized, detailed pet profiles to their shelter page not available from petfinder
>     - Follow users that adopt pets from their shelter
> - Pet Store Representative
>     - Customize their store page
>     - CRUD pet store inventory
>     - Receive feedback on pet products from general users 

9. For each human user, list at least 2 relations with other users

> - General user
>     - Follow other users and their pet profiles
>     - Message shelter reps for more information on a particular pet
> - Shelter Representative
>     - Provide pet updates for following users
>     - Request pet supplies from store reps
> - Pet Store Representative
>     - Send messages to followers concerning new deals and products
>     - Message shelter rep directly and publicly announce support for that shelter

10. For each human user, list at least 2 relations with domain objects

> - General user
>     - Follow a shelter page
>     - Comment on a pet page
> - Shelter Representative
>     - CRUD pet pages
>     - Comment/recommend a pet store
> - Pet Store Representative
>     - CRUD store inventory
>     - Comment/recommend a shelter

11. For each domain object, list at least 2 relations with other domain objects

> - Shelter Page
>     - Contains pet profiles
>     - Accepts comments and follows
> - Pet profile
>     - Listed on shelter pages or user pet lists
>     - Accepts comments and follows
> - Store product
>     - Listed on store page
>     - Accepts comments and follows

12. List any partners that you might work with.
> No partners
