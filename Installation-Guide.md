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
wget http://cache.ruby-lang.org/pub/ruby/2.5/ruby-2.5.3.tar.gz # This projects uses Ruby 2.5.3
tar -xzf ruby-2.1.3.tar.gz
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
8. That's it! visit `localhost` on a web browser, a welcome page from Nginx should appear.