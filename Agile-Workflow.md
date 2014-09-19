At Poetic we adhere to a strict agile workflow so that projects are organized and clients and developers are happy. 

# Weekly Schedule

### Monday - Sprint Planning Meetings/Beginning of Sprint

Monday mornings at 9am we have "Sprint Planning Meetings" with the Team Leader. We will do a meeting for each project that needs tasks done for the week's sprint. Present in each meeting will be the Team Leader, the QA guy, and the developer(s). Tasks will be distributed between the developers until all approved tasks are scheduled. The point of this meeting is to get the week off to a good start where everyone knows exactly what they are doing and the Team Leader is kept up to date on the status of each project. It is a great place to ask questions and discuss potential roadblocks coming up. 

The developer will also present last weeks completed work so that the Team Leader can go though it with the client when he has the client meeting.

At the conclusion of these meetings, each developer should have around 40 hours of estimated tasks. This allows the developer ample work so that there isn't any wasted time throughout the week.

### Tuesday - Push Day

Code will be merged from development into the master branch and pushed to production. Critical bugs will be the exception that we need to push before then.

### Tuesday through Thursday - Midweek grinding

During the week it should be heads down grinding out your assigned tasks. We will try to keep the office in an optimal state for "zone finding". This time is where the majority of work will be completed.

### Friday - End of Sprint Pair Review/End of Sprint

On Fridays we will have an experienced developer sit down with the developer for the project and review the code for the sprint up to this point. This is a time for learning and growing as a developer, not for ridiculing your coworkers. It should be a time that the developers look forward to as they get to collaborate with someone more experienced and pair on their code. 

The experienced developer will go through the submitted pull request and make notes and discuss some of the problems they see(hopefully none).

As a developer being reviewed this is a great time to ask questions that you may have had about anything related to this week's code. Architecture decisions, gem/package choices, etc. As said before, we want you to learn as much as possible during this time.

# Trello

For each sprint there will be all of the billable hours for the sprint in the "sprint backlog" and an extra card called "QA/Review" with an estimated number of hours for QA/Review. This is where the QA or reviewer will log their time(also needs to be logged in Freshbooks)

The client will be given an ideas board for them to brainstorm and discuss ideas with us. They will also be given observer access on the Backlog and Sprint boards that we maintain for the project. This allows us to be transparent to our clients about how things are moving throughout the week but also allow us to keep our workflow following our internal specifications without external factors affecting it.

# Client Weekly Meetings

The Team Leader will have meetings with clients that have active projects throughout the week to update them on the progress and discuss new features and changes to prepare for the Sprint Planning meetings on Monday. The developer may sometimes be called into these meetings for domain specific questions but we will try to keep this to a minimum so that the developer remains undisturbed and can focus on their tasks.

# Sprint Code Guidelines

At the beginning of a new sprint you should branch off of the development branch to a new one called `sprint/sprint-num`, ex: `sprint/1`, `sprint/2`. All work for the sprint should be done on this branch. Either end of day Thursday of early Friday you should get all new code merged into this branch and [submit a pull request](https://confluence.atlassian.com/display/BITBUCKET/Work+with+pull+requests) to the development branch of the main project and let your reviewer know so that he/she can set up a time to review with you.

The review's on Friday can be a little cyclical in that you will need to fix some things and then have the reviewer review the fixes and approve it. 

Once approved, the reviewer can merge the pull request into the branch and you can begin the next sprint's branch and start working on any items that weren't completed or need to be done next week. 

## How to set up your project each week

1. Navigate to your project's git directory in your terminal
2. Checkout and pull the development branch: `git checkout development && git pull origin development`
3. Create a branch for this week's sprint: `git checkout -b sprint/sprint-num`
4. Push the new branch `git push origin`
5. Create a pull request to from the new branch to development

![Step 1](http://i.imgur.com/jZWvsHR.png)

![Step 2](http://i.imgur.com/LQ0qtdZ.png)

![Step 3](http://i.imgur.com/9maz8mT.png)

After that you are set up for the week. You can continue to work on the sprint branch and push to origin as usual and the pull request will be updated.
