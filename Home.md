# Welcome to the Productoro wiki!

[[https://github.com/cse112-sp22-group5/cse112-sp22-group5/blob/master/admin/cse112/misc/Team_Logo.jpg|alt=octocat]]
## Meet the 10x Racoons!

* Allan Tan
* Baha Keskin
* Elysia Chang
* Ethan Wadsworth
* Evan Puzon
* Jasmine Chen
* Mudit Bajaj
* Them Dang

## Productoro
Productoro is a new Pomodoro Timer application. Using the Pomodoro technique, Productoro breaks down work in to intervals called pomos as a means to enhances user time management and increase user productivity and focus. 
[Productoro Link](https://productoro-b340e.web.app/)
[Demo Video Link](https://youtu.be/HGqff-ElEuk)

## Purpose
People are always striving to increase their productivity levels. Therefore, maximizing the amount of work completed within a time frame is the major problem. However, another part of the problem is that a lack of focus leads to lack of productivity. People become distracted and tired while working for a long period without breaks. Thus, Productoro intends to address these related issues regarding productivity and focus together.

## How to use?
To use Productoro, follow these steps:
1. Press **Start** to begin your pomodoro timer. Your first pomo will begin and the timer will begin counting down from 25 minutes.
2. After 25 minutes, the timer will stop and transition into your short, five minute break. You must click **Start** to begin the five minute break. At the end of the break, the timer will transition back into showing a countdown from 25 minutes.
3. The pomos and breaks will continue to automatically transition with a long break occurring after every fourth pomo. During a pomo, **Reset** can be pressed to restart the current pomo. **Start** must be pressed again to begin the countdown on the timer. 

Users can also customize the length of their time limits and their keyboard shortcuts and notifications preferences using the sidebar on the left side of the screen and clicking the settings icon.

## Features
Here is a list of features that come with productoro:
- Countdown Timer 
- Start/Reset Buttons 
- Work, Short break, and Long break states 
- Color changes at different states
- Streak and Total Counters 
- Progress Bar 
- Break Reminders 
- Alarm 
- Banner Notifications 
- Keyboard shortcuts
- User walkthrough
- Settings sidebar panel to change times for different sessions and turn alarm and keyboard shortcuts on/off 
- Responsive Design
- Task List
- Timer Customization

## Build status
Last update: 06/08/2022

All Cypress tests can be found at [<code>./cypress/integration/Productoro-Tests/UI-test.js</code>](./cypress/integration/Productoro-Tests/UI-tests.js).

## Tech/framework used
Productoro is developed using Javascript, HTML, and CSS. Babel-Jest and Cypress frameworks are used for testing. EsLint and JSDoc were used as a part of the pipeline.

## Pre-Development Procedures
#### Brainstorming 
Brainstorming ideas was an integral part of our process. During our brainstorming sessions, we talked about potential users and what kind of features they would want to see. We also talked about what kind of features our team itself would like in our app. We also did some research by looking at exsiting pomodoro apps (web and mobile) to get an idea about potential features and themes. The brainstorming documents can be found at [<code>./specs/brainstorm</code>](./specs/brainstorm).

#### User Stories
After brainstorming different kinds of users, we narrowed down our target audience and developed user profiles for them. This helped us gauge what kind of features we would need to incorporate. Our target users are students, software engineers, teachers, and office workers. For instace, a student would like a non-distracting UI, a software engineering that always uses their keyboard would like keyboard control of the app, a teacher would like to customize time limits according to their class schedule and an office worker would like something that is easy to use. This helped us add features like keyboard shortcuts, customizable time limits, and instructions on how to use productoro to cater to our target audience. Detailed user stories can be found at [<code>./specs/users</code>](./specs/users).

#### System Diagrams 
We then created systems diagrams to map out the architecture of our app using the C4 model. The first is the context diagram that shows the big picture of who and what our app interacts with (users). Then we have the container diagram which shows how our app fits in with its environment. Finally we have the detailed Component diagram that shows the different components of our app and how they interact with each other. We also created an event model diagram that walks you through the flow of the app from the time a user logs and until they close the app. All these can be found at [<code>./specs/system-diagrams</code>](./specs/system-diagrams).

#### Interface Diagrams 
We also had an elaborate process to design the interface (UI) of our app. We started out by creating fat-marker sketches, progressed onto slightly more detailed wireframes and then finally created the high-fidelity diagrams that showcase what different features our app look like. These can be found at [<code>./specs/interface</code>](./specs/interface).
    

## Sprint Procedures
A sprint planning meeting is held at the beginning of each sprint. The tasks for that week are split up into gitHub issues and assigned different labels and sizes. Team Members are then allowed to pick what task they want to work on and the issues are then organized into a scrum board. The scrum consists of columns backlog, to do, in progress, verify (pull request), done. The issues are moved to their respective columns as progress is made. An example scrum board can be found at the projects tab.

At the beginning of each sprint a sprint-specific branch (i.e. sprint3) and feature-specific branches (i.e. customTimeLimits) should be created. Throughout the sprint, all team members should work on the feature-specific branch corresponding to their assigned issue. Throughout the sprint, multiple pull requests should be made from the feature-specific branches to the sprint-specific branch. The final pull request from a feature-specific branch to a sprint-specific branch should close the issue(s) related to the feature.

At the end of each sprint, a pull request should be made from the sprint-specific branch to the master branch.

The primary team leader is responsible for reviewing all pull requests, resolving merge conflicts (or delegating resolution to other team members), and approving the pull requests.

ADRs should be updated as the team decides on design changes. Each change should be well-documented in an ADR markdown document titled located in [<code>./specs/adr</code>](./specs/adr).

## Credits
