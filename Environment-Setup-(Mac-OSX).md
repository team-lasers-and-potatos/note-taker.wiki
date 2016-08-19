### Setting up the development environment on Mac OSX Yosemite 10.10.4.

Requires the following to be setup:
* Ruby 2.3.0
* Ruby on Rails 4.2.5
* postgres 9.4.4

Additionally, the following tools must also be setup:
* homebrew
* rbenv
* npm 
* bower

Let's get started!

1. Install Homebrew  
[Homebrew](http://brew.sh/) is a package manager for Mac that makes installing things simple.  
Run the command `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`.

2. Install rbenv  
[rbenv](https://github.com/sstephenson/rbenv) allows you to have and switch between multiple versions of Ruby cleanly and simply.  
Run the following commands:  
`brew update`  
`brew install rbenv ruby-build`  
_If this command gives you an error about the parent directory being writable but not sticky, run "Repair Disk Permissions" from Disk Utility, then try again._  
`echo 'eval "$(rbenv init -)"' >> ~/.bash_profile`  
Restart your terminal and run `type rbenv` to see if it successfully installed.  

3. Install ruby using rbenv  
Run the command `rbenv install 2.3.0`  

4. Switch to the right version of ruby:  
Run the command `rbenv global 2.3.0`. This will set your global ruby version.  

5. Install Rails  
[Rails](http://rubyonrails.org/) is a web application framework for Ruby.  
Type `ruby --version` and confirm you are using Ruby 2.3.0  
Run the command `gem install rails -v 4.2.5`.  

6. Install Bundler  
[Bundler](http://bundler.io/) is a ruby dependency manager.  
Type `ruby --version` and confirm you are using Ruby 2.3.0.  
Run the command `gem install bundler`.  After, run `bundle install`.

7. Install PostgreSQL  
[PostgreSQL](http://www.postgresql.org/) is a database.  
Run the command `brew install postgresql`.  

8. Install NodeJS  
[NodeJS](https://nodejs.org/) is a javascript server. We're downloading it primary to use its package manager, *npm*.  
Run the command `brew install node`.  
_If you get an error about homebrew not being able to link node, try the solution suggested here: http://developpeers.com/blogs/fix-for-homebrew-permission-denied-issues_

9. Install Bower using NodeJS  
[Bower](https://bower.io/) is a front-end package manager.  
Run the command `npm install -g bower`.  

11. cd into `frontend/` and run `npm install` and `bower install`.  
12. Run `brunch watch --server` to run the frontend. It is available on `localhost:3333`
13. cd into the root folder and use `foreman start -f Procfile-dev` to run the backend.
  * If you don't have foreman installed, install it (alternatively run `bundle exec rails s -p 5000`).
# Getting development environment running
1. Run the database postgres `postgres -D /usr/local/var/postgres`
  * `rake db setup` will setup the database if you don't already have it.
2. Run the rails server via Foreman `foreman start -f Procfile-dev`
3. `cd` into the `frontend/`, run `brunch watch --server`.
4. Go to `localhost:3333`.