Describes how the development team has agreed to work together.

### Expectations
- Everyone needs to communicate when they cant live up to some of these expectations. Cant get to some meetings, having personal problems, etc. As long as it is communicated, it is fair.
- It is agreed we follow the Development Process specified below.
- All communication internally is handled on discord.
- All agreements should be documented on this wiki in one form or another.
- Courses are just as important as the project. This should be respected.
- Everyone should strive to do their best, but everyone also have the right to "offdays" or "offweeks" if necessary. If someone has an offday, a suppleant takes over.
- Everyone have the right to finish tasks on their own time (even weekends or late at night) or begin tasks they just find interesting.
- Following the last point. All work should be pushed to the respective pull request as  quickly as possible or, at latest, at the end of each workday, to increase transparancy.

### Development Process
The scrum framework is used as a base, where it receives some additions as inspired from Extreme Programming or our own additions.

The development process can therefore be described by 5 events and 3 artefacts. We also use the roles of scrum, but do add some more.
This writing should be a detailed description of how we work together, and should therefore be non-ambigious.

#### Artefacts
Artefacts are items containing some description of valuable work to do (product backlog), being done now (sprint backlog) or have been done (increment)

##### Defining valuable work
Valuable work is measured in Tasks. A task is part of an Issue (that can have 1 to many Tasks).

An Issue define a User Story, Feature or larger piece of necessary work.

An Issue is part of a Milestone, which are the different meaningfull subdivision of releases of the product (the different versions, so to speak)

##### Product Backlog
The product backlog contains all tasks necessary to create the product vision as it is right now.

Tasks are added to the Product Backlog continiously, where they need to reference the Issue they are constituent of, and the project board "P6"

##### Sprint Backlog
The sprint backlog contains all the tasks being worked on this sprint.

For tasks to be added to the sprint backlog from the product backlog, it has to uphold the definition of defined

The definition of defined is:
A task has to have a connected pull request, where the code contains all necessary acceptance criteria presented as concrete testnames. During the grooming session, tests can be written directly, or, if there are time constraints, they can be set to asserting false.

##### Increment
The increment is the output of the sprint, the amount of increased value the sprint gave.

For something to be part of the increment, the task has to uphold the definition of done.

The definition of done is:
A task has to pass the continious integration checks, and have an accepted review.

#### Roles
Everyone is a developer, and therefore, everyone is responsible for the product as a whole.

However, roles help with distributing the responsibilities between developers, making sure the specific responsibility gets done.

As an example, a person undertaking the role of "tester" should not be the only person writing tests. The person should be the one that reminds the rest of the group, to be sure to making tests properly.

With this definition, the project contains the following necessary roles.

##### Product Owner
Primary: Martin
Suppleant: Jakob
Responsibilities: 
- The product backlog should be well-groomed before sprints
- The github issues and tasks should be ordered and correctly created

##### Scrum Master
Primary: ?
Suppleant: ?
Responsibilities:
- here

##### Project Master
Primary: ?
Suppleant: ?
Responsibilities:
- h

##### Tech Lead
Primary: ?
Suppleant: ?
Responsibilities:
- h

##### UX
Primary: ?
Suppleant: ?
Responsibilities:
- h

##### Tester
Primary: ?
Suppleant: ?
Responsibilities:
- h

##### Hacker
Primary: ?
Suppleant: ?
Responsibilities:
- h

##### Product Pusher
Primary: ?
Suppleant: ?
Responsibilities:
- h

##### Logger
Primary: ?
Suppleant: ?
Responsibilities:
- Making sure agreements are added to the Log.


##### Counsellor Contact
Primary: ?
Suppleant: ?
Responsibilities:
- Contacting the counesllor by Email.
- Making sure the agenda for the Counsellor Meeting is made

#### The Events
Events are happenings which the development team goes through in specified amounts of time. Apart from the Counselor Meeting, all events are taken directly from Scrum.

##### The Sprint
Timebox: 10-14 working days
The sprint contains all the events specified below. The concrete timebox is agreed upon during Planning.

##### Daily Standup
Timebox 15 minutes. Answer the following questions.
- What was done since last standup? Should it be added to the Log?
- Anyone have problems with their current task?
- Anyone needs a new task?

##### Counselor Meeting
Timebox: 1 hour

Before meeting
- ?

During meeting
- ?

##### Planning
Timebox 1 hour. 

Before Planning
- Have a well groomed product backlog
- Have things from the last sprint written in the report

During planning
- What is the goal for the sprint?
- How long should the sprint be?
- Choose tasks from the Product Backlog
- Make Planning Poker and discuss the tasks.
- Make a prioritised Sprint Backlog
- Add or Remove tasks as necessary (can be done during the sprint, but should be kept to a minimum)
- Add a log entry with the sprint goal

Planning Poker is here assumed to give relative values that are only relevant to the given sprint. Ie. "3" in one sprint is not the same as "3" in another. The development teams speed is only measured, in how many issues they close.

##### Review
Timebox: 1-2 hour

Before Review
- Invite any relevant Stakeholders for the review
- Create a log entry titled "Review" which summarises the review.

During Review
- Present Issues done and Issues not done
- Present a demo of the product
- What value does the product currently have?
- What value does the product currently need?
- Which directions should the next sprint go in?

##### Retrospective
Timebox 1-2 hour

Before Retrospective
- Check the Idea Bank
- Create a log entry titled "Retrospective" where the retrospective is summarised.

During Retrospective
- Let people talk freely, but make sure to discuss both what we do well (and should continue doing), and what we are missing (and maybe should start or stop doing)
- Use the last 10-15 minutes to discuss concrete actions that should be taken, or revisions to our workflow.
- Assign actions to the relevant roles, and update the roles responsibility in the wiki.
- If there are any revisions to how we do things, remember to update the wiki.