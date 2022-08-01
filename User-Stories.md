# User Stories

## Users / Accounts
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the ``users/sign-up`` page:
        * I would like to be able to enter my username, email, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the ``users/log-in`` page:
        * I would like to be able to enter my username/email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.

### Demo user
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the ``users/sign-up`` and ``users/log-in`` pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the ``users/sign-up`` or ``users/log-in`` pages:
        * I can click on a Demo User button to log me in and allow me to view pages and interact with the sites features.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to the home page.
            * So that I can easily log out to keep my information secure.

## Maps 
* As a logged in user, I want to be able to create graph visualizations in an easy to navigate grid in order to better help me understand path finding algorithms.
    * I want to be able to create a map with the blank grid of cells presented to me upon entering this section of the site
        * I want start and end tools, along with wall tools I can use to place down obstacles
            * This way, I can view how the algorithm traverses complex paths
* As a logged in user, I want to be able to save my map into a template in order to reuse my layout.
    * I want to be able to save my map with an easy to find save button.
        * Upon clicking my save button I would like to specify my maps name.
    * I want to be able to load my maps with a dropdown menu clearly presented to me in my list of tools.
* As a logged in user, I want to be able to delete my saved templates so I can remove ones I no longer like.
    * I want to be able to delete my template with an easy to find button, in my template dropdown menu.
        * Upon clicking the delete button I would like a confirmation prompt to appear, in order to stop accidental clicks.
* As a logged in user, I want to be able to view the algorithm traversing my map.
    * I want to be able to play my templates with an easy to find play button listed in my tools navbar.
        * So I can watch the algorithm traverse my map whenever I please.

## Obstacles
* As a logged in user, I want to be able to create an obstacle on my map.
    * I want to be able to place any obstacle type I want within my map.
        * I want to be able to select my obstacle type in a neatly laid out navigation bar.
* As a logged in user, I want to be able to view the algorithm traversing my obstacles.
    * I want to be able to play the algorithm with an easy to find play button located within my tool bar
* As a logged in user, I want to be able to change my obstacle type on the fly.
    * I want to be able to click on an existing obstacle to change its type.
        * So I can conveniently change my map.
* As a logged in user, I want to be able to delete an obstacle on the fly.
    * By right clicking on an obstacle, I would expect the obstacle to be removed.