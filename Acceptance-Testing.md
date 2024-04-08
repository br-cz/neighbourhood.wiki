## Post Creation:

##### As a user, I want to be able to share my thoughts with my community

* Given that I am logged into my account  
* And I am on the home page  
* When I click the “New Post” button at the top of the page  
* Then I should see a drawer pop up on the side  
* And an input for what thoughts I want to share  
* When I type something out  
* And click “create post”  
* Then I should receive a confirmation dialog that my post was created  
* And see my post visible on the home page  

##### As a user, I want to be able to announce my events to my community

* Given that I am logged into my account
* And I am on the events page
* When I click the “New Event” button at the top of the page
* Then I should see a drawer pop up on the side
* And inputs for what event I want to announce
* When I fill in these details, like event name, description, time, location, etc.
* And click “create event”
* Then I should receive a confirmation dialog that my event was created
* And see my event visible on the events page

##### As a user, I want to be able to sell items within my community

* Given that I am logged into my account
* And I am on the marketplace page
* When I click the “New Listing” button at the top of the page
* Then I should see a drawer pop up on the side
* And inputs for what item I want to place for sale
* When I fill in these details, like item name, price, my contact, etc
* And click “create listing”
* Then I should receive a confirmation dialog that my listing was created
* And see my item for sale on the marketplace page

##### As a user, I want to be able to determine who sees my post

* Given that I am logged into my account
* And I am in the process of creating an event, post, or marketplace listing
* Then I should see an option to select the visibility
* When I select “friends only”
* And click the submit button
* Then the posts displayed should only be visible to friends I have made

## Post Interaction:

##### As a user, I want to be able to show my support to posts

* Given that I am logged into my account
* And I am on the home page
* And there are posts available for me to see
* When I click the “Like” button on a post
* Then the post should be displayed as a post that I have liked

##### As a user, I want to be able to engage with posts

* Given that I am logged into my account
* And I am on the home page
* And there are posts available for me to see
* When I click the “Comment” button on a post
* Then I should be prompted with the option to type a comment
* When I type a comment out
* And press the “submit” arrow button
* Then I should see my comment displayed as part of the post

##### As a user, I want to be able to see posts from my community

* Given that I am logged into my account
* When I go the home page, marketplace page, or events page
* And there are posts available that have been made
* Then I should be able to see these posts
* And information relevant to them, like the author, description, etc.

##### As a user, I want to be able to search for posts in my community.

* Given that I am logged into my account
* When I go the home page, marketplace page, or events page
* Then I should see a search bar at the top
* When I type into the search bar
* Then the posts displayed should be filtered based on their title, content, author, etc.
* And I should only see posts that fit some criteria of what I’ve searched for

## Account Management:

##### As a user, I want to be able to log in to access my profile.

* Given that I am a registered user and have an account
* And I am at the login page
* When I enter my correct email and password
* And click on the “log in” button
* Then I should be redirected to the home page of my community
* And I can see my community’s posts displayed

##### As a user, I want to be able to create an account so I can tie information to my profile.

* Given that I do not have an account
* And I am on the login page
* When I click on the “get started button”
* Then I should be able to go through a signup process
* And fill out my email, password, address, community, and optional profile fields
* Then I should be able to create my account with this information
* And I should receive a confirmation email with a verification code
* When I verify my account with the correct code
* Then I should be redirected to the home page of my community with my new account

##### As a user, I want to be able to change my user information to better reflect my current status.

* Given that I am logged into my account
* When I go to my “profile” page
* And click on the “customize” button
* Then I should be able to edit my profile picture, name, bio, and other user info
* When I click on the submit changes button
* Then I should see a confirmation message that my profile has been updated
* And my new information should be visible to me and others

##### As a user, I want to be able to switch between the communities I joined.

* Given that I am logged into my account
* And part of more than one community
* When I go to my “communities” page
* And click “select” on a community I don’t have currently selected
* Then I should be switched over to that community
* And be able to see posts, events, items for sale, and people from that community throughout the app

##### As a user, I want to be able to join other communities near me.

* Given that I am logged into my account
* And have less than 3 communities
* When I go to my “communities” page
* And click on the “add new” button
* Then I should be able to see a list of relevant communities near me to join
* When I click on a community I want to join
* And click the submit button
* Then I should see a confirmation message that I have joined that community
* And see the new community in my list of communities as an option to select

## People Interaction

##### As a user, I want to be able to make friends within my community:

* Given that I am a registered user and have an account and I am logged into the Neighbourhood app and I am on the home page
* When I click on the “People” tab on the left-hand side navigation menu
* Then I should be able to see all people within my community
* When I click “Add Friend” on one of the people in the list
* Then I should be able to send this person a friend request
* When that person accepts my friend request
* Then I will become friends with that person

##### As a user, I want to be able to see who my friends are:

* Given that I am a registered user and have an account and I am logged into the Neighbourhood app and I am on the home page
* When I click on the “People” tab on the left-hand side navigation menu
* And then click on the “Friends” tab under the “People” title
* Then I should be able to see all my current friends on Neighbourhood

##### As a user, I want to be able to search for people within my community:

* Given that I am a registered user and have an account and I am logged into the Neighbourhood app and I am on the home page
* When I click on the “People” tab on the left-hand side navigation menu
* And then click on the “Search” input field beside the sort filter
* And then type a username/first name and last name of a person I want to search for into the “Search…” input field with the magnifying glass icon besides the sort filter
* Then I should be able to see all people that match my search criteria that I inputted into the search field
