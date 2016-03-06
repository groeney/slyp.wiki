So far we have setup oauth authentication for Google and Facebook which allows users to signin with either of these services. Each slyp application environment (development, staging, production) has a corresponding application setup on each of these services i.e there we have setup 3 facebook apps - slyp-dev, slyp-staging, slyp. We have used predefined omniauth strategies that faciliate the interactions with the application and these third party api's. Look at the respective omniauth strategy gems to see how to configure/customize them further. Configuration is setup in the config/initializers/devise.rb file.

###Facebook Configuration
The facebook apps that slyp connects to are setup in the facebook developer portal for the admin+admin@slyp.io - these credentials are saved in lastpass. Each facebook app is setup to interface with it's respective slyp app and has it's redirect_uri setup approrpiately. This can be found in the "Settings" section under the "Advanced" tab. It is also important to know that for the dev and staging apps that you must add facebook users as "Testers" in the "Roles" section in order for them to be able to successfully authenticate with the facebook app. 

###Google Configuration
The google projects are setup in the console.developers.google.com dashboard for the admin@slyp.io user. To configure valid redirect_uri's you need to navigate to the configure API section and click on the "slyp" credentials. You will then see a section to add a valid domain name for javascript sdk requests and valid redirect_uri's. It's important to note the google cares about http vs https so you will need to configure both as seperate redirect_uri's if you want it to work for both. You will also need to make sure that the google plus api endpoints have been enabled for the project otherwise users will not be able to authenticate with their gmail account. This has already been done for the staging and dev projects.

### Keys & Secrets
There is Secure Note saved in Lastpass that has all of the keys and secrets recorded for each of the apps.

### Callbacks
Callbacks from the third parties after authentication/authorization are handled in the app/controllers/users/omniauth_callback_controller.rb. This controller is declared for use with devise in the routes.rb file