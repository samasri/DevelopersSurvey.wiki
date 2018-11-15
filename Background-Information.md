# Techniques to get useful sentences (from StackOverFlow answers) to developers:
* Filtered conditional statements by Benjamin
* Baselines:
    * All Conditional statments 
    * LexRank

# Pipeline
1. Copy stackoverflow thread page from ThreadID
2. Get sentences from database
3. Highlight sentences
4. On click, link to a pop up modal
5. Exit questionnaire

# Reasons for not using primary keys as shown in the database schema
* It is better to keep the automatically generated primary key:
    * https://stackoverflow.com/questions/41888549/how-to-implement-composite-primary-keys-in-rails
    * https://stackoverflow.com/questions/11114627/how-to-set-composite-key-in-rails-application
* Foreign keys have been challenging in rails:
    * https://weblog.rubyonrails.org/2014/12/19/Rails-4-2-final/
* Rails now automatically handles naming if naming according to conventions:
    * https://apidock.com/rails/ActiveRecord/ConnectionAdapters/SchemaStatements/add_foreign_key
    * https://stackoverflow.com/questions/22815009/add-a-reference-column-migration-in-rails-4