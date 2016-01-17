## Working [Gitlab CE](https://about.gitlab.com/downloads/)-[Redmine](http://www.redmine.org/) integration
Tested with GitLab 8.4 and Redmine 3.2

### Redmine preparation
Take care of your installed and running instance of Redmine (at *redmine_url.com*): 
* Download and install the [**redmine-oauth-provider**](https://github.com/suer/redmine_oauth_provider) plugin (installation instructions available at the plugin's location, including restart of Redmine at the end) 
* Visit the *redmine_url.com/oauth_clients/* with an account with Redmine Administrator privileges, create a new app by specifying the: app's name (Gitlab), Main app URL (*gitlab_url.com*) and callback url (*gitlab_url.com/auth/redmine/callback* - **Note:** the "*redmine*" part of the URL means we have to name that way the Gitlab's omniauth connector later!) and note the **Consumer Key** and **Consumer Secret** upon clicking the "Register" button.

###Gitlab installation
* Go to your */gitlab_install_folder/* and install gem [**omniauth-redmine**](https://github.com/suer/omniauth-redmine)
* Open your */gitlab_install_folder/config/gitlab.yml* file (as git user), locate the *omniauth* section and make sure it looks like this:
```
  omniauth:
    enabled: true
    allow_single_sign_on: true
    block_auto_created_users: false
    auto_link_ldap_user: false
    providers:
       - { name: 'redmine',
           app_id: 'nyuHGrUuMEjN6pNwiu46M0zK9vIlgTRDqaAANX1x',
           app_secret: 'zn3zQXD4MZFzsTMMfXZH3T0PLjDAdbt4VX6OCun6',
           args: {
                   redmine_base_url: 'http://work.smallideafactory.com/' } }
```
* Open your */gitlab_install_folder/config/initializers/devise.rb* (as git user), and make sure to add the *config.omniauth* line like this:
```
...
  # ==> ORM configuration
  # Load and configure the ORM. Supports :active_record (default) and
  # :mongoid (bson_ext recommended) by default. Other ORMs may be
  # available as additional gems.
  require 'devise/orm/active_record'

  config.omniauth :redmine, "PASTE YOUR CONSUMER KEY FROM REDMINE HERE", "PASTE YOUR CONSUMER SECRET FROM REDMINE HERE", :redmine_base_url => "http://redmine_url.com/"
  # ==> Configuration for any authentication mechanism
  # Configure which keys are used when authenticating a user. The default is
...
```
* Restart your Gitlab. If you get Unicorn errors during the startup, check the syntax of the Gitlab's config files you have edited and restart again.

Visit your *gitlab_url.com*, sign out if you were signed in, and you'll see a "Sign in with **Redmine**" section below the login form.
