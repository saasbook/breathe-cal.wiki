
# Set up Development

Because of some customizations that were made in the develpoment process, one first has to perform multiple steps in order to be able to run the included testing features

## Add the following gems:

    gem 'cucumber-rails', :require => false
    gem 'database_cleaner'
    gem 'rspec-rails'
    gem 'capybara'
    gem 'poltergeist'
    gem 'phantomjs', '1.9.8'
    gem 'selenium-webdriver'
    gem 'gmaps4rails'
    gem 'geocoder'

And then run bundle install and bundle exec rails scommand in the terminal.

    bundle install

As well, type npm install phantomjs to install phantomjs 

    npm install phantomjs

Make sure to also run the command 

    bundle exec rails s

In order to make Capybara use PhantomJS headless browser through the Poltergeist driver there is one change that needs to be done:

    require 'capybara/poltergeist'

Add the code below to the test setup file.


    Capybara.javascript_driver = :poltergeist
    Capybara.register_driver :poltergeist do |app|  
        Capybara::Poltergeist::Driver.new(app, js_error: false)
    end  


After that all that is left to do is run the migration file by typing in rake db:migrate in the terminal line

    rake db:migrate



# Running Tests

Best practice to use bundle exec before all the following commands

## All tests

    run rake

## Cucumber tests

    bundle exec cucumber
    bundle exec cucumber path/to/file.feature    # for specific feature files
    bundle exec cucumber --tags @tagname         # for specific tags

## Rspec tests

    bundle exec rspec --color
    bundle exec rspec path/to/file.rb for        # for specific rspec files
    bundle exec rspec path/to/file.rb:15         # for specific lines