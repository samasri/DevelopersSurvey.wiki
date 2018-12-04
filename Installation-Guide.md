# Software Used
This project uses the following software:
* Nginx 1.14.0
* Phusion Passenger 5.3.5
* Mysql  14.14 Distribution 5.7.24
* Ruby 2.5.3
* Rails 5.2.1

# Install Passenger + Nginx ([source](https://www.phusionpassenger.com/library/install/nginx/install/oss/xenial/))
1. Run the following commands:
```bash
sudo apt-get install -y dirmngr gnupg
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7
sudo apt-get install -y apt-transport-https ca-certificates
sudo sh -c 'echo deb https://oss-binaries.phusionpassenger.com/apt/passenger xenial main > /etc/apt/sources.list.d/passenger.list'
sudo apt-get update
sudo apt-get install -y nginx-extras passenger
```
2. Edit the following file: _/etc/nginx/nginx.conf_ to uncomment the following line: `include /etc/nginx/passenger.conf;` 
    * the line should appear as: `# include /etc/nginx/passenger.conf;`, remove the hash to uncomment it
3. Restart Nginx: `sudo service nginx restart`
4. Make sure installation was successful:
```bash
sudo /usr/bin/passenger-config validate-install # Should say everything is okay
sudo /usr/sbin/passenger-memory-stats # Should show no errors for the Nginx processes and Passenger processes
```
5. Update: `sudo apt-get update && sudp apt-get upgrade`
# Install Ruby ([source](https://www.digitalocean.com/community/tutorials/how-to-deploy-a-rails-app-with-passenger-and-nginx-on-ubuntu-14-04#step-four-%E2%80%94-install-ruby))
1. Install the dependencies: `sudo apt-get install build-essential libssl-dev libyaml-dev libreadline-dev openssl curl git-core zlib1g-dev bison libxml2-dev libxslt1-dev libcurl4-openssl-dev nodejs libsqlite3-dev sqlite3`
2. Download the source code:
```bash
mkdir ~/ruby
cd ~/ruby
wget http://cache.ruby-lang.org/pub/ruby/2.5/ruby-2.5.3.tar.gz # This project uses Ruby 2.5.3
tar -xzf ruby-2.5.3.tar.gz
cd ruby-2.5.3
```
3. Install ruby, run the following commands (from the same directory where the previous instruction was executed):
```bash
./configure
make
sudo make install
ruby -v # to make sure the newer version of ruby is installed
```
# Link passenger to the right ruby version
* Edit _/etc/nginx/passenger.conf_ and set `passenger_ruby` to the path to the newest ruby version
    * You can find the path to the newest ruby version using `which ruby` command
# Install Rails and Deploy New Web App ([source](https://www.digitalocean.com/community/tutorials/how-to-deploy-a-rails-app-with-passenger-and-nginx-on-ubuntu-14-04#step-seven-%E2%80%94-deploy))
1. Install Rails:
```bash
cd ~
sudo gem install --no-rdoc --no-ri rails
rails new testapp --skip-bundle
cd testapp
```
2. If not existent, add the following line to _~/testapp/Gemfile_: `gem 'therubyracer',  platforms: :ruby`
    * If that line already exists and is commented, uncomment it
