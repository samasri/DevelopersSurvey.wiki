# Website Pipeline
1. User: Click on `Take Survey` button
2. Server: Generate list of 3 threads that this user is going to inspect (based on a load balancing algorithm)
4. Server: Query questions from the database and present them to the user
5. User: Answer questions and click the `submit` button
6. Server: Send information from view to controller and save the info in the database
7. Server: Get the HTML of the StackOverFlow thread (identified by ThreadID) web pages.
8. Server: Query sentences that are supposed to be highlighted from the database
9. Server: Do some edits on the thread HTMLs to highlight the appropriate sentences and send it to the user
10. User: Click on highlighted sentences
11. Server: Query sentence-specific questions and present them to the user as a popup view
12. User: Answer questions and click `submit` button
13. Server: Send the right information from view to controller (identifying the sentence for which these questions were answered) and save them in the database.
14. Repeat steps 7-14 for the 3 threads generated in step 2
15. Exit the questionnaire

# Reasons for not using primary keys as shown in the database schema
* It is better to keep the automatically generated primary key:
    * https://stackoverflow.com/questions/41888549/how-to-implement-composite-primary-keys-in-rails
    * https://stackoverflow.com/questions/11114627/how-to-set-composite-key-in-rails-application
* Foreign keys have been challenging in rails:
    * https://weblog.rubyonrails.org/2014/12/19/Rails-4-2-final/
* Rails now automatically handles naming if naming according to conventions:
    * https://apidock.com/rails/ActiveRecord/ConnectionAdapters/SchemaStatements/add_foreign_key
    * https://stackoverflow.com/questions/22815009/add-a-reference-column-migration-in-rails-4

* Have clear instructions how to create a database from scratch, and install RoR, and add the data