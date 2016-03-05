## Preamble

Runestone has always had two main components, and from day one I have struggled with keeping these two things independent, and easy to use.  Much of this is my own fault through ignorance, laziness, lack of time, premature optimization, the usual crowd.   But I've been giving this a lot of thought and I think I may have arrived a much better place.

## High Level Goals and Current State

1.  The loftiest of goals for Runestone has always been to become the LaTeX for writing interactive books.  That remains as a lofty and as yet unattained goal. We have a great collection of components, but:

  * They are largely trapped inside of restructuredText
  * Although we have a handful of authors, we don't have a vast number of authors
  * Using the writing tools requires you to clone a repository that contains a vast amount of web application stuff that is unrelated to writing.

2.  To provide a freely available online library of interactive textbooks. -- (interactivepython.org is the first incarnation of this goal)

  * This part has succeeded beyond my wildest dreams. 
  * Hundreds of high schools
  * Hundreds of colleges and universtities
  * Thousands of individual learners
  * Unique daily visitors has grown to nearly ten thousand
  * However, the infrastructure is definitely showing its age, and needs an update.

3.  To allow someone to easily get started writing their own interactive resource (book, lab, quiz, lecture notes, etc.). I typically use *book* to mean all of the above, and will continue to do so throughout this document. I think this has largely not been achieved.  Too much git, too much pip, too much command line for many people.

## A Way Forward

### Goals

1.  Cleanly separate book production from book serving
2.  Free the components from restructuredText so they can be used in other markup languages or even raw html.
  * See [[ RSE-0001 | RSE-0001 ]] and https://github.com/bnmnetp/newactivecode
3.  Morph the book serving web application into a solid service based server so that books can be cleanly served anywhere, but use all of the runestone features as a web service.
4.  Create an infrastructure where books can make use of more advanced machine learning algorithms to personalize the learning experience for each reader.


### Iterative Improvements

#### On the writing side I see the following happening:

