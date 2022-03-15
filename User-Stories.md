# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * After submitting the form the website should log me in
      * So that I can access the site's whole functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can access the site's whole functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the log in page.
      * So that I can easily log out to keep my information secure.

## Optimal Path

* As a logged in user I want to be able to find the most optimal path through the current layout while picking up all items
 * While I'm on the '/' page I want to be able to find the most optimal path

## Layout

### Creating a layout

* As a logged in user I want to be able to create a new layout from a blank canvas
 * When I'm on the '/' page I want to be able to create a new layout and save it

### Viewing Layout

* As a logged in user I want to be able to view my previously created layouts
 * When I'm on the '/' page I want to be able to get a list of all of the layouts I have created and view them in the grid

### Update layout

* As a logged in user I want to be able to change layouts that I had previously created
 * When I am on the '/' page I want to be able to edit my layout by not only changing the layout but also its name

* As a logged in user I want to be able to add items to my layout
 * When I am on the '/' page I want to be able to add items to my layout as different points

### Deleting Layout
* As a logged in user I want to be able to delete a layout and all the items associated with it 
 * When I am on the '/' page I want to be able to delete a layout that I previously created

## Items

### Creating Items
* As as a logged in user I want to be able to create Items
 * When I am on the '/' page I want to be able to create items for the associated layout

### Viewing Items

* As a logged in user I want to be able to view Items that I had previously created associated with the current layout
 * When I am on the '/' page I want to be able to view items for the layout I am currently in

### Updating Items

* As a logged in user I want to be able to update previously created items
 * When I am on the '/' page I want to be able to update the name and weight of items that I have created

### Deleting Items
* As a logged in user I want to be able to delete items that I had previously created associated with the current layout
 * When I am on the '/' page I want to be able to delete an item

