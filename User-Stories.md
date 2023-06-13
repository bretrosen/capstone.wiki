# Users

### Sign Up
* As an unregistered and unauthorized user, I can sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
        * I can enter my email, first name, last, and preferred password on a clearly laid out form.
        * The website should log me in upon successful completion of the sign-up form, so that I can seamlessly access the site's functionality.
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password), so that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form, so that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password), so that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user, so that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the search page, so that I can easily log out to keep my information secure.

# Reviews

## Viewing Reviews

* As a logged in or logged out user, I want to be able to view the most recent reviews.
  * When I'm on the `/reviews` page, I can view a summarized view of the twenty most recently posted reviews, so that I can read current information on professors.

* As a logged in or logged out user, I want to be able to view a specific review.
  * When I'm on the `/reviews/:id` page, I can view the full content of the review, so that I can find detailed information on reviews I'm interested in.

## Creating Reviews

* As a logged in user, I want to be able to post new reviews.