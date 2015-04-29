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
3.  Morph the book serving web application into a solid service based server so that books can be cleanly served anywhere, but use all of the runestone features as a web service.
