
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

And then run bundle install command in the terminal.

    bundle install

### ## In order to make Capybara use PhantomJS headless browser through the Poltergeist driver there is one change that needs to be done:

    require 'capybara/poltergeist'

    Capybara.javascript_driver = :poltergeist
    Capybara.register_driver :poltergeist do |app|  
        Capybara::Poltergeist::Driver.new(app, js_error: false)
    end  

Add the above to the test setup file.

After that all that is left to do is run the migration file by typing in rake db:migrate in the terminal line

Now, in order to run any of the cucumber features we type cucumber features/*