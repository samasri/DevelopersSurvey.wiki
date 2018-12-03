* Question at the end of the thread
    * Add a dummy sentence for every thread that has a -1 for answerID
    * Change highlighting code, so that if answerID is not found, ignore
* Add `MAX_THREAD` loc in doc

# Done
* Created build guide
* Duplicate score HTML in thread pages
* Add unique constraints on db
* Save information to database
* Grey out answered questions
* Make sure user answers all sentences before clicking `next` button
* When clicking on a sentence, instead of a pop up form, add form to the right
* Add mandatory field in questions in db and render it accordingly
* Add instructions page between bg and threads
* Fix color of Next Thread button
* Change "New Response" to "Thinking of the sentence you just clicked on, please answer the following questions"
* Add thank you page
* On thank you page, generate a unique identifier (user_id)
* Make dummy sentence of id = -1
* Open issue to change db password before deployment
* Put the right questions in the db (from google docs)
* Optional load balancing:
    * Select the 3 sentences who has the highest number of responses that are less than 10. 
    * Make 10 a configurable number
* Make page to test the load balancing feature
------
* Make page to test sentence highlighting (/testSentenceHighlighting)
* Add `rails c` command in installation doc
* Do not allow load balancer to select dummy thead (id > 0)
* Insert dummy thread randomly in the code
* Made feedback textboxes bigger