Describes how the development team has agreed to work together.

### Expectations
- Everyone needs to communicate when they cant live up to some of these expectations. Cant get to some meetings, have work that day, having personal problems, etc. As long as it is communicated, it is fair.
- It is agreed we follow the Development Process specified below.
- All communication internally is handled on discord.
- It is expected people are available in their digital office when working on the project at any time.
- All agreements should be documented on this wiki in one form or another.
- Courses are just as important as the project. This should be respected.
- Everyone should strive to do their best, but everyone also have the right to "off-days" or "off-weeks" if necessary. If someone has an off-day, a suppliant takes over.
- Everyone have the right to finish tasks on their own time (even weekends or late at night) or begin tasks they just find interesting.
- Following the last point. All work should be pushed to the respective pull request as  quickly as possible or, at latest, at the end of each workday, to increase transparency.
- In case the project becomes possible to make a business out of, the agreement is that everyone shares the code at the delivery of the project, and anyone in the group can choose to further develop on the code without any obligations to the other group members.

### Development Process
The scrum framework is used as a base, where it receives some additions as inspired from Extreme Programming or our own additions.

The development process can therefore be described by 5 events and 3 artifacts. We also use the roles of scrum, but do add some more.
This writing should be a detailed description of how we work together, and should therefore be non-ambiguous.

#### Artifacts
Artifacts are items containing some description of valuable work to do (product backlog), being done now (sprint backlog) or have been done (increment)

##### Defining valuable work
Valuable work are Tasks, which seek to close Issues, ie. Tasks that implement some feature or enhancement to the product, which a stakeholder finds valuable. A task is a concrete pull request that is set to create some code. A task is linked to a concrete Issue.

An Issue define a User Story or some work that is necessary to do. Issues are closed automatically when its pull request is merged/Task is declared done, but can be reopened if it is later deemed necessary.

An Issue is part of a Milestone, which are the different meaningful subdivision of releases of the product. When a milestone is achieved, there should be created a release on GitHub.

##### Product Backlog
The product backlog contains all tasks necessary to create the product vision as it is right now.

Tasks are added to the Product Backlog continuously, where they need to reference the Issue they are constituent of, and the project board "P6"

##### Sprint Backlog
The sprint backlog contains all the tasks being worked on this sprint.

For tasks to be added to the sprint backlog from the product backlog, it has to uphold the definition of defined

The definition of defined is:
A task has to have a connected pull request, where the code contains all necessary acceptance criteria presented as concrete test-names. During the grooming session, tests can be written directly, or, if there are time constraints, they can be set to asserting false.

##### Increment
The increment is the output of the sprint, the amount of increased value the sprint gave.

For something to be part of the increment, the task has to uphold the definition of done.

The definition of done is:
A task has to pass the continuous integration checks, and have an accepted review.

#### Roles
Everyone is a developer, and therefore, everyone is responsible for the product as a whole.

However, roles help with distributing the responsibilities between developers, making sure the specific responsibility gets done.

As an example, a person undertaking the role of "tester" should not be the only person writing tests. The person should be the one that reminds the rest of the group, to be sure to making tests properly.

With this definition, the project contains the following necessary roles.

##### Product Owner
Primary: Martin

Suppliant: Jakob

Responsibilities: 
- The product backlog should be well-groomed before sprints
- The github issues and tasks should be ordered and correctly created

##### Scrum Master
Primary: Jakob

Suppliant: Marco

Responsibilities:
- Making sure we live up to agreements and culture we strive to become, as written on this wiki
- The primary responsibility is to "protect the development team from the product owner"
- The Scrum Master role is expected to change between the non-PO developers in the different sprints (including suppliant!)

##### Project Master
Primary: Rasmus

Suppliant: Martin BM

Responsibilities:
- Making sure our project is being written continuously and lives up to the curriculum
- Making sure Issues that have been documented gets the "Need documentation" label removed.

##### Tech Lead
Primary: Marco

Suppliant: Martin

Responsibilities:
- Making sure we uphold a good software design and refactors our code base

##### UX
Primary: Jakob

Suppliant: Rasmus

Responsibilities:
- Making sure we have a focus on usability and an end user perspective to our design.
- Making sure we involve stakeholders to secure it is "fit for use"
- Reminding the team that we should try to create quick, valuable increments as measured by the sprint calendar (NOT by weeks or days!)

##### Tester
Primary: Jakob

Suppliant: Marco

Responsibilities:
- Making sure we write our tests
- Making sure we have a good coverage

##### Hacker
Primary: Marco

Suppliant: Rasmus

Responsibilities:
- Making sure we focus on how our program does NOT work, what can it do wrong and what vulnerabilities it can have
- Should remind the team that we also should try to actively break the program

##### Logger
Primary: Martin

Suppliant: Marco

Responsibilities:
- Making sure agreements are added to the Log, which are relevant for stakeholders giving transparency.


##### Supervisor Contact
Primary: Rasmus

Suppliant: Martin

Responsibilities:
- Contacting the supervisor by Email.
- Making sure the agenda for the Supervisor Meeting is made

#### The Events
Events are happenings which the development team goes through in specified amounts of time. Apart from the Supervisor Meeting and Grooming Meeting, all events are taken directly from Scrum.

##### The Sprint
Timebox: 10-14 working days
The sprint contains all the events specified below. The concrete timebox is agreed upon during Planning.

##### Daily Standup
Timebox 15 minutes. Answer the following questions.
- What was done since last standup? Should it be added to the Log?
- Anyone have problems with their current task?
- Anyone needs a new task?

##### Supervisor Meeting
Timebox: 1 hour. The meeting is every XXXDAY

Before meeting
- Send an agenda to the supervisor X amount of days before

During meeting
- Go through the agenda.
- WRITE EXPECTATIONS OF HOW THE MEETING IS SUPPOSED TO GO

##### Grooming Meeting
Timebox: 2 hours. The meeting is made by the Product Owner 0 to many times during the sprint.

Before meeting:
- Meeting is announced by the product owner
- The product backlog needs Issues that are labelled "Need grooming"

During meeting:
- The team goes through an Issue one by one.
- If an Issue is too large for a single pull request, split it up into multiple Issues
- After this, for each Issue create a pull request that is expected to fix the Issue. Write "Fixes #1" in the pull request, if it fixes issue #1
(This is done, so that when a pull request is merged, the Issue is automatically closed)
- In each pull request create test-names (best is write tests directly) that should pass for the Issue to be resolved.
- Create any new Issues that come up from this discussion as Suggestions that can be groomed later.
- In case a pull request does some fair amount of work, but can't complete the issue, just remove the "Fixes #1" comment, review and merge the work into the master branch, and add "Needs grooming" to the Issue it was part of.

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
- Make a prioritized Sprint Backlog
- Add or Remove tasks as necessary (can be done during the sprint, but should be kept to a minimum)
- Add a log entry with the sprint goal

Planning Poker is here assumed to give relative values that are only relevant to the given sprint. Ie. "3" in one sprint is not the same as "3" in another. The development teams speed is only measured, in how many issues they close.

##### Review
Timebox: 1-2 hour

Before Review
- Invite any relevant Stakeholders for the review
- Create a log entry titled "Review" which summarizes the review.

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
- Create a log entry titled "Retrospective" where the retrospective is summarized.

During Retrospective
- Let people talk freely, but make sure to discuss both what we do well (and should continue doing), and what we are missing (and maybe should start or stop doing)
- Use the last 10-15 minutes to discuss concrete actions that should be taken, or revisions to our workflow.
- Assign actions to the relevant roles, and update the roles responsibility in the wiki.
- If there are any revisions to how we do things, remember to update the wiki.
- Roles (especially Scrum Master roles) can be changed during the retrospective