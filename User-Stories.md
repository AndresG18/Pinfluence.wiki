# User Stories 📚

## Users 👥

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
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like a button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via a log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

## Businesses 🏪

### View business

* As a logged-in user or visitor, be able to see all business listings.
  * Route: `/`
    * Show all listings.

* As a logged-in user or visitor, be able to see the details of a listing.
  * Route: `/:bus_id`
    * Show a listing, including details and reviews.

* As a logged-in user, be able to see all owned businesses.
  * Route: `/current`
    * Show all listings owned by current user.

### Create business

* As a logged-in user, be able to create my own business listing.
  * Route: `/`
    * Create/submit new business. Upon submission, redirect to newly created business details page at <route>.

### Update business

* As a logged-in user, be able to edit/update owned business listings.
  * Route: `/:bus_id`
    * Update details of a business owned by current user. Upon submission, redirect to updated business details page at <route>.

### Delete business

* As a logged-in user, be able to delete owned business listings.
  * Route: `/:bus_id`
    * Delete a business owned by current user. Upon deletion, redirect to page listing of all business owned by current user at <route>.

## Reviews ⭐️

### View reviews

* As a logged-in user or visitor, be able to see all reviews of a business.
  * Route: `/:bus_id/reviews`
    * Show all reviews of a listing.

### Create review

* As a logged-in user, be able to create/submit a review of a business.
  * Route: `/:bus_id/reviews`
    * Create and post a review, including a rating, of a business not owned by current user.

### Update review

* As a logged-in user, be able to edit/update reviews.
  * Route: `/:bus_id/reviews`
    * Update a review and rating posted by current user.

### Delete review

* As a logged-in user, be able to delete reviews.
  * Route: `/:bus_id/reviews`
    * Delete a review and rating posted by current user.

## Business Images 📸

### View Images
* Logged in or visiting users can view images of the specific business that they visit and can also see their preview image when searching for varying businesses.
 * Route: `/:bus_id`

### Create Images 
* Logged in users that own the business can create images to be displayed on their business landing page.
* Utilizing links from their images, they can enter them into the business form page to be added into their landing page.
* Images will appear at the top of the landing page for users to see right away.
* If I am not the owner of this business, I will not have any access to editing the business landing page
 * Route: `/:bus_id`

### Remove Images
* Logged in users that own the business can remove any images that may seem uncorrelated to the user’s owned business.
* If I am the owner of the business, I should be able to see a edit business button
* In doing so, I can see the images that are already uploaded and would just need to delete them. 
* Once I click done, the images I deleted should be gone on the business landing page
 * Route: `/:bus_id/image_id`

## Search/Filter 🔎

### View Results of the Search/Filter
* Logged in or visiting Users will be able search for specific businesses by name or filter by the average star rating, location, name, or review at the top center of the navigation bar.
* The search bar will say “Search for businesses here…”
* In entering the search, I should see a list of businesses or specific business based on what was searched for by name
* Filtered searches, should see it filtered by location, average star rating, or reviews.
 * Route: `/:bus_id/<pagination/search>`


### Creating Search/Filters
* When I type in a business name, I should see a result of the business load onto the page
* When I filter the businesses by location, average star rating, or by reviews, I should see a list of businesses load onto the page.
* Route: `/:bus_id/<pagination/search>`

