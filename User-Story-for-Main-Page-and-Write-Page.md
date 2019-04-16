<Format>
Story # - 
Feature: 
Actors: 
Precondition
Trigger: 
Scenario
Exception
Acceptance Test
  Given 
  When 
  And 
  Then 
  And
Iteration

By Hyunsoo Na

Story # 1 Sign Up 
Feature: go to signup page 
Scenario: Trying to sign up
Acceptance Test
  Given: I am at the Main Page 
  When: I click on the signup button
Then: I enter the signup page
And: I type my information on each blanks
And : I press the button Submit button
Then: I am able to signup and move to main page
Iteration

Story #2 Sign In 
Feature: Signing In 
Scenario: Trying to sign in to the homepage
Acceptance Test
  Given: I am at the Main Page  
  When: I click on the signin button
Then: Signin Page pops up
And: I type my id and password and press signin
Then: I sign in and return to MainPage
Iteration

Story #3 Main Page hot topics
Feature: Navigating
Scenario: Looking around if there is any interesting topic 
Acceptance Test
  Given: At the Main Page, check banner or list of hot topics
When: I read through topics 
And: I click one of the topics on list or banner
Then: I move to the topic detail page
Iteration

Story #4 Main Page tabs
Feature: Moving to List Main page
Scenario: Clicking one of the tabs in Main Page index
Acceptance Test
  Given: Located at Main page, see tabs 
When: I click on one of the tabs on either Debate / Yes or No / Ranking
Then: I move to Main list Page of Debate / Yes or No or I move to ranking page
Iteration

Story #5 My Page
Feature: Easily going to my previous history page
Scenario: Reading my page 
Acceptance Test
  Given: I see my participation log in my page
  When: I click on one of the topic that I participated 
Then: I move to the topic detail page 
Iteration

Story #6 Write Page
Feature: Find Picture 
Scenario: Finding picture for writing page 
Acceptance Test
  Given: I am looking forward to post pictures on my topic
When: I press on Find Pic Button
Then: Find Pic page pops up, showing directory of my computer
And: I select one of the picture
And: I click confirm button
Then: The pop up window disappears and I go back to write page 
Iteration

Story #7 Write Page
Feature: Make topic page without picture
Scenario: posting topic page without attaching picture file
Acceptance Test
  Given: I filled short text description, however I did not post picture
When: I press on Post
Then: Creates a topic page without picture posting 
Iteration

Story #8 Write Page 
Feature: Create write page
Scenario: Creating write page without fulfilling requirement 
Acceptance Test
  Given: I did not fill out few requirements in write page
  When: I click Post
Then: Write Page refreshes telling to fill out all requirement 
Iteration

Story #9 Write Page
Feature: Cancel writing
Scenario: canceling what I am posting
Acceptance Test
  Given: I am at write page 
  When:  I click on cancel button
Then: Pop Up shows up asking if I am really canceling writing
And: I click on Yes
Then: I return to Main List page 
Iteration

Story #10 Category Selection
Feature: select category in write page
Scenario: Trying to select category in write page 
Acceptance Test
  Given: I am located at write page
  When: I click choose category tab
Then: list of categories show up
And: I choose and click on one of the categories 
Then: list closes
Then: category is chosen. 
Iteration

Story #11 Write Page 
Feature: Complete making write page
Scenario: Fulfilling all requirement for making write page
Acceptance Test
  Given: I am write page and filled all requirements
When: I click Post button
Then: Page is shown in Main list page with two pictures and text at top of pictures
Then: Title of my topic is added to my Page topic list  
Iteration

