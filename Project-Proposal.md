# Comp 4350 Proposal – Neighbourhood 

## Project Summary and Vision 

Neighbourhood is a web app designed to strengthen local communities by connecting neighbors, fostering communication, and promoting local engagement. 

In a world that often feels disconnected, Neighbourhood is a platform that prioritizes proximity, creating a space for neighbors to share ideas, organize events, and support second-hand purchases.  

Neighbourhood envisions a world where technology brings people closer together rather than driving them apart. By focusing on local connections, our app aims to revive a sense of community, where neighbors become friends, and communities thrive through shared experiences, support, and collaboration. 

 
## Stakeholders 

The success of our project significantly influences the Development Team, as their efforts are closely tied to its overall performance. 

Community members stand at the forefront as the primary users of our application, shaping its impact and usability. 

Local Government and businesses play a vital role as secondary users, with the potential to have dedicated communities established in their name within the app. This not only enhances their engagement but also contributes to the app's broader ecosystem. 

 
## Core Features 

**Create Community Posts**
* As a user, I want to share thoughts with my neighbours so that I can encourage open dialogue in my community​.  
* As a user, I want to announce events to my neighbours so that I can promote them and boost attendance​.  
* As a user, I want to post items for sale so that I can reach interested neighbors and engage in a trusted, local marketplace​.  
* As a user, I want to determine who sees my content so that I can maintain privacy within my community​.  

**Interact With Posts**

* As a user, I want to see posts from my community so that I can easily stay informed on local discussions, events, and marketplace items. 
* As a user, I want to "like" interesting posts so that I can support them and make them more noticeable for others. 
* As a user, I want to be able to comment on posts so that I can communicate with those who posted and participate in conversation.  
* As a user, I want to search for posts in my community so that I can easily find content I'm interested in. 

**Connect With People**

* As a user, I want to make "friends" so that I can build meaningful connections within my community . 
* As a user, I want to see who my "friends" are so that I can easily keep track of my growing connections. 
* As a user, I want to see and search members in my community so that I can find neighbours to connect with.  
* As a user, I want to preview members' information so that I can see who I am connecting with.   

**Customize Your Public Presence**

* As a user, I want to set up a public profile so that others can see if they want to connect with me.  
* As a user, I want to be able to change my profile information so that I can better reflect my current status.  
* As a user in-between households, I want to be able to join additional communities so that I can see content from the different areas I frequently visit.  
* As a user in-between households, I want to switch between communities I've joined so that I can easily see content from the relevant community I'm in.  

**Manage Your Account**
* As a new user, I want to create an account so that I can personalize my experience and access my community from anywhere.  
* As a registered user, I want to log in so that I can access my profile and communities across devices.  
* As a registered user, I want my account to be secure so that others don't steal my information or identity.  
* As a registered user, I want to be able to edit my login details so that I can still access my account if my information changes.  

**Concurrency Management**
* As a developer, I want the application to be able to respond to at least 20 users with a total
of 200 requests per minute concurrently 

## Technologies 

**Front-end Tech:**

React: 
* Advantage: React is a JavaScript library for building user interfaces using a component-based architecture. Its virtual DOM and declarative syntax make it easy to create a performant application. 
* Usage: React can be employed for building the Neighbourhood app's interactive user interface. 

Next.js: 
* Advantage: Next.js is a React framework that simplifies the creation of server-rendered React applications with features like automatic code splitting and server-side rendering. It also aids performance and SEO optimization. 
* Usage: Next.js can be utilized to enhance the Neighbourhood app's performance by enabling server-side rendering for key pages and optimizing the application for search engine visibility. 

TypeScript: 
* Advantage: TypeScript adds static typing to JavaScript, catching potential errors during development and improving code maintainability. It provides better tooling and documentation for large-scale projects. 
* Usage: TypeScript can be employed in conjunction with React to enhance code quality and reduce the likelihood of runtime errors in the Neighbourhood app. 

Mantine: 
* Advantage: Mantine is a React component library that offers a set of well-designed and customizable UI components that allow us to accelerate development while maintaining a consistent look and feel. 
* Usage: Mantine can be used for Neighbourhood app's UI components, resulting in a cohesive design and saved development time. 

**Back-end & Deployment Tech:**

AWS Amplify: 
* Advantage: AWS Amplify is a full-stack development platform that simplifies database setup, deployment and management of applications. It integrates with various AWS services, providing authentication, API management, and hosting capabilities. 
* Usage: Amplify can be used to manage the Neighbourhood app's backend, including authentication, GraphQL API (via AWS AppSync), and deployment workflows, streamlining the development and deployment process. 

DynamoDB: 
* Advantage: DynamoDB is a NoSQL database service, providing scalability and low-latency performance. It is well-suited for applications with varying and rapidly growing datasets like ours. 
* Usage: DynamoDB can be utilized as the backend database for storing user data, community information, and other dynamic data structures within the Neighbourhood app. 

GitHub Actions: 
* Advantage: GitHub Actions automates the software development workflow, enabling continuous integration and deployment. It allows us to define custom workflows, run tests, and deploy your application directly from ourGitHub repository. 
* Usage: GitHub Actions can be configured to automate testing, build processes, and deployment workflows for the Neighbourhood app, ensuring a streamlined and efficient development process. 

Docker: 
* Advantage: Docker provides containerization, allowing us to package our application and its dependencies into a portable executable. It ensures consistency between development and production environments, simplifying deployment. 
* Usage: Docker can be used to containerize components of the Neighbourhood app, facilitating easier deployment, scaling, and maintaining consistency across different environments. 

AWS AppSync: 
* Advantage: AppSync simplifies the development of GraphQL APIs, providing real-time data synchronization and offline capabilities. 
* Usage: Ideal for building scalable and responsive applications with flexible data fetching using GraphQL which will help us as we transition ideas throughout the project. 

AWS Lambda: 
* Advantage: Lambda offers serverless computing, automatically scaling functions in response to events and charging only for compute time where free credits should suffice. 
* Usage: Great for building backend logic, processing events, and executing tasks without managing server infrastructure.
 
AWS Cognito: 
* Advantage: Cognito provides secure and scalable user authentication and authorization. 
* Usage: Essential for adding user sign-up, sign-in, and identity management to applications and securing access to AWS resources that merge well with our other technologies.
 
Node.js: 
* Advantage: Node.js is an efficient and lightweight runtime for executing JavaScript on the server side. 
* Usage: Commonly used for server-side development, especially in building scalable and high-performance web applications and APIs. 
 
 
## User Stories  

**Feature: Create Community Posts**
 
User Story: As a user, I want to share thoughts with my neighbours so that I can encourage open dialogue in my community.     
Given: The user is logged into the Neighbourhood app and has joined a community.    
When: The user navigates to the "Community" section and selects the community they desire to share their thoughts with.   
When: The user navigates to the “General Posts” section.   
When: The user writes their thoughts in the designated “Create New Post” or equivalent field.    
When: The user clicks on/enters the "Submit" or similar button to post their thoughts.    
Then: The user’s thoughts are successfully posted and appears in the selected community’s “General Posts” section.  
Then: The user's profile picture and username are associated with the post.  
Then: Other users can see the thoughts/post.  
  
  
User Story: As a user, I want to announce events to my neighbours so that I can promote them and boost attendance.   
Given: The user is logged into the Neighbourhood app and has joined a community.    
When: The user navigates to the "Community" section and selects the community they desire to share the event announcement with.   
When: The user navigates to the “Events” section.   
When: The user writes an announcement for their event in the designated “Create New Event” or equivalent field.     
When: The user clicks on/enters the "Submit" or similar button to post their announcement.     
Then: The user’s event announcement has been successfully posted and appears in the selected community’s “Events” section.  
Then: The user's profile picture and username are associated with the post.  
Then: Other users can see the announcement/post.  
Then: Other users can RSVP to the event by clicking on the “RSVP” or similar button associated with the post. 
  
User Story: As a user, I want to post items for sale so that I can reach interested neighbors and engage in a trusted, local marketplace.    
Given: The user is logged into the Neighbourhood app and has joined a community.  
When: The user navigates to the "Community" section and selects the community they desire to sell the item in. 
When: The user navigates to the “Marketplace” section. 
When: The user writes a sale posting for the item they desire to sell in the designated “Create New Listing” or equivalent field.  
When: The user clicks on/enters the "Submit" or similar button to post their item listing.  
Then: The user’s item listing has been successfully posted and appears in the selected community’s “Marketplace” section.  
Then: The user's profile picture and username are associated with the post.  
Then: Other users can see the listing/post.  
Then: Other users can buy the item by clicking on the “Purchase” or similar button associated with the post. 
  
User Story: As a user, I want to determine who sees my content so that I can maintain privacy within my community.   
Given: The user is logged into the Neighbourhood app and has joined a community.  
When: The user navigates to the "Community" section and selects the community they desire to make a post in. 
When: The user is under one of the following sections: general posts, events or marketplace.  
When: The user writes a post in the designated “Create New Post” or equivalent field.  
When: The user selects one of the following post visibilities: friends, community.   
When: The user clicks on/enters the "Submit" or similar button to create the post.     
Then: The user’s post has been successfully posted with their desired visibility and appears in the selected community in the desired section.  
Then: The user's profile picture and username are associated with the post.  
Then: Other users who are members of the selected visibility can see the announcement/post. 
 

**Feature: Interact With Posts**

User Story: As a user, I want to "like" interesting posts so that I can support them and make them more noticeable for others.  
Given The user is logged into the Neighbourhood app and is viewing a post.  
When The user clicks on a "Like" or similar button associated with the post.  
Then: The post's Like count is incremented.   
Then: The user's support is visually reflected, such as a change in the button state or the appearance of their profile picture among those who supported the post.  
 
User Story: As a user, I want to be able to comment on posts so that I can communicate with those who posted and participate in conversation.    
Given: The user is logged into the Neighbourhood app and is viewing a post.   
When: The user writes a comment in the comment section associated with the post.   
When: The user clicks on/enters the "Submit" or similar button to post the comment.   
Then: The comment is successfully posted and appears below the post.   
Then: The user's profile picture and username are associated with the comment.   
Then: Other users can see the posted comment.   
 
User Story: As a user, I want to see posts from my community so that I can easily stay informed on local discussions, events, and marketplace items.    
Given: The user is logged into the Neighbourhood app and has joined a community.   
When: The user navigates to the "Community" section or a similar area.   
Then: The user sees a feed of posts specifically from their selected community.   
Then: The posts are organized chronologically or using a relevant algorithm.   
Then: The user can scroll through and view posts from members within their chosen community.   
 
User Story: As a user, I want to search for posts in my community so that I can easily find content I'm interested in.    
Given: The user is logged into the Neighbourhood app.   
When: The user navigates to the "Search" section or initiates a search action.   
Then: The user can enter keywords, tags, or other search parameters related to the content they are looking for.   
Then: The search results specifically display posts from their selected community.   
Then: The search functionality provides relevant and accurate results based on the user's input.   
 
**Feature: Connect With People**   

User Story: As a user, I want make "friends" so that I can build meaningful connections within my community.   
Given: The user is logged into the Neighbourhood platform. 
When: The user is under one of the following sections: general posts, events or marketplace. 
Then: The user is able to view who created that post, event or marketplace listing and an associated button to send a friend request.  
Then: The user is able to click on that button to send the friend request to the author of that post, event or marketplace listing. 
Then: If the friend request is accepted, the user is then able to view that person’s posts in the friend’s section of the Neighbourhood platform. 
 
 
User Story: As a user, I want to see who my "friends" are so that I can easily keep track of my growing connections 
Given: The user is logged into the Neighbourhood platform. 
When: The user goes to their personal profile section. 
Then: The user is able to view a friends section that lists all their friends name and their profile picture. 
Then: The user is able to notice an unfriend button beside their friends name that allows them to unfriend that particular friend if they choose to do so. 
 

User Story: As a user, I want to see and search members in my community so that I can find neighbours to connect with  
Given: The user is logged into the Neighbourhood app and navigates to their "Community" section.  
When: The user uses the search function, entering keywords, names, or interests.  
Then: The search results display members of their community matching the search criteria.  
Then: Each result includes the member's profile picture and their name.  
Then: The user can initiate interactions such as sending friend requests or unfriending existing friends.  

User Story: As a user, I want to preview members' information so that I can see who I am connecting with.  
Given: There is someone else in my community and I can their name on a list of people in my community.  
When: The user clicks on their name in the list of people.  
Then: The user can see a modal or something similar showing their basic information.  

**Feature: Customize Your Public Presence**  

User Story: As a user, I want to set up a public profile so that others can see if they want to connect with me.    
Given: The user can see the list of people in my community and they aren't friends.  
When: The user clicks a button to friend anyone from the list.  
Then: The intended member should receive a friend request.  

User Story: As a user, I want to be able to change my profile information so that I can better reflect my current status.    
Given: The user has a valid account.    
When: The user clicks an edit button or something similar in their profile.  
When: The user enters valid new information for their profile.  
When: The user clicks save or something similar.  
Then: The user's information should be in accordance to the new information inputed.  

User Story: As a user in-between households, I want to be able to join additional communities so that I can see content from the different areas I frequently visit.  
Given: The user has a valid account.  
When: The user clicks communities or something similar.  
When: The user clicks on a button indicating the list of nearby communities.  
When: The user clicks join on an unjoined community.  
Then: The user should be apart of that community.  

User Story: As a user in-between households, I want to switch between communities I've joined so that I can easily see content from the relevant community I'm in.  
Given: The user has joined several communities.  
When: They click on another one of their communities within the communities tabs or something similar.  
Then: They should see content from that community only.  

**Feature: Manage Your Account**

User Story: As a new user, I want to create an account so that I can personalize my experience and access my community from anywhere  
Given: The user is not logged in to the Neighbourhood platform and sees the log in page.  
When: The user clicks “Create an Account”.  
Then: The user will input their personal information such as name, email address, phone number, postal code, city, etc. 
Then: The user will navigate to the next page where they will need to verify their email address through a code sent.   
Then: The user will enter the correct code sent to their email and navigate to the next page.  
Then: The user will select which community(ies) they would like to join based on their postal code which will suggest them nearby communities.   
Then: The user will confirm their communities.  
Then: The user will be logged in to the Neighbourhood platform as the newly created user.  
 
 
User Story: As a registered user, I want to log in so that I can access my profile and communities across devices 
Given: The user has a valid account with Neighbourhood and has not logged in and sees the log in page.  
When: The user clicks “Log in”.   
Then: The user will enter their valid account information (email and password).   
Then: The user will click “Log in”.  
Then: The user will be logged into the Neighbourhood platform.   
 
User Story: As a registered user, I want my account to be secure so that others don't steal my information or identity.  
Given: The user has a valid account with Neighbourhood and has not logged in.   
When: The user is not active.  
Then: The user’s account will not be able to be logged in from another device without the user’s permission.  
 
User Story: As a registered user, I want to be able to edit my login details so that I can still access my account if my information changes 
Given: The user is logged into the Neighbourhood platform.
When: The user clicks their profile settings button.  
Then: The user can navigate to the section where they can edit their account settings such as email address, phone number, name, etc. 
Then: The user will make a change to one or more of these settings and click “Save”.  
Then: A popup will show whether the account settings are saved or not depending on if the changes were successful, and if successful, the user’s account settings will change to reflect the user’s edits.   

 
## Architecture Block Diagram
![](https://github.com/br-cz/neighbourhood/blob/main/public/img/Neighbourhood%20Architecture%20Diagram.png)
 

 