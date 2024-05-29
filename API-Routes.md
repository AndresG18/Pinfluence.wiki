# Backend API-Routes 🚙

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## USER AUTHENTICATION/AUTHORIZATION 👥

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* **Request:** endpoints that require authentication
* **Error Response:** Require authentication
  * **Status Code:** 401
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

* **Request:** endpoints that require proper authorization
* **Error Response:** Require proper authorization
  * **Status Code:** 403
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "message": "Forbidden"
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* **Require Authentication:** false
* **Request:**
  * **Method:** GET
  * **URL:** `/api/session`
  * **Body:** none
* **Successful Response when there is a logged in user:**
  * **Status Code:** 200
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```
* **Successful Response when there is no logged in user:**
  * **Status Code:** 200
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's information.

* **Require Authentication:** false
* **Request:**
  * **Method:** POST
  * **URL:** `/api/session`
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```
* **Successful Response:**
  * **Status Code:** 200
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```
* **Error Response: Invalid credentials**
  * **Status Code:** 401
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "message": "Invalid credentials"
    }
    ```
* **Error Response: Body validation errors**
  * **Status Code:** 400
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "message": "Bad Request",
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current user's information.

* **Require Authentication:** false
* **Request:**
  * **Method:** POST
  * **URL:** `/api/users`
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```
* **Successful Response:**
  * **Status Code:** 200
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```
* **Error Response: User already exists with the specified email**
  * **Status Code:** 500
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```
* **Error Response: User already exists with the specified username**
  * **Status Code:** 500
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "message": "User already exists",
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```
* **Error Response: Body validation errors**
  * **Status Code:** 400
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## PIN ROUTES

### Create a Pin

Creates a new pin and returns the created pin's information.

* **Request:**
  * **Method:** POST
  * **URL:** `/api/pins`
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "title": "My New Pin",
      "content_url": "http://example.com/image.jpg",
      "description": "Description of my new pin",
      "link": "link.com",
      "user_id": 1,
      "board_id": 1
    }
    ```
* **Successful Response:**
  * **Status Code:** 201
  * **Body:**
    ```json
    {
      "id": 1,
      "title": "My New Pin",
      "content_url": "http://example.com/image.jpg",
      "description": "Description of my new pin",
      "link": "link.com",
      "user_id": 1,
      "board_id": 1
    }
    ```
* **Error Response:**
  * **Status Code:** 400
  * **Body:**
    ```json
    {
      "message": "Bad Request"
    }
    ```

### Get All Pins

Returns a list of all pins.

* **Request:**
  * **Method:** GET
  * **URL:** `/api/pins`
  * **Headers:**
    * `Content-Type: application/json`
* **Successful Response:**
  * **Status Code:** 200
  * **Body:**
    ```json
    [
      {
        "id": 1,
        "title": "My New Pin",
        "content_url": "http://example.com/image.jpg",
        "description": "Description of my new pin",
        "link": "link.com",
        "user_id": 1,
        "board_id": 1
      },
    ]
    ```

### Get a Pin by ID

Returns details of a specific pin by ID.

* **Request:**
  * **Method:** GET
  * **URL:** `/api/pins/:id`
  * **Headers:**
    * `Content-Type: application/json`
* **Successful Response:**
  * **Status Code:** 200
  * **Body:**
    ```json
    {
      "id": 1,
      "title": "My New Pin",
      "content_url": "http://example.com/image.jpg",
      "description": "Description of my new pin",
      "link": "link.com",
      "user_id": 1,
      "board_id": 1
    }
    ```
* **Error Response:**
  * **Status Code:** 404
  * **Body:**
    ```json
    {
      "message": "Pin not found"
    }
    ```

### Update a Pin

Updates a pin's information and returns the updated pin.

* **Request:**
  * **Method:** PUT
  * **URL:** `/api/pins/:id`
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "title": "Updated Pin Title",
      "content_url": "http://example.com/image.jpg",
      "description": "Updated description"
      "link": "link.com"
    }
    ```
* **Successful Response:**
  * **Status Code:** 200
  * **Body:**
    ```json
    {
      "id": 1,
      "title": "Updated Pin Title",
      "content_url": "http://example.com/image.jpg",
      "description": "Updated description",
      "link": "link.com",
      "user_id": 1,
      "board_id": 1
    }
    ```
* **Error Response:**
  * **Status Code:** 400
  * **Body:**
    ```json
    {
      "message": "Bad Request"
    }
    ```

### Delete a Pin

Deletes a pin by ID.

* **Request:**
  * **Method:** DELETE
  * **URL:** `/api/pins/:id`
  * **Headers:**
    * `Content-Type: application/json`
* **Successful Response:**
  * **Status Code:** 204
  * **Body:** none
* **Error Response:**
  * **Status Code:** 404
  * **Body:**
    ```json
    {
      "message": "Pin not found"
    }
    ```


## BOARD ROUTES

### Get All Boards

Returns a list of all boards.

* **Request:**
  * **Method:** GET
  * **URL:** `/api/boards`
  * **Headers:**
    * `Content-Type: application/json`
* **Successful Response:**
  * **Status Code:** 200
  * **Body:**
    ```json
    [
      {
        "id": 1,
        "name": "My Board",
        "description": "Description of my board",
        "user_id": 1
      },
    ]
    ```

### Get a Board by ID

Returns details of a specific board by ID.

* **Request:**
  * **Method:** GET
  * **URL:** `/api/boards/:id`
  * **Headers:**
    * `Content-Type: application/json`
* **Successful Response:**
  * **Status Code:** 200
  * **Body:**
    ```json
    {
      "id": 1,
      "name": "My Board",
      "description": "Description of my board",
      "user_id": 1
    }
    ```
* **Error Response:**
  * **Status Code:** 404
  * **Body:**
    ```json
    {
      "message": "Board not found"
    }
    ```

### Create a New Board

Creates a new board and returns the created board's information.

* **Request:**
  * **Method:** POST
  * **URL:** `/api/boards`
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "name": "New Board",
      "description": "Description of new board",
      "user_id": 1
    }
    ```
* **Successful Response:**
  * **Status Code:** 201
  * **Body:**
    ```json
    {
      "id": 2,
      "name": "New Board",
      "description": "Description of new board",
      "user_id": 1
    }
    ```
* **Error Response:**
  * **Status Code:** 400
  * **Body:**
    ```json
    {
      "message": "Bad Request"
    }
    ```

### Update a Board

Updates a board's information and returns the updated board.

* **Request:**
  * **Method:** PUT
  * **URL:** `/api/boards/:id`
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "name": "Updated Board Name",
      "description": "Updated description"
    }
    ```
* **Successful Response:**
  * **Status Code:** 200
  * **Body:**
    ```json
    {
      "id": 1,
      "name": "Updated Board Name",
      "description": "Updated description",
      "user_id": 1
    }
    ```
* **Error Response:**
  * **Status Code:** 400
  * **Body:**
    ```json
    {
      "message": "Bad Request"
    }
    ```

### Delete a Board

Deletes a board by ID.

* **Request:**
  * **Method:** DELETE
  * **URL:** `/api/boards/:id`
  * **Headers:**
    * `Content-Type: application/json`
* **Successful Response:**
  * **Status Code:** 204
  * **Body:** none
* **Error Response:**
  * **Status Code:** 404
  * **Body:**
    ```json
    {
      "message": "Board not found"
    }
    ```
## LIKE ROUTES

### Like a Pin

Likes a pin.

* **Request:**
  * **Method:** POST
  * **URL:** `/api/pins/:pin_id/like`
  * **Headers:**
    * `Content-Type: application/json`
* **Successful Response:**
  * **Status Code:** 201
  * **Body:** none
* **Error Response:**
  * **Status Code:** 404
  * **Body:**
    ```json
    {
      "message": "Pin not found"
    }
    ```

### Unlike a Pin

Unlikes a pin.

* **Request:**
  * **Method:** DELETE
  * **URL:** `/api/pins/:pin_id/unlike`
  * **Headers:**
    * `Content-Type: application/json`
* **Successful Response:**
  * **Status Code:** 204
  * **Body:** none
* **Error Response:**
  * **Status Code:** 404
  * **Body:**
    ```json
    {
      "message": "Pin not found"
    }
    ```

## COMMENT ROUTES

### Create a Comment

Adds a comment to a pin.

* **Request:**
  * **Method:** POST
  * **URL:** `/api/pins/:pin_id/comments`
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "content": "My new comment"
    }
    ```
* **Successful Response:**
  * **Status Code:** 201
  * **Body:** none
* **Error Response:**
  * **Status Code:** 404
  * **Body:**
    ```json
    {
      "message": "Pin not found"
    }
    ```

### Get All Comments of a Pin

Returns all comments of a pin.

* **Request:**
  * **Method:** GET
  * **URL:** `/api/pins/:pin_id/comments`
  * **Headers:**
    * `Content-Type: application/json`
* **Successful Response:**
  * **Status Code:** 200
  * **Body:**
    ```json
    [
      {
        "id": 1,
        "content": "My new comment",
        "timestamp": "2024-05-28T12:00:00Z",
        "user_id": 1,
        "pin_id": 1
      },
    ]
    ```
* **Error Response:**
  * **Status Code:** 404
  * **Body:**
    ```json
    {
      "message": "Pin not found"
    }
    ```

### Get a Comment by ID

Returns a specific comment by its ID.

* **Request:**
  * **Method:** GET
  * **URL:** `/api/comments/:comment_id`
  * **Headers:**
    * `Content-Type: application/json`
* **Successful Response:**
  * **Status Code:** 200
  * **Body:**
    ```json
    {
      "id": 1,
      "content": "My new comment",
      "timestamp": "2024-05-28T12:00:00Z",
      "user_id": 1,
      "pin_id": 1
    }
    ```
* **Error Response:**
  * **Status Code:** 404
  * **Body:**
    ```json
    {
      "message": "Comment not found"
    }
    ```

### Update a Comment

Updates an existing comment.

* **Request:**
  * **Method:** PUT
  * **URL:** `/api/comments/:comment_id`
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "content": "Updated comment"
    }
    ```
* **Successful Response:**
  * **Status Code:** 200
  * **Body:** none
* **Error Response:**
  * **Status Code:** 404
  * **Body:**
    ```json
    {
      "message": "Comment not found"
    }
    ```

### Delete a Comment

Deletes an existing comment.

* **Request:**
  * **Method:** DELETE
  * **URL:** `/api/comments/:comment_id`
  * **Headers:**
    * `Content-Type: application/json`
* **Successful Response:**
  * **Status Code:** 200
  * **Body:** none
* **Error Response:**
  * **Status Code:** 404
  * **Body:**
    ```json
    {
      "message": "Comment not found"
    }
    ```