3. Install the dependent Ruby gems or libraries by running `bundle install`
4. Comment the following two lines from _/etc/nginx/sites-available/default_: `listen 80 default_server;` `listen [::]:80 default_server ipv6only=on;`
    * Comment them by adding a hash(#) at the beginning of the line
5. Create _/etc/nginx/sites-available/testapp_ and add the following configuration in it:
```bash
server {
  listen 80 default_server;
  server_name www.mydomain.com;
  passenger_enabled on;
  passenger_app_env development;
  root /home/rails/testapp/public;
}
```
6. Copy that file to the enabled sites on the Passenger server by running the following command: `sudo ln -s /etc/nginx/sites-available/testapp /etc/nginx/sites-enabled/testapp`
7. Restart Nginx: `sudo nginx -s reload`
8. Visiting `localhost` on a web browser should show the Nginx welcome page

# Setting up the database
You will need `sudo apt-get install mysql-server libmysqlclient-dev` 
1. In MySQL, if the database with the name `db` was not created, run: `create database db;`
2. The migration files are included in the project (in _db/migrate/_). In the project's main directory, run `bin/rails db:migrate RAILS_ENV=development` to create the tables
3. You can populate the tables in 2 ways:
    * By executing SQL queries in the MySQL terminal
    * By running Ruby commands in the project that generate MySQL queries and execute them. To do that, execute `rails c` command in a terminal from the project's main directory, then run any Ruby commands that would affect the database.

# Populate the database with dummy data
This section demonstrates how to populate the database, via Ruby commands, with dummy data to demonstrate the project's functionality. Run `rails c` in a terminal, from the project's main directory and execute the following:
```mysql
Question.create(question_text: 'Is developing software part of your job?', qtype: 'bg', mandatory: true, responseType: '')
Question.create(question_text: 'What is your job title?', qtype: 'bg', mandatory: false, responseType: 'string')
Question.create(question_text: 'For how many years have you been developing software?', qtype: 'bg', mandatory: true, responseType: 'string')
Question.create(question_text: 'What is your area of software development?', qtype: 'bg', mandatory: false, responseType: 'string')
Question.create(question_text: 'Have you used StackOverflow to search for information before?', qtype: 'bg', mandatory: true, responseType: 'text')
Question.create(question_text: "Have you contributed to StackOverflow before ? (questions, answers, comments, discussion etc.)", qtype: 'bg', mandatory: true, responseType: 'text')

Question.create(question_text: "Which of the following statements best describes this highlighted sentence? || The sentence is meaningful and provides important/useful information needed to correctly accomplish the task in question || The sentence is meaningful, but does not provide any important/useful information to correctly accomplish the task in question || The sentence does not make sense to me.", qtype: 'sg', mandatory: true, responseType: 'mc')
Question.create(question_text: "Given this highlighted sentence, indicate whether you agree with the following statement “When reading this thread, I would like to be able to quickly locate this sentence” || Strongly agree || Agree || Neither agree or disagree || Disagree || Strongly disagree", qtype: 'sg', mandatory: false, responseType: 'mc')
Question.create(question_text: "Given this highlighted sentence, indicate whether you agree with the following statement “Highlighting this sentence helps me navigate to relevant solutions and disregard irrelevant solutions” || Strongly agree || Agree || Neither agree or disagree || Disagree || Strongly disagree", qtype: 'sg', mandatory: true, responseType: 'mc')
Question.create(question_text: "(At the end of the thread) Was there anything particularly difficult in navigating this thread?", qtype: 'lg', mandatory: true, responseType: 'text')

Question.create(question_text: "Thinking of the highlighted sentences you observed, and specifically the ones you thought were useful/important, are there any specific properties of these sentences that affected your rating?", qtype: 'eg', mandatory: true, responseType: 'text')
Question.create(question_text: "Thinking of the highlighted sentences you observed, and specifically the ones you thought were NOT useful/important, are there any specific properties of these sentences that affected your rating?", qtype: 'eg', mandatory: false, responseType: 'text')
Question.create(question_text: "Assuming StackOverflow could highlight certain information for you in a given thread, what kind of information would you like to see?", qtype: 'eg', mandatory: true, responseType: 'text')
Question.create(question_text: "Are there any other comments you would like to tell us?", qtype: 'eg', mandatory: true, responseType: 'text')

Sentence.create(id: '-4', thread_id: '43266128', answer_id: '-1', sentence_text: '-1', technique: '-1')
Sentence.create(id: '-1', thread_id: '43266128', answer_id: 'answer-43266266', sentence_text: 'Some typos in there.', technique: '-1')
Sentence.create(id: '-2', thread_id: '43266128', answer_id: 'answer-43266265', sentence_text: "The problem is that you're calculating the element instead of the values", technique: '-1')
Sentence.create(id: '-3', thread_id: '-1', answer_id: '-1', sentence_text: '-1', technique: '-1')

Sentence.create(thread_id: '24661302', answer_id: '-1', sentence_text: '-1', technique: 't1')
Sentence.create(thread_id: '24661302', answer_id: 'answer-24661342', sentence_text: 'use any part of it', technique: 't1')
Sentence.create(thread_id: '24661302', answer_id: 'answer-24661419', sentence_text: 'create and API which can handle Create, retrieve, update and delete', technique: 't1')
Sentence.create(thread_id: '24661302', answer_id: 'answer-42704769', sentence_text: 'You need to request this URL', technique: 't1')

Sentence.create(thread_id: '24661302', answer_id: '-1', sentence_text: '-1', technique: 't1')
Sentence.create(thread_id: '724380', answer_id: 'answer-724440', sentence_text: 'often an application will incorporate classes', technique: 't1')
Sentence.create(thread_id: '724380', answer_id: 'answer-724381', sentence_text: 'the bit you use when you want to make use of the framework', technique: 't1')
Sentence.create(thread_id: '724380', answer_id: 'answer-724451', sentence_text: 'more than just libraries and their APIs', technique: 't1')

Sentence.create(thread_id: '7440379', answer_id: '-1', sentence_text: '-1', technique: 't1')
Sentence.create(thread_id: '7440379', answer_id: 'answer-7440712', sentence_text: 'should include Wikipedia', technique: 't1')
Sentence.create(thread_id: '7440379', answer_id: 'answer-7440416', sentence_text: 'which you access someone elses code', technique: 't1')
Sentence.create(thread_id: '7440379', answer_id: 'answer-30160490', sentence_text: 'In addition to all the answers', technique: 't1')

Sentence.create(thread_id: '3784389', answer_id: '-1', sentence_text: '-1', technique: 't1')
Sentence.create(thread_id: '3784389', answer_id: 'answer-3784697', sentence_text: 'This is the set of public types/variables/functions that you expose from your application/library.', technique: 't1')
Sentence.create(thread_id: '3784389', answer_id: 'answer-3784724', sentence_text: "An API change is essentially where code that would have compiled with the previous version won't work anymore.", technique: 't1')
Sentence.create(thread_id: '3784389', answer_id: 'answer-3784429', sentence_text: 'this is my layman explanations:', technique: 't1')

Sentence.create(thread_id: '24661302', answer_id: '-1', sentence_text: '-1', technique: 't1')
Sentence.create(thread_id: '52530929', answer_id: 'answer-52553509', sentence_text: 'The problem was in my code at this line', technique: 't1')
Sentence.create(thread_id: '52530929', answer_id: 'answer-52531185', sentence_text: 'Select your project on the Top Left corner and then click on the "ENABLE API AND SERVICES"', technique: 't1')

Sentence.create(thread_id: '627594', answer_id: '-1', sentence_text: '-1', technique: 't1')
Sentence.create(thread_id: '627594', answer_id: 'answer-627606', sentence_text: 'You can also use the', technique: 't1')
Sentence.create(thread_id: '627594', answer_id: 'answer-4435969', sentence_text: 'It provides means to query data using given', technique: 't1')
Sentence.create(thread_id: '627594', answer_id: 'answer-6746418', sentence_text: 'Here are 2 from infochimps.com:', technique: 't1')

Sentence.create(thread_id: '35671494', answer_id: '-1', sentence_text: '-1', technique: 't1')
Sentence.create(thread_id: '35671494', answer_id: 'answer-39995598', sentence_text: 'I found a simple solution', technique: 't1')
Sentence.create(thread_id: '35671494', answer_id: 'answer-37735823', sentence_text: 'I found that when the page loads with that error', technique: 't1')
Sentence.create(thread_id: '35671494', answer_id: 'answer-35671686', sentence_text: 'I found the right instructions!', technique: 't1')

Sentence.create(thread_id: '808421', answer_id: '-1', sentence_text: '-1', technique: 't1')
Sentence.create(thread_id: '808421', answer_id: 'answer-808467', sentence_text: 'An API (Application Programming Interface) is the means by which third parties can write code that interfaces with other code', technique: 't1')
Sentence.create(thread_id: '808421', answer_id: 'answer-808434', sentence_text: 'You could very well have an API and the main method of interacting with that API is via a webservice.', technique: 't1')
Sentence.create(thread_id: '808421', answer_id: 'answer-808537', sentence_text: 'For example, Doubleclick have a published Java API which allows users to interrogate the database tables to get information about their online advertising campaign.', technique: 't1')

Sentence.create(thread_id: '36731919', answer_id: '-1', sentence_text: '-1', technique: 't1')
Sentence.create(thread_id: '36731919', answer_id: 'answer-37434219', sentence_text: 'I had the same problem.', technique: 't1')
Sentence.create(thread_id: '36731919', answer_id: 'answer-39095848', sentence_text: 'using AppCompat Support Library', technique: 't1')
Sentence.create(thread_id: '36731919', answer_id: 'answer-50599816', sentence_text: 'I made following helper method to set a drawable with tint and it works at least from API level 16 up to x.', technique: 't1')

Sentence.create(thread_id: '34750808', answer_id: '-1', sentence_text: '-1', technique: 't1')
Sentence.create(thread_id: '34750808', answer_id: 'answer-34750928', sentence_text: 'The answer below is obsolete as when the answer was provided the REST API was not documented', technique: 't1')
Sentence.create(thread_id: '34750808', answer_id: 'answer-34751003', sentence_text: 'Azure resources are managed by ARM API', technique: 't1')
Sentence.create(thread_id: '34750808', answer_id: 'answer-34751572', sentence_text: "You'll notice that as you navigate around, you'll notice that the right-hand pane displays the URL of the resource and you can even", technique: 't1')

Sentence.create(thread_id: '15796304', answer_id: '-1', sentence_text: '-1', technique: 't1')
Sentence.create(thread_id: '15796304', answer_id: 'answer-15796353', sentence_text: 'Please use <code>since</code> parameter in your GET request.', technique: 't1')
Sentence.create(thread_id: '15796304', answer_id: 'answer-15796364', sentence_text: 'If you check the response headers for that request Github provides pagination links', technique: 't1')
Sentence.create(thread_id: '15796304', answer_id: 'answer-15816836', sentence_text: 'Both of the existing answers are 100% correct, but I would advise you to use a wrapper for whatever language you happen to be doing this in.', technique: 't1')
```