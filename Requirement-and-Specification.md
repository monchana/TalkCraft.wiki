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

## User Interface