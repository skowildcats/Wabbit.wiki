# About Wabbit

## Overview
  Wabbit is a goals and habit tracker that allows users to design their own interfaces and track their productivity and improvement. Wabbit aggregates and quantifies data in realtime to provide realtime feedback for their accomplishments. Because sticking to a habit is particularly challenging in its nascent stages, Wabbit is designed to continuously respond to user actions. Everything from completing tasks, reaching milestones, and successful long term habit adherence will affect the UI whether it be animations, color changes, or more. Because every user has unique aspirations and goals in mind, each user should immediately be presented with tools to customize the interface to fit their needs; each users' page should truly belong to them. Additionally, templates will be presented to users upon initial login to fit their needs with pre-generated layouts; examples include fitness, academics, and career. Furthermore, data and other personal performance metrics will be visualized in a separate 'analytics' or 'statistics' page for each user as they use the app for longer periods of time.

## Functionality and Features
  1. Users will be able login/logout
  2. Users will be able create, update, and delete tasks.
  3. Users will view tasks inside an interactive UI including drag and drop.
  4. Users will be able to create default UI upon login by selecting templates provided by the application.
  5. Users will be able to view metrics and data insights/graphs on a profile show page.
  6. Bonus Features
     * Task sharing (multiple users can work on the same task for accountability)
     * Further customization (allow users to change colors/animations)
     * Google Calendar integration (we are almost 100% assured to not have time for this though) 

## Technologies and Technical Challenges
  * Technologies
    * React/Redux + Hooks
    * MongoDB and Mongoose ODM
    * Node.js
    * Express
  * Technical Challenges
    * Designing UI layout that is flexible enough to allow customization preserving the look and feel of the website.
    * Learning a library for data visualization D3js or other
    * Tracking and updating layouts so that users permanently change the page when they drag and drop

## Group Members and Day Breakdown
  Note that this schedule is INCREDIBLY optimistic. An extra day is added to clean up features but it is highly likely that we don't make it to graphing if we want a completely polished project. Rather spend days 4-5 making a more stable project over trying to add a new feature.
  * Day 1
    * Backend Isaac - User Authentication. Most likely we'll want to track users stats, if Isaac has time to implement stat tracking on the backend in day one that would be incredible but if not we'll delegate this to day 3. We need to finish task CRUD so that the frontend has the ability to test the full functionality and update the layout as necessary.
    * Flex Jon/Kyle - Task/Habit CRUD (Will need to decide whether these are a single model or not)
    * Flex2 - Assist where necessary, most likely task/habit CRUD, implementing routes/api requests etc.
    * Frontend Jo - design, preparing layout for drag and drop functionality. Implement drag and drop if possible. 
  * Day 2
    * Backend Isaac - Finish Task CRUD (bare minimum) so that frontend can begin implementing drag and drop. Backend and frontend will need to collaborate for this feature
    * Flex1 Jon/Kyle - Finish Task/Habit CRUD on backend. With extra time assist other flex member
    * Flex2 Jon/Kyle - Implement redux cycle for frontend tasks/habits and tie all loose ends to finish up first two MVPs
    * Frontend Jo - Work with Isaac to fully complete first two MVPs. Most likely this will mean finalizing the frontend layout and implementing drag and drop. This functionality can be worked on day 3 as well.
  * Day 3
    * Backend Isaac - Go back and add user statistics/profile, task completions, habit adherence, percentage complete, etc. (task tracking and history). 
    * Flex Jon/Kyle - Work on graphing, prepare to finish graphing backend implementation by EOD 4. Assist with templates as necessary
    * Flex2 - Implement profile page with backend. We'll need these stats anyway for graphing so this makes sense to finish
    * Frontend Jo - Make templates and assist with profile page
  * Day 4
    * Backend Isaac - Complete profiles if haven't already. Work on graphing routes/api
    * Flex Jon/Kyle - Finish graphing. Add functionality to graphing as necessary
    * Flex2 - Finish all templates and help others as needed. Begin looking into google calendar integration if time allows.
    * Frontend Jo - Cleanup and finish frontend graphing page.
  * Day 5
    * All - Work on cleaning up code and bugfixing
    * Backend Isaac - If time allows, Google Calendar would be awesome
    * Flex Jon/Kyle - Allow users to view other users' profiles. Task/habit sharing if possible
    * Flex2 Google Calendar integration given time. Otherwise assist with frontend styling cleanup and anything else that might need help
    * Frontend Jo - Do whatever would add to the project in terms of design, additional customization options, calendar integration if we get there, stylize graphing better, etc.
