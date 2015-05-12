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
- [ ] Add the journal and other extensions from VT to the new Repo
- [ ] Implement [[ RSE-0001 | RSE-0001 ]]  -- Make sure the sphinx extensions work with Python3 
- [ ] Add drag and drop matching assessment 
- [ ] Add clickable area assessment [#585](../issues/585)
- [ ] Add SQL as a supported activecode language
- [ ] Refactor bookfuncs.js and user-highlights.js to support the components and provide a better API [[ RSE-0002 ]]
- [ ] Add directives to support a syllabus style page with a course schedule and links to assignments sections to read

**Implementation Notes**  

The following stuff needs to be removed from the standard layout.tmpl  The document.ready calls need to be tested
as I have a terrible recollection that there is some order dependency here and moving these into the appropriate
.js files **will** mess with the order.

```javascript
<script type="text/javascript" charset="utf-8">
    $(document).ready(addUserToFooter);
    $(document).ready(addNavbarLoginLink);
    $(document).ready(createEditors);
    $(document).ready(getNumUsers);
    $(document).ready(getOnlineUsers);
    $(document).ready(createScratchActivecode());
    $(document).ready(styleUnittestResults());
</script>

<script type="text/javascript">
  // add the video play button overlay image
  $(".video-play-overlay").each(function() {
    $(this).css('background-image', "url(\'{{pathto('_static/play_overlay_icon.png', 1)}}\')")
    });

  // This function is needed to allow the dropdown search bar to work;
  // The default behaviour is that the dropdown menu closes when something in
  // it (like the search bar) is clicked
  $(function() {
    // Fix input element click problem
    $('.dropdown input, .dropdown label').click(function(e) {
      e.stopPropagation();
      });
  });

  // style codelens buttons (doing it here because PyTutor is a submodule owned by someone else
  $(function() {
    $(".ExecutionVisualizer").each(function() {
      $(this).find("#jmpFirstInstr").addClass('btn btn-default');
      $(this).find("#jmpStepBack").addClass('btn btn-danger');
      $(this).find("#jmpStepFwd").addClass('btn btn-success');
      $(this).find("#jmpLastInstr").addClass('btn btn-default');
      });
  });

</script>
```

#### On the server side I see the following:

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

- [ ] Restructure assignments and grading according to the following goals:
  
  - Make it easy for an instructor to add a custom assignment to their course
  - When assessments (multiple choice, parsons, etc.) are part of an assignment, they should be auto graded
  - When a coding assignment can be autograded it should be

- [ ] Continue to support chapter/subchapter progress tracking
  
  - Add to it so that an instructor can get an overview report for their course
  - Make the tracking Javascript/API driven.  Having to run a script to parse all of the chapter files and titles is 
  brittle and breaks the separation of book content from server.  Progress tracking could/should be driven from
  the metadata directive, or we could develop a new directive for the progress button.
  
- [ ] Continue to support highlighting, but allow a reader to see all of their highlights

  - user-highlights.js needs serious refactoring.
  - Add a summary page for each user to see their highlights and go to the page with a particular highlight
  
- [ ] Continue to support reading groups / Cohorts

  - This is an underused feature to date.  Only 80 cohorts have been created with about 120 total participants.
  - Why is the feature underused?
  - What can be done to make it easier, more natural to use?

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


 