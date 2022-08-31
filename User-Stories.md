# As a new user, create a new account/guest user/login/logout.
## As a new user:
- Hikinglp's account creation process is simple and straightforward, allowing visitors to access the site and experience its features.
- Hikinglp uses direct error verification to correct any problems that prevent people from registering for an account.
- Hikinglp provides a simple and straightforward method for logging in and out of my account.
- Hikinglp provides direct error verification, which allows me to rectify any mistakes that prohibit me from login into my account.
- Hikinglp features a simple and quick method for signing in as a demo user, bypassing registration and logging in.
as an authorized user
- Hikinglp provides a simple and straightforward method for logging in and out of my account.

# Hikinglp Locations - Full CRUD
## As an authorized user
- Read: Hikinglp has a clear and straightforward way to see all locations
- Create: Hikinglp has a clear and concise way to create new Locations that the user wants to share and not in the database, with simple error handling to show which inputs the user needs to edit for a successful post.
- Update: Hikinglp has a clean and simple way to edit a user's Locations, and has simple error handling to show what input the user needs to edit to successfully edit this user's Locations.
- Delete: Hikinglp has a clear and concise way to delete Locations from this user.

## As a guest user
- Read: Hikinglp has a clear and straightforward way to see all locations, but does not allow a guest user to create, update and delete locations.

# Hikinglp Posts - Full CRUD
## As an authorized user
- Read: Hikinglp has a clear and straightforward way to see other users' Posts
- Create: Hikinglp has a clear and concise way to create new Position Posts, with simple error handling to show which inputs the user needs to edit for a successful post.
- Update: Hikinglp has a clean and simple way to edit a user's Posts, and has simple error handling to show what input the user needs to edit to successfully edit this user's Posts.
- Delete: Hikinglp has a clear and concise way to delete Posts from this user.
## As a guest user
- Read: Hikinglp has a clear and straightforward way to see all posts, but does not allow a guest user to create, update and delete posts.

# Hikinglp Comments - Full CRUD
## As an authorized user
- Read: Hikinglp has a clear and straightforward way to see other users' comments on Posts.
- Create: Hikinglp has a clean and simple way to create comments for Posts, with simple error handling to show what input the user needs to successfully post a comment.
- Update: Hikinglp has a clean and simple way to edit my comments on Posts, with simple error handling to show what input the user needs to edit to successfully edit this user's comment.
- Delete: Hikinglp has a clear and straightforward way to delete comments from this user.
## As a guest user
- Read: Hikinglp has a clear and straightforward way to see all comments of posts, but does not allow a guest user to create, update and delete comments

# Hikinglp Albums - Full CRUD
## As an authorized user
- Read: Hikinglp has a clear and straightforward way to see all public Albums and private albums created by them
- Create: Hikinglp has a clear and concise way to create new Albums that the user wants to share and not in the database, with simple error handling to show which inputs the user needs to edit for a successful post.
- Update: Hikinglp has a clean and simple way to edit a user's Albums, and has simple error handling to show what input the user needs to edit to successfully edit this user's Albums.
- Delete: Hikinglp has a clear and concise way to delete Albums from this user

## As a guest user
- Read: Hikinglp has a clear and straightforward way to see all public albums, but does not allow a guest user to create, update and delete Albums, and see private Albums


# Other function
## Search
- Search for a location/position by their name and address
- Filter the result with distance range and rating on the search results page

## API for Maps (Powered by Google Map)
- The map displays all of the locations that fit the search parameters while browsing the search results page.
- When a user is on a location/post information page, they may click on a "Get Directions" button to be taken to a page with a huge Google map where they can input their starting point.

## Talking
- Chat with virtual assistants on Hikinglp to get Hiking related advice (Powered by OpenAI)

Following - Partial CRD
- R: Registered and logged-in users can see the users to whom I follow and find people to or follow if I don't have any people to follow - C: Registered and logged-in users can follow other users to see their Posts in my feed D: Registered and logged-in users can unfollow users to not see their Posts in my feed