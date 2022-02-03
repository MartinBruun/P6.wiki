The Product being build is a system where one can rent out and give access to different electronic services, typically machines.

### Product Vision
The vision is to support the ease of use in integrated software and the service economy. The idea is that a software system should automate all the boring stuff, such as transactions. If a system could be made, where the "lenders" would only experience they get richer, and the "renters" only experience they get more easily available / seamless opportunities and services, it would be of huge benefit to the users on a day to day basis as well as tap into the ideal of we should start sharing more.

### Target Audience
The only shareholders in the product are the developers, however, it contains three broad categories of stakeholders.

Personas are described on a separate wiki page, describing some archetypes and what their goals are in relation to using the system.
Personas should reference what type of stakeholder the personas is part of.

Contacts are also described on a separate wiki page, describing the specific agreements we have with concrete individuals or companies.
Contacts should reference what type of personas they are part of.

#### Supervisor
Being a University project, the project receives a Supervisor who guides the project such that it upholds the curriculum.

#### Customers
Presently, there is one primary customer, being an Apartment Building Owner who wants a system that can replace their current washing machine system, which uses cash, since cash becomes increasingly difficult to acquire.

There are also some auxiliary customers, being some contacts in municipalities that want a easier to use locking system of their renting of bike sheds, as well as some contacts where they use outdated locking systems that only uses cards, which make people forget them and find ways to circumvent the lock system.

#### Users
As the primary customer is the Apartment Bulding Owner, our primary users will in the beginning be the tenants living in these apartments.

### Needs
The problems being solved by the product is different in relation to the different types of stakeholder.

For the customer, there is a need to automate all the boring work being involved in lending either obligatory or optional services they have access to.
Auxiliary needs could be: Interest in information on how its used, ease/automation of advertisement to other potential users,

For the users, there is a need to make the service as "invisible as possible", so they feel comparatively less burdened by the renting system, compared to the system which they use presently.
Auxiliary needs could be: Make it possible to book the renting, use of feedback in relation to their renting, saving money depending on behaviour, making the system remember their user specific configurations, 

### Product
A person can rent the use of electronic machines by using an unlocker (pincode, card, mobile app, etc.)
And a person lend electronic machines to the system (such as washing machines, rooms with a padlock, parking spaces, tennis courts, etc.)
The system is being developed to support supplementary features, including payment, booking, monitoring, feedback, infographics, personal configuration, etc.

### Research subjects
Being a university bachelors of science project, it needs to have a focus on a research topic in the field of cyber-physical systems. Examples in which this project could be taken, is presented below.
- Security: Being a lock system, with integrated payment, it needs high security regarding how users authenticate themselves in a cyber-physical space.
- Resilience: Being autonomously deployed in different environments, it should be resilient to both cyber and physical disruption.
- "Seamlessness": Given locks apply a cost to the customer (remembering to bring the coins/card, using it, being stressed if it doesn't work), the application can be developed to automate just enough of the process to provide a seamless experience in a cyber-physical environment, giving an almost "invisible interface" where the user uses the program, without feeling they use the program.
- Recommender system/Human-in-the-loop reinforcement learning: With monitoring and/or user registration in place, AI can be created to make reinforcement learning giving recommendations as to if there are problems with the setup of some rental area (from real-time cyber-physical use) or recommending what type of unlock system would be most beneficial for a given apartment or other areas of application. (A big problem with this, is that we don't have access to a large amount of data, and won't collect large amounts of data during the project, so this will be focused on making a reinforcement learning algorithm "starting from 0", if that is possible/feasible?)
- Behaviour modification/Human in the loop: By giving benefits to humans rewarding or punishing specific behaviours (with the problems this notion arises, since humans of course cant be modelled as MI systems), they can modify their behaviour for the benefit of all. Saving energy by washing at night (or whenever the predicted energyprice is best) or washing during work hours to reduce noise pollution can be examples in the washing case of the project.
- Help desk / Human in the loop: By "talking to the washing machine" people can get to understand how to use the washing machine / should i wash these clothes? / What should the degrees be at max?. This could be useful for students / people living in apartments, who might not know this stuff coming from home.
- Networking: With a booking system, people need to be informed when and how their booking happens, what locks are available to them and given peoples current condition, they might want to be recommended the closest lock that match their needs (being on a bike and getting recommended a bike shed)
- Feedback: Receiving physical feedback from a machine that a transaction had occured, getting feedback when your lock is done (wash finished), and getting feedback from a lock system you might have forgotten (the bike in the shed).
- Interoperability: The system seeks to create a way to make many different modes of authentication interoperate with many different kinds of locks. A card can be used for a washing machine and an app for a bike shed, but both are used by the same user perhaps. This also give rise to authentication and security related issues, as stated above.
- Infographics: Getting a visual representation of ones rentals and lendings.
- Economics-in-the-loop: Given how people make transactions, and the given economic environment (power price, evaluation of value in the given area, etc.) there could be given a recommended price / price range which could be chosen (idealistically: Making it cheaper in poor areas / social responsibility "Pure Business": taking the highest price possible)

It is important to clarify that this project won't have large amounts of objective data (to use for MI), but have high availability of stakeholders to verify the "fit for use" and non-functional requirements that the system would receive.