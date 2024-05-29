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

## Pins

### View Pins
* As a logged-in user or visitor, I want to see all posted Pins.
  * Route: `/pins`
    * Show all posted Pins.

### Create Pin
* As a logged-in user, I want to create new posts.
  * Route: `/pins/new`
    * Create a new Pin. Upon creation, redirect to Pin details page at `/pins/:pin_id`.

### Update Pin
* As a logged-in user, I want to update my posts.
  * Route: `/pins/:pin_id/edit`
    * Update details of a Pin owned by the current user. Upon submission, redirect to updated Pin details page at `/pins/:pin_id`.

### Delete Pin
* As a logged-in user, I want to delete my posts.
  * Route: `/pins/:pin_id/delete`
    * Delete a Pin owned by the current user. Upon deletion, redirect to the user's profile page at `/users/:user_id`.

## Boards

### View Boards
* As a logged-in user, I want to see all boards on a user's profile.
  * Route: `/boards/:user_id`
    * Show all boards on the user's profile.

### Create Board
* As a logged-in user, I want to create new boards and add/remove Pins.
  * Route: `/boards/new`
    * Create a new Board. Upon creation, redirect to Board details page at `/boards/:board_id`.

### Update Board
* As a logged-in user, I want to update my boards.
  * Route: `/boards/:board_id/edit`
    * Update details of a Board owned by the current user. Upon submission, redirect to updated Board details page at `/boards/:board_id`.

### Delete Board
* As a logged-in user, I want to delete my boards.
  * Route: `/boards/:board_id/delete`
    * Delete a Board owned by the current user. Upon deletion, redirect to the user's profile page at `/users/:user_id`.

## Comments

### View Comments
* As a logged-in user or visitor, I want to see all comments on a pin.
  * Route: `/pins/:pin_id/comments`
    * Show all comments on a Pin.

### Create Comment
* As a logged-in user, I want to create new comments on a pin.
  * Route: `/pins/:pin_id/comments/new`
    * Create and post a comment on a Pin. Upon submission, redirect to Pin details page at `/pins/:pin_id`.

### Update Comment
* As a logged-in user, I want to update my comments on a pin.
  * Route: `/pins/:pin_id/comments/:comment_id/edit`
    * Update a comment on a Pin owned by the current user. Upon submission, redirect to Pin details page at `/pins/:pin_id`.

### Delete Comment
* As a logged-in user, I want to delete my comments on a pin.
  * Route: `/pins/:pin_id/comments/:comment_id/delete`
    * Delete a comment on a Pin owned by the current user. Upon deletion, redirect to Pin details page at `/pins/:pin_id`.

## LikedPins

### View LikedPins
* As a logged-in user, I want to see all Pins I liked.
  * Route: `/favorites`
    * Show all favorited Pins.

### Like Pins
* As a logged-in user, I want to like Pins.
  * Route: `/pins/:pin_id/like`
    * like a Pin.

### Unlike Pin
* As a logged-in user, I want to like Pins.
  * Route: `/pins/:pin_id/unlike`
    * unlike a Pin.

## Bonus: Labels

### View Labels
* As a logged-in user, I want to view labels on Pins.
  * Route: `/pins/:pin_id/labels`
    * Show labels on a Pin.

### Add Label
* As a logged-in user, I want to add labels to my Pins.
  * Route: `/pins/:pin_id/labels/new`
    * Add a label to a Pin.

### Update Label
* As a logged-in user, I want to update labels on my Pins.
  * Route: `/pins/:pin_id/labels/:label_id/edit`
    * Update a label on a Pin.

### Delete Label
* As a logged-in user, I want to delete labels from my Pins.
  * Route: `/pins/:pin_id/labels/:label_id/delete`
    * Delete a label from a Pin.

## Search/Filter 🔎

### View Search Results
* As a logged-in or visiting user, I want to search for specific Pins by label.
  * Route: `/search`
    * Show search results based on the label.

## Direct Messaging

### Send Message
* As a logged-in user, I want to send direct messages to other users.
  * Route: `/messages/new`
    * Create and send a direct message to another user.

### View Message History
* As a logged-in user, I want to view my message history.
  * Route: `/messages`
    * Show all my sent and received messages.

### Delete Message
* As a logged-in user, I want to delete messages from my message history.
  * Route: `/messages/:message_id/delete`
    * Delete a message from my message history.

