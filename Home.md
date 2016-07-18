# Intro
Welcome to the JCFSiteBuild wiki! :grinning:

At this time all information on the wiki is included on this initial page. :relieved: 

## Helpful Definitions / Abbreviations
The project roles and how the tasking/testing is divided into *"domains"*  
**TW** = Tech Writer,  
**ST** = Site Tech,  
**PM** = Project Manager,  
**GD** = Graphic Designer  

Other  
**Requirements**: Define what the customer wants the product to do or to contain  
**Retrospective**: A meeting to recap what did or did not go well over the last sprint  
**Tagup**: A 15min meeting to which answers the following 3 questions (1) What did I do? (2) What do I plan on doing? (3) What do I need help with?   
**Version Control**: software designed to maintain the history of changes to a file, allowing ability to revert to previous revisions  
**Test Suite**: A logical grouping of test cases   
**Test Case**: A single, stand-alone instance of a "test"  

## AGILE 
This project will incorporate...

* Bi-weekly meetings:   
> 15min retrospective - *How do we think we're doing?*  
> 15-30min customer tagup - *How does the customer's think we're doing?*  

* 2 Week Sprint Cycles  
> Tasking happens on a weekly basis 

* A standard 'Work In Progress' (WIP) Board Workflow:   
> Tasks from Backlog -> Assigned -> In Progress -> Awaiting Review -> Complete  

Manifesto: http://agilemanifesto.org/principles.html 

## Requirements 
Are tracked through a version controlled excel file - [Product Quality Matrix](https://docs.google.com/spreadsheets/d/1rY9Aj63TqRNXvonO3I-tLNMu9ZukTQHzyir2o1Jcjjc/edit?usp=sharing "Google Sheet"). This excel file will have the following 3 tabs:
  
1. Initial Requirements 
2. Requirements to Tasking to Test Map
3. Task Critical Path 

**Tab 1 Format**   
Req # | User Story | Req Summary | Req Description | Test Suite #

**Tab 2 Format**    
Req # | ECD | Est. Completion | Task # | Task Domain | Task Summary | Task Description | Test Case #(s)

**Tab 3 Format**    
[image of the critical path example]

## Tasking 

#### Basic Principles
Defined through a web-based virtual "pin up" board called [Trello!](https://trello.com)

![alt text][trello]

[trello]: https://github.com/shortsircutz/JCFSiteBuild/tree/master/Images/how_to_task_remotely.PNG "Site Image"

Every task we need to complete    
> ...Starts its life as a Trello Card    
> ...Maps to a Task # (*Product Quality Matrix*)  
> ...Implicitly, also maps to a Requirement (*Product Quality Matrix*)

Where,
> A task = a layout or image of a layout, written content, a screen of a completed page, markup/code, a plugin, an image, or any other component part of the website. 

And,
each task transitions through the following stages:  
* **Backlog**: Contains every task we define from the customer requirements 
* **Assigned**: Your task for the week (Sunday to Sunday)
* **In Progress**: Tasks that are currently under work
* **Waiting for Review**: Tasks that are completed and need review
* **Completed**: Tasks that passed review

#### A story  
... Project manager reviews your weekly hours  
... Project manager assigns tasks from the `Backlog` based on hours  
... Project manager marks the `Assigned` card with the assignee's name  
... Team members look at their task(s) for the week  
... Team members move their task into `In Progress`    
... Team member completes a task and moves it into `Waiting For Review`  
... Team member then `Reviews` other pending `Waiting for Review` items   
... Team member moves onto next task  
... Project manager moves reviewed tasks for the `Completed` column  

***Note**: if no additional task assigned, either ask PM or pull a relevant task from the backlog*

![alt text][usage]

[usage]: https://github.com/shortsircutz/JCFSiteBuild/tree/master/Images/trello_feature_explanation.png "Site Image"

#### Trello Features Usage
* **Labels**:   
> `Red` = Task Past Due   
> `Purple` = Assignee Needs Help (must leave comment)  
> `Gray` = Item reviewed and there are recommended changes (see review section)  
> `Green` = Assignee has finished recommended changes and wants a second review (see review section)  
* **Summary**: Task Summary with the Task Domain appended, e.g., "[TW] This is a tech writing task"
* **Assignee**: Everyone has a unique letter combination
* **Checklists**: Review Findings OR Sub-Components of the Task 
* **Link/Attachments**: Add a link to item in shared repository OR Add work item directly

## Review

#### Process: 
... Look for your Team Member Designation in the Reviewer 1 column of the Reviewer Mapping Table   
... Look for work items completed by the teammate you are assigned to review   
... Review these work items using the best practices listed below    
... Mark the item gray if it needs any rework or green if it's good to go  

#### Best Practices

![alt text][review]

[review]: https://github.com/shortsircutz/JCFSiteBuild/tree/master/Images/review_example.PNG "Site Image"

#### Reviewer Mapping 

Assignee | Reviewer 1 | Reviewer 2 | Team Member
---------| -----------| ---------- | -----------
TW 1 | TW 2 | PM | **TW1** = TBD
TW 2 | TW 1 | PM | **TW2** = TBD
ST 1 | ST 2 | PM | **ST1** = TBD
ST 2 | ST 1 | PM | **ST2** = TBD
GD 1 | GD 2 | PM | **GD1** = TBD
GD 2 | GD 1 | PM | **GD2** = TBD

## Testing 
Is also tracked through a version controlled excel file - [Test Matrix] (https://docs.google.com/spreadsheets/d/1UDKqwcJKeKY8Hjk5fJghStAvtB963eJllWps8_K8k_I/edit?usp=sharing "Google Sheet") 

[image of test matrix] 

Here's how the sheet is organized:
> The Test Matrix is divided by 1 sheet per domain: Writing, Graphics/Design, and Technical (3 total sheets)   
> The Top row in each tab contains the name of the Test Suite, e.g., "About Box" or "Browser Compatibility"  
> The Column of each Test Suite contains the Test Suite's Test Cases  
> Each Test Case has a Test # + Test Summary on one row and a Test Description on the row below it  

Here's how each test is defined:
* **Parent (Test Suite)**: Defined in first row, all tests in suite added to the parent column
* **Test #**: In the form `<Domain Abbrv>.<Suite #>.<Test #>`, e.g., "TW.1.3"
* **Test Summary**: A short explanation of test
* **Test Description**: A brief summary/list of the test's verification points

**Verification Points** = The quantifiable (measurable) and repeatable check the tester uses to verify that the product meets the customer expectations
> **VP1**: The 2Gal flush capacity setting on the toilet does not clog with up to a 15 cubic inch volume sponge (kitchen, standard) flushed. 

And, the status of the test is tracked through the following colors:
* `Red`: Failed, test found a defect
* `Blue`: Incomplete, needs clarification/help
* `Green`: Passed, no issues found when checking each VP
* `Yellow`: Ready, test not yet run

#### Bugs
[IN PROGRESS] 

#### Test Process
[IN PROGRESS] 