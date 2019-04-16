# Requirement and Specification
## Revision Bullet List

## Abstract

## Customer

## Competitive Landscape

## User Stories
1.  
Story: debate page  
Feature: ready and start debate  
Actors: captains of the debate  
Scenario: captains are ready, then debate is started  
Acceptance Test:  
* Given | captains are assigned  
* And | it is the start time of the debate  
* When | majority of captain pushed ready button  
* Then | start the debate  

Iteration:   

2.  
Story: debate page  
Feature: write comment for commit  
Actors: captains of the debate  
Scenario: captain writes comment for commit  
Acceptance Test:  
*  Given | captains are assigned  
*  And | debate is already started  
*  When | captain writes comment for commit and push commit  
*  Then | vote for commit starts  

Iteration:  

3.  
Story: debate page  
Feature: vote for commit  
Actors: captains of the debate  
Scenario: captains vote for commit  
Acceptance Test:  
*  Given | one captain writes comment for commit  
*  And | pushed commit  
*  When | majority of captains pushed commit  
*  Then | the comment is on vote for debater  

Iteration:  

4.  
Story: debate page  
Feature: debater's vote for commit  
Actors: debaters of the debate  
Scenario: debaters vote for commit  
Acceptance Test:  
*  Given | majority of captains voted comment for commit  
*  When | majority of debaters pushed 'good' to the comment for commit  
*  Then | the comment is on the common page  

Iteration: 

5.
Story: Debater page pop up
Feature: go to debate observer page 
Scenario: watch debate page as observer
Acceptance Test
* Given: I see a popup page with two options 
* When: I click on observer
* Then: I enter the observer page

Iteration:

6.
Story: Debate observer page 
Feature: change vote 
Scenario: changing the vote while debate is going on
Acceptance Test
* Given: I see yes and no bottoms on top 
* When: If I like to change my vote to no, so I click on No bottom
* Then: I should see votes for yes decreased by one and votes for No increased by one

Iteration:

7.
Story: debate page
Feature: comment 
Scenario: write a comment 
Acceptance Test
* Given: I see a comment bar down the page and write bottom
* When: I write a comment 
* And: click on write
* Then: my comment is on observer’s chatroom (If I voted yes my comment color is green and if I vote for No my comment is yellow and If I did not vote my comment will be gray and I cannot like or dislike my own comment)

Iteration:

8.
Story: debate page
Feature: like comment
Scenario: like another user comment 
Acceptance Test
* Given: I see a like bottom 
* When: I click on like bottom
* Then: the number of likes of that comment increases by one 

Iteration:

9.
Story: debate page
Feature: dislike comment
Scenario: dislike another user comment
Acceptance Test
* Given: I see a dislike bottom
* When: I click on dislike bottom 
* Then: the number on dislikes increases 

Iteration:

10.
Story: debate page
Feature: cancel like 
Scenario: cancel my like 
Acceptance Test
* Given: I see a comment and like bottom
* When: I press on like bottom again or press on dislike
* Then: number of likes decreases by one 

Iteration:

11.
Story: debate page
Feature: cancel dislike 
Scenario: cancel my dislike 
Acceptance Test
* Given: I see a comment and dislike bottom
* When: I press on dislike bottom again or press on like
* Then: number of dislikes decreases by one 

Iteration:

12.
Story: report a comment 
Feature: report 
Scenario: report Inappropriate comment 
Acceptance Test
* Given: I see an Inappropriate comment and a report bottom on it
* When: I click on report 
* Then: I should see a popup asking me to choose the one of the reasons for reporting 
* When: I click on one of the reasons 
* Then: I should see a pop up with thank you message on it

Iteration:

13.
Story: Debate result page
Feature: Final voting
Scenario: vote again to view the debate results
Acceptance Test
* Given: I see a pop up that asks me to vote in 10 seconds 
* When: I click on one of bottoms 
* Then: after 10 seconds I should see another popup that show me the winner of debate and has a bottom that links me to result page
* When: I press on check result
* Then: I see the result page 

Iteration:

14.
Story: Debate result page
Feature: view history of debate chat room 
Scenario: see the debate main chatroom 
Acceptance Test
* Given: I see two chatrooms on the page and two choose bars 
* When: I click on one of the chatroom’s choose bar 
* Then: I should see a list of main debate chatroom, Yes moderator’s chat room, No moderator’s chatroom and observers chatroom
* When: I click on the debate main chat room
* Then: I should see the debate main chatroom history 

Iteration:

15.
Story: Debate result page
Feature: scroll down 
Scenario: view all the messages in the chatroom
Acceptance Test
* Given: I see a vertical bar and a bottom on it
* When: I click on bottom and drag it down
* Then: I should see whole messages 

Iteration: 

## User Interface