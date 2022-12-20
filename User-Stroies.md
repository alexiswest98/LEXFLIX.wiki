# User Stories

## Users/ Accounts

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and password on a clearly laid out form.
    * The website will also prompt the user to a fake credit card/billing page before being able to fully sign up.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass so that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` page to allow me to visit the site as a demo without signing up or logging in.
  * When I'm on the`/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.

## Movies

### View Movies on Home Page

* As a logged in user, I want to be able to navigate the main splash page easily.
  * When I'm on the home page:
    * I can hover all movies which are clickable links to preview a snippet of the movie.
      * I can further click on the movie I'm interested in to open a movie details modal.

### Get Movie Details

* As a logged user, I want to be able to view the little details of a movie hidden on the splash page.
  * When I'm on the `movie/:id` page/modal:
    * I can view the year, rating, hour duration, description, cast members([3 max]), and genres([3 max]).
    * I can add ratings to movies by clicking a thumbs up, thumbs neutral, or thumbs down button.
    * I can edit those previously made ratings.
    * I can delete those previously made ratings.
      * There will also be a portion where a user may find a preview of "More Like This" where related movies are previewed based off genre.

## My Lists

* As a logged in user, I am able to customize and navigate a `browse/my-list` page.
  * When I'm on the `browse/my-list` page:
    * I can view all the movies I have saved in previews. Similar to the get details of movie modal, the movies will be clickable movie 
      cards similar to the home page where one can see more details. 
    * I can remove movies from my list which will quickly update your page to be the appropriate "my-list" movies. 
    * I can add movies to the `browse/my-list` page by having a "+" button on every movie detail modal allowing for easy user interface.


### BONUS FEATURES

* Search, TV shows, Theme Changer