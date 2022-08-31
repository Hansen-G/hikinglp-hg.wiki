# New Account Creation/Guest User/Login/Logout
- New users can create an account
- Guest users cannot post and comment without creating an account or logging in
- Registered users can log in and out of their accounts
- Registered users can post, comments and pictures on Tweets
- Registered logged in users are directed to their homepage/feed
- Logged out users are directed to the logged out home page

# Demo user login
- Guest users are able to log in as a demo user to test site functionality

# Locations - full CRUD
- R: All users can see all locations
- C: Registered and logged in users can create locations
- E: Registered logged in users can edit their locations
- D: Registered logged in users can delete their locations
- R: Guest users cannot edit, create or delete locations

# Posts - full CRUD
- R: All users can see other users Posts
- C: Registered and logged in users can create Posts for a location or not
- E: Registered logged in users can edit their Posts
- D: Registered logged in users can delete their Posts
- R: Guest users cannot edit, create or delete Posts

# Comments - full CRUD
- R: All users can see other user comments
- C: Registered and logged in users can create comments under Posts
- E: Registered and logged in users can edit their comments on Posts
- D: Registered logged in users can delete their comments on Posts
- R: Guest users cannot edit, create or delete comments

# Albums - full CRUD
- R: All users can see other users' public albums
- C: Registered and logged-in users can create albums for locations or themself
- E: Registered and logged-in users can edit their albums
- D: Registered logged-in users can delete their albums
- R: Guest users cannot edit, create or delete albums



# Other functions

## Search
- Search for a location/position by their name and address
- Filter the result with distance range and rating on the search results page

## Following - Partial CRD
R: Registered and logged-in users can see the users to whom I follow and find people to or follow if I don't have any people to follow
C: Registered and logged-in users can follow other users to see their Posts in my feed
D: Registered and logged-in users can unfollow users to not see their Posts in my feed

## API for Maps
- The map displays all of the locations that fit the search parameters while browsing the search results page.
- When a user is on a location/post information page, they may click on a "Get Directions" button to be taken to a page with a huge Google map where they can input their starting point.

## Talking
- Chat with virtual assistants on Hikinglp to get Hiking related advice
