## Post Creation:
As a user, I want to be able to share my thoughts with my community.   
o    Given that I am logged into my account. 
o    And I am on the home page. 
o    When I click the “New Post” button at the top of the page. 
o    Then I should see a drawer pop up on the side. 
o    And an input for what thoughts I want to share. 
o    When I type something out. 
o    And click “create post”.   
o    Then I should receive a confirmation dialog that my post was created. 
o    And see my post visible on the home page. 

As a user, I want to be able to announce my events to my community.  
o    Given that I am logged into my account. 
o    And I am on the events page. 
o    When I click the “New Event” button at the top of the page. 
o    Then I should see a drawer pop up on the side. 
o    And inputs for what event I want to announce. 
o    When I fill in these details, like event name, description, time, location, etc.  
o    And click “create event”. 
o    Then I should receive a confirmation dialog that my event was created. 
o    And see my event visible on the events page     
As a user, I want to be able to sell items within my community.    
o    Given that I am logged into my account. 
o    And I am on the marketplace page. 
o    When I click the “New Listing” button at the top of the page. 
o    Then I should see a drawer pop up on the side. 
o    And inputs for what item I want to place for sale. 
o    When I fill in these details, like item name, price, my contact, etc.    
o    And click “create listing”.   
o    Then I should receive a confirmation dialog that my listing was created. 
o    And see my item  for sale on the marketplace page.  
As a user, I want to be able to determine who sees my post. 
o    Given that I am logged into my account
o    And I am in the process of creating an event, post, or marketplace listing
o    Then I should see an option to select the visibility
o    When I select “friends only”
o    And click the submit button
o    Then the posts displayed should only be visible to friends I have made

## Post Interaction:
As a user, I want to be able to show my support to posts. 
o    Given that I am logged into my account
o    And I am on the home page
o    And there are posts available for me to see
o    When I click the “Like”  button on a post
o    Then the post should be displayed as a post that I have liked
As a user, I want to be able to engage with posts. 
o    Given that I am logged into my account
o    And I am on the home page
o    And there are posts available for me to see
o    When I click the “Comment”  button on a post
o    Then I should be prompted with the option to type a comment
o    When I type a comment out
o    And press the “submit” arrow button
o    Then I should see my comment displayed as part of the post
As a user, I want to be able to see posts from my community.
o    Given that I am logged into my account
o    When I go the home page, marketplace page, or events page
o    And there are posts available that have been made
o    Then I should be able to see these posts
o    And information relevant to them, like the author, description, etc.

As a user, I want to be able to search for posts in my community. 
o    Given that I am logged into my account
o    When I go the home page, marketplace page, or events page
o    Then I should see a search bar at the top
o    When I type into the search bar
o    Then the posts displayed should be filtered based on their title, content, author, etc.
o    And I should only see posts that fit some criteria of what I’ve searched for

## Account Management:
As a user, I want to be able to log in to access my profile. 
o    Given that I am a registered user and have an account
o    And I am at the login page
o    When I enter my correct email and password
o    And click on the “log in” button
o    Then I should be redirected to the home page of my community
o    And I can see my community’s posts displayed

As a user, I want to be able to create an account so I can tie information to my profile. 
o    Given that I do not have an account 
o    And I am on the login page
o    When I click on the “get started button”
o    Then I should be able to go through a signup process
o    And fill out my email, password, address, community, and optional profile fields
o    Then I should be able to create my account with this information
o    And I should receive a confirmation email with a verification code
o    When I verify my account with the correct code
o    Then I should be redirected to the home page of my community with my new account
As a user, I want to be able to change my user information to better reflect my current status. 
o    Given that I am logged into my account
o    When I go to my “profile” page
o    And click on the “customize” button
o    Then I should be able to edit my profile picture, name, bio, and other user info
o    When I click on the submit changes button
o    Then I should see a confirmation message that my profile has been updated
o    And my new information should be visible to me and others

As a user, I want to be able to switch between the communities I joined. 
o    Given that I am logged into my account
o    And part of more than one community
o    When I go to my “communities” page
o    And click “select” on a community I don’t have currently selected
o    Then I should be switched over to that community 
o    And be able to see posts, events, items for sale, and people from that community throughout the app
As a user, I want to be able to join other communities near me.
o    Given that I am logged into my account
o    And have less than 3 communities
o    When I go to my “communities” page
o    And click on the “add new” button
o    Then I should be able to see a list of relevant communities near me to join
o    When I click on a community I want to join
o    And click the submit button
o    Then I should see a confirmation message that I have joined that community
o    And see the new community in my list of communities as an option to select

## People Interaction
As a user, I want to be able to make friends within my community:
o    Given that I am a registered user and have an account and I am logged into the Neighbourhood app and I am on the home page
o    When I click on the “People” tab on the left-hand side navigation menu
o    Then I should be able to see all people within my community
o    When I click “Add Friend” on one of the people in the list
o    Then I should be able to send this person a friend request
o    When that person accepts my friend request
o    Then I will become friends with that person

As a user, I want to be able to see who my friends are:
o    Given that I am a registered user and have an account and I am logged into the Neighbourhood app and I am on the home page
o    When I click on the “People” tab on the left-hand side navigation menu
o    And then click on the “Friends” tab under the “People” title
o    Then I should be able to see all my current friends on Neighbourhood

As a user, I want to be able to search for people within my community:
o    Given that I am a registered user and have an account and I am logged into the Neighbourhood app and I am on the home page
o    When I click on the “People” tab on the left-hand side navigation menu
o    And then click on the “Search” input field beside the sort filter
o    And then type a username/first name and last name of a person I want to search for into the “Search…” input field with the magnifying glass icon besides the sort filter
o    Then I should be able to see all people that match my search criteria that I inputted into the search field