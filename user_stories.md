# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the login page.
      * So that I can easily log out to keep my information secure.

## Cars
### Create Car
* As a logged in user, I want to be able to create car.
  * I want to have a “Create Car” link/button in the “Cars” dropdown
  * I want to be taken to a form/window for car creation
  * I want to be able to specify the car's info
  * I expect myself to be the car owner in the car's details
### View Cars
* I want to be able to:
  * Navigate to a list of all cars of the website
  * Have access to the details of the car
### Update Cars
* As an owner of an existing car, I want to be able to update it:
  * Change the info of the car
  * Add new images to the car using a convenient form/window
  * Remove car from the list
### Delete Cars
* As an owner of an existing car, I want to be able to delete it. As a consequence:
  * All the images of the car will no longer be exist.
  * All reviews of the car will be deleted and will not be accessible to its former members. 

## Reviews
### Create Review
* As an authorized user, I want to be able to create a review and rate cars.
  * When I'm on car detail page:
    * I can create a review to a car.
    * I can rate this car.
### Viewing Reviews
* As a logged in user, I want to see the reviews of the car by other users.
  * When I'm on car detail page:
    * I can see all of the reviews that are belong to car.
      * So that I can see average rate of the car.
### Updating Reviews
* As a logged in user, I want to be able to edit my review.
  * When I'm on any of my reviews: 
    * I can edit the review I have wrote to the car.
      * So that I can fix any message and rates of the car.
### Deleting Reviews
* As a logged in user, I want to be able to delete my review.
  * When I'm on any of my reviews:
    * I can select any of my reviews to delete from the car detail page.
      * So I can take back anything I have reviewed if I change my mind.

## Wishlist
### Adding to wishlist
* As an authorized user, I want to be able to add a car to a wishlist.
  * When I'm on cars detail page:
    * I can add a car to my wishlist and description to it.
### Viewing wishlist
* As a logged in user, I want to see my wishlist.
  * When I'm on my wishlist page:
    * I can see all of the cars that belong to this list.
      * So that I can see a car and description to it.
### Deleting Car from wishlist
* As a logged in user, I want to be able to delete car from my wishlist.
  * When I'm on my wishlist page:
    * I can select any of my car to delete from the wishlist page.

## Test drive
### Create appointment for test drive
* As an authorized user, I want to be able to create an appointment for test drive specific car.
  * When I'm on car detail page:
    * I can create an appointment to a car by choosing date.
### Viewing my test drive
* As a logged in user, I want to see the test drives for the car.
  * When I'm on my test drives page:
    * I can see all of the test drives that are belongs to me.
### Updating test drives
* As a logged in user, I want to be able to edit my test drives by changing dates.
  * When I'm on my test drives page:
    * I can change dates for car test drive.
### Deleting test drives
* As a logged in user, I want to be able to remove my test drive.
  * When I'm on my test drives page:
    * I can select any of my test drives to delete from the test drive detail page.