- [X] Create a separate repository that contains:  *thinkcspy*, *pythonds*, ``common``, and ``modules`` folders.
- [X] Move all the css and js from common into the appropriate module
- [X] remove the common folder
- [X] Make the modules folder available on pypi
- [X] Move modules into the RunestoneTools repository
- [X] Move *thinkcspy* and *pythonds* into their own repositories under the RunestoneInteractive organization
- [X] create a high level script for initializing a new project and building the project using sphinx. This script would be installed by pip when you install the modules.
- [X] Update existing modules to be Python3 compatible
- [X] Add the journal and other extensions from VT to the new Repo
- [X] Implement [[ RSE-0001 | RSE-0001 ]]  -- Make sure the sphinx extensions work with Python3 
- [X] Add drag and drop matching assessment 
- [X] Add clickable area assessment [#585](../issues/585)
- [X] Refactor bookfuncs.js and user-highlights.js to support the components and provide a better API [[ RSE-0002 ]]
- [ ] Add directives to support a syllabus style page with a course schedule and links to assignments sections to read
- [ ] Add additional metadata components to support the completion and progress tracking

#### Stuff that is not as important right now

- [ ] Add SQL as a supported activecode language

## Support for Teachers

#### Editing and Adding Problem Sets

You want to think about this section in terms of an RST code generator.  The result of pressing the submit button will be an RST file that will need to be generated.

- [ ] Create an interface that would allow instructors to select from existing problems and add their own.
- [ ] Make a preview
- [ ] Add an admin page whereby instructors can add and reorder multiple new pages
- [ ] Add a dropdown to get to the instructor authored problem sets
- [ ] Need to add an exercise directive the exercise directive takes the contents and store them in the DB
- [ ] Want an import/export button to get the rst or submit the rst.
- [ ] tighten up login checking to make sure you are only allow on the courses you are registered for.
- [ ] Assignment types need to be configurable for the course rather than for the entire site
- [ ] Assessments (multiple choice, parsons, etc.) should be autograded when they are part of an assignment
- [ ] Allow for additional assessment of programming problems using regex matching against the source

#### Login management

- [ ] generalize course_instructor table to course_user table
- [ ] add a field to course_user to say whether they what level of privilege they have (student or instructor)
- [ ] use the user_state table to direct a user to the last course they were logged in
- [ ] Add a menu item for instructors and students to switch to any course they are registered for
- [ ] Add an interface to allow an instructor to add TA's
- [ ] change the profile form to allow the user to register for an additional course

- [ ] for all reports include first, last, and email address to identify the student
- [ ] Add a field to the course to allow/disallow registration for a course

At this time we will not add a feature to upload a file of users to register for a course as that leads to lots of weird cases down the road with students registering late dropping etc.

- [ ] Add a mechanism for allowing teachers to copy their assignments from a previous course

#### Integration with other LMS systems

- [ ] Enhance the LTI integration to support login on other systems besides Canvas
- [ ] Allow grades to be pushed to the LMS from Runestone and vice versa
- [ ] Allow Assignments create in Runestone to be pushed to the LMS
- [ ] Configure the integration when the course is created

## Support for Authors

#### github integration

- [ ] Set up a CI service of some kind on interactivepython.org so that authors we trust can push changes to a fork of one of our books, or a book of their very own, and the book will automatically build and deploy.


## Reader Facing Improvements

- [ ] Remove Load and Save buttons and have code auto saved/loaded  -- possibly allow VCR controls for looking at previous versions of code
- [ ] Continue to support highlighting, but allow a reader to see all of their highlights
- [ ] Add a summary page for each user to see their highlights and go to the page with a particular highlight
- [ ] Consider removing the user cohort code until it can be redesigned / reimplemented



## Server

- [ ] Make the move to flask -- in progress on the flask-migrate branch of https://github.com/bnmnetp/runestone
- [ ] Implement the architecture shown in this diagram

<img src="https://www.dropbox.com/s/f126ozmciqou99o/Architecture2015.png?raw=1">

- [ ] Formally design and document an API to the ajax and login services
  - Login must support cross domain CORS authentication so resources can be hosted anywhere
  - Page login handling needs to be redesigned and made less brittle
  - Unit / Regression tests of the API must be developed to automate testing
  - Design a database schema that supports better retrieval for assessments than the current logs
  - Develop a Javascript Library to encapsulate the AJAX API
    - Logging an event
    - Saving/retrieving code
    - Saving/retrieving an answer to a multiple choice question
    - Saving/retrieving an answer to fill in the blank
    - Saving/retrieving an answer to codelens questions
    - Saving/retrieving answers to parsons problems
    - Saving/retrieving answers to short answer questions
    - Saving/retrieving answers to new image map questions
    - Saving/retrieving answers to drag and drop questions
    - Retrieving CodeCoach Hints

- [ ] Continue to support chapter/subchapter progress tracking  See [[RSE0004|RSE0004]] for details
  
  - This should be driven by Metadata tags on each subchapter, and Javascript code.
  - Add to it so that an instructor can get an overview report for their course
  - Make the tracking Javascript/API driven.  Having to run a script to parse all of the chapter files and titles is 
  brittle and breaks the separation of book content from server.  Progress tracking could/should be driven from
  the metadata directive, or we could develop a new directive for the progress button.


- [ ] For instructors that want to customize their course, allow them to build and upload a course to be served by the our serving infrastructure.
  
  - I propose that for the new architecture instructors can simply provide a github URL for a totally customized book
  - For "normal" custom courses we make a local branch for each course when building/rebuilding the course we
  checkout that branch rather than copying the source.  Changes to the assignments page and the new syllabus page
  can be tracked on the branch using git.

- [ ] For people **not** using a book in a classroom setting, is there a way to harness social media to make the learning experience more communal?  Can we harness the fact that at any one time there are 50 or more people on the site?

#### Writing Projects

- [ ] Clean up and make public the webfundamentals book
- [ ] Add the advanced topics chapter to pythonds
- [ ] Incorporate new assessments into thinkcspy
- [ ] Write introductory chapters using blockly.  The idea is to start with a blocks language so that students can develop a better mental model before moving on to Python
- [ ] Write the data modeling and querying book for CS-140


 