## Program for Workshop: Aug-2


### Initialization

- Fix any remaining installation problems  
- Check and verify Ruby and Rails versions  


### Scaffold

_Sample app_: App for participant registration for a workshop like this.  
_resource_:   participant with typical properties:  
              name, email, profession, attended_meetups (boolean), remarks(text)  


__New app__

› rails new workshop.sample  
› bin/rails s  
» [Browse] localhost:3000  

__The scaffold resource: participant__  

› bin/rails g scaffold participant name:string email:string profession:string \  
                        attended_meetups:boolean remarks:text  
› bin/rake db:migrate  
» [Browse] localhost:3000/participants  

__Index page__  

› bin/rails g controller welcome index  
›  
› Edit config/routes: uncomment: `root 'welcome#index'`  
› Edit app/views/welcome/index.html.erb: Add: Hello world  
» [Browse] localhost:3000  


### Deploy scaffold  

Here we try to get the sample app deployed to heroku  

__Heroku account setup__  

› create heroku account  
› install heroku toolbelt  
› heroku create chennairb-rails-workshop  
› git remote add heroku git@heroku.com:chennairb-rails-workshop.git  

__Heroku Deploy__  

› Edit Gemfile: replace 'sqlite3' with 'pg'  

› git init .; git add .; git commit -m 'first commit'  
› git push heroku master  
› heroku run rake db:migrate  
›  
› [Lecture][short] What happened in the deployment  


### Introductions and lunch break  


### Scaffold Details  

__Concepts__  
› [Lecture][short] HTTP, HTML  
› [Lecture][detailed] Route: (slides 67-70)  
› [Lecture][detailed] MVC  
› [Walkthough][] the files created by the scaffold  

__Another sample scaffold__  
› bin/rails generate coach name email twitter_handle  
› bin/rake db:migrate   
» [Browse] localhost:3000/coaches  

### Introduction to ruby  

__ruby basics__  

› ruby hello-world-program.rb  
› irb› puts 'Hello world'  
› [Lecture][detailed] Hello world (slides: 5-25)  
› Exercises (from slides)  
› [Lecture][detailed] Arrays/Loops/Hashes/Methods (slides: 26-46)  
› Exercises (from slides)  

__ruby OOP__  

› [Lecture][short] Class and method  
› [Lecture][short] Class methods  
› [Lecture][short] Ruby Object model  
› [Lecture][short] Inheritence and composition  
› [Lecture][short] Polymorphism  

__ruby gems__  

› [Lecture][short] intro to the gem ecosystem  
› Ruby standard library  
› ruby-toolbox.com  


### Break  


### Back to the app  

__Console__

› Use the Rails console to see the value of active-record objects  
  › Rails console  
  › heroku run console  
  › Participant.last  

__Model operations__  

› Validations: add for email  
› Database migrations: add a field to participant living_in_chennai:boolean  
› Associations: Add has_maby between coaches and participants  

__Adding a gem__  

To demonstrate how common it is to use gems instead of coding.  
› Add and configure the devise gem  

__Redeploy__  


### Break  

### About Testing  

› [Lecture][short] Minitest/Rspec  
› [Walkthrough][] Auto generated test templates  
› A sample test  


### Terms: walkthrough  

Very small details about some commonly heard terms.   
To just get people started  

› Version managers: rvm, rbenv  
› Internationalization  
› Front-end: Jquery, Ember  
› Design: Bootstrap  
› Testing: TDD  
› Sys-admin: Nginx, Apache, Ubuntu, Capistrano, unicorn  
› Cloud: Heroku, AWS, Digital Ocean  
› Server automation: Chef, Puppet, Ansible, Docker  

### About the Ruby Community  

› Local ruby community  
› Global communities  
› MINSWAN  
› Participation of women  


---

Slides: http://www.slideshare.net/vysakh0/ruby-on-rails-for-beginners






