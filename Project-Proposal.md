# Comp 4350 Proposal – Neighbourhood 

## Project Summary and Vision 

Neighbourhood is a web app designed to strengthen local communities by connecting neighbors, fostering communication, and promoting local engagement. 

In a world that often feels disconnected, Neighbourhood is a platform that prioritizes proximity, creating a space for neighbors to share ideas, organize events, and support secondhand purchases.  

Neighbourhood envisions a world where technology brings people closer together rather than driving them apart. By focusing on local connections, our app aims to revive a sense of community, where neighbors become friends, and communities thrive through shared experiences, support, and collaboration. 

 
## Stakeholders 

The success of our project significantly influences the Development Team, as their efforts are closely tied to its overall performance. 

Community members stand at the forefront as the primary users of our application, shaping its impact and usability. 

Local Government and businesses play a vital role as secondary users, with the potential to have dedicated communities established in their name within the app. This not only enhances their engagement but also contributes to the app's broader ecosystem. 

 
## Core Features 

**Account Management:**

* As a user, I want to be able to log in to access my profile. 
* As a user, I want to be able to create an account so I can tie information to my profile. 
* As a user, I want to be able to change my user information to better reflect my current status. 
* As a user, I want to be able to switch between the communities I joined. 
* As a user, I want to be able to join other communities near me. 

**Post Interaction**

* As a user, I want to be able to show my support to posts. 
* As a user, I want to be able to engage with posts. 
* As a user, I want to be able to see posts from my community.  
* As a user, I want to be able to search for posts in my community. 

**Post Creation**

* As a user, I want to be able to share my thoughts with my community. 
* As a user, I want to be able to announce my events to my community.  
* As a user, I want to be able to sell items within my community.  
* As a user, I want to be able to determine who sees my post. 

**People Interaction**

* As a user, I want to be able make friends within my community. 
* As a user, I want to be able to see who my friends are. 
* As a user, I want to be able to search for people in my community. 
 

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

**Feature: Interact With Posts**

User Story: As a user, I want to be able to show my support to posts 
Given The user is logged into the Neighbourhood app and is viewing a post. 
When The user clicks on a "Like" or similar button associated with the post. 
Then: The post's Like count is incremented.  
Then: The user's support is visually reflected, such as a change in the button state or the appearance of their profile picture among those who supported the post. 
 
User Story: As a user, I want to be able to engage with posts 
Given: The user is logged into the Neighbourhood app and is viewing a post. 
When: The user writes a comment in the comment section associated with the post. 
When: The user clicks on/enters the "Submit" or similar button to post the comment. 
Then: The comment is successfully posted and appears below the post. 
Then: The user's profile picture and username are associated with the comment. 
Then: Other users can see the posted comment. 
 
User Story: As a user, I want to be able to see posts from my community 
Given: The user is logged into the Neighbourhood app and has joined a community. 
When: The user navigates to the "Community" section or a similar area. 
Then: The user sees a feed of posts specifically from their selected community. 
Then: The posts are organized chronologically or using a relevant algorithm. 
Then: The user can scroll through and view posts from members within their chosen community. 
 
User Story: As a user, I want to be able to search for posts in my community 
Given: The user is logged into the Neighbourhood app. 
When: The user navigates to the "Search" section or initiates a search action. 
Then: The user can enter keywords, tags, or other search parameters related to the content they are looking for. 
Then: The search results specifically display posts from their selected community. 
Then: The search functionality provides relevant and accurate results based on the user's input. 
 

**Feature: Create Community Posts**
 
User Story: As a user, I want to be able to share my thoughts with my community.  
Given: The user is logged into the Neighbourhood app and has joined a community.  
When: The user navigates to the "Community" section and selects the community they desire to share their thoughts with. 
When: The user navigates to the “General Posts” section. 
When: The user writes their thoughts in the designated “Create New Post” or equivalent field.  
When: The user clicks on/enters the "Submit" or similar button to post their thoughts.  
Then: The user’s thoughts are successfully posted and appears in the selected community’s “General Posts” section.  
Then: The user's profile picture and username are associated with the post.  
Then: Other users can see the thoughts/post.  
  
  
User Story: As a user, I want to be able to announce my events to my community.   
Given: The user is logged into the Neighbourhood app and has joined a community.  
When: The user navigates to the "Community" section and selects the community they desire to share the event announcement with. 
When: The user navigates to the “Events” section. 
When: The user writes an announcement for their event in the designated “Create New Event” or equivalent field.  
When: The user clicks on/enters the "Submit" or similar button to post their announcement.  
Then: The user’s event announcement has been successfully posted and appears in the selected community’s “Events” section.  
Then: The user's profile picture and username are associated with the post.  
Then: Other users can see the announcement/post.  
Then: Other users can RSVP to the event by clicking on the “RSVP” or similar button associated with the post. 
  
User Story: As a user, I want to be able to sell items within my community.   
Given: The user is logged into the Neighbourhood app and has joined a community.  
When: The user navigates to the "Community" section and selects the community they desire to sell the item in. 
When: The user navigates to the “Marketplace” section. 
When: The user writes a sale posting for the item they desire to sell in the designated “Create New Listing” or equivalent field.  
When: The user clicks on/enters the "Submit" or similar button to post their item listing.  
Then: The user’s item listing has been successfully posted and appears in the selected community’s “Marketplace” section.  
Then: The user's profile picture and username are associated with the post.  
Then: Other users can see the listing/post.  
Then: Other users can buy the item by clicking on the “Purchase” or similar button associated with the post. 
  
User Story: As a user, I want to be able to determine who sees my post.  
Given: The user is logged into the Neighbourhood app and has joined a community.  
When: The user navigates to the "Community" section and selects the community they desire to make a post in. 
When: The user is under one of the following sections: general posts, events or marketplace.  
When: The user writes a post in the designated “Create New Post” or equivalent field.  
When: The user selects one of the following post visibilities: friends, community. 
When: The user clicks on/enters the "Submit" or similar button to create the post.  
Then: The user’s post has been successfully posted with their desired visibility and appears in the selected community in the desired section.  
Then: The user's profile picture and username are associated with the post.  
Then: Other users who are members of the selected visibility can see the announcement/post. 
 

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
 
 
 
User Story: As a user, I want to see and search members in my community so that I can find neighbors to connect with 
Given: The user is logged into the Neighbourhood app and navigates to their "Community" section. 
When: The user uses the search function, entering keywords, names, or interests. 
Then: The search results display members of their community matching the search criteria. 
Then: Each result includes the member's profile picture and their name. 
Then: The user can initiate interactions such as sending friend requests or unfriending existing friends. 
 

 
## Architecture Block Diagram
![](https://github.com/alborzk/neighbourhood/blob/main/Neighbourhood%20Architecture%20Diagram.png)
 

 