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

## BUSINESS 🏪

### Get all Businesses

Returns a list of businesses.

* **Require Authentication:** false
* **Request:**
  * **Method:** GET
  * **URL:** `/api/bus`
  * **Body:** none
* **Successful Response:**
  * **Status Code:** 200

### Get all Businesses owned by the Current User

Returns all the businesses owned (created) by the current user.

* **Require Authentication:** true
* **Request:**
  * **Method:** GET
  * **URL:** `/api/bus/current`
  * **Body:** none
* **Successful Response:**
  * **Status Code:** 200

### Get details of a Business from an id

Returns the details of a business specified by its id.

* **Require Authentication:** false
* **Request:**
  * **Method:** GET
  * **URL:** `/api/bus/:bus_id`
  * **Body:** none
* **Successful Response:**
  * **Status Code:** 200
* **Error Response: Couldn't find a Business with the specified id**
  * **Status Code:** 404

### Create a Business

Creates and returns a new business.

* **Require Authentication:** true
* **Request:**
  * **Method:** POST
  * **URL:** `/api/bus`
* **Successful Response:**
  * **Status Code:** 201
* **Error Response: Body validation errors**
  * **Status Code:** 400

### Add an Image to a business based on the Business’s id

Create and return a new image for a business specified by id.

* **Require Authentication:** true
* **Require proper authorization:** Business must belong to the current user
* **Request:**
  * **Method:** POST
  * **URL:** `/api/bus/:bus_id/images`
* **Successful Response:**
  * **Status Code:** 200
* **Error Response: Couldn't find a Business with the specified id**
  * **Status Code:** 404

### Edit a Business

Updates and returns an existing business.

* **Require Authentication:** true
* **Require proper authorization:** Business must belong to the current user
* **Request:**
  * **Method:** PUT
  * **URL:** `/api/bus/:bus_id`
* **Successful Response:**
  * **Status Code:** 200
* **Error Response: Body validation errors**
  * **Status Code:** 400
* **Error Response: Couldn't find a Business with the specified id**
  * **Status Code:** 404

### Delete a Business

Deletes an existing business.

* **Require Authentication:** true
* **Require proper authorization:** Business must belong to the current user
* **Request:**
  * **Method:** DELETE
  * **URL:** `/api/bus/:bus_id`
  * **Body:** none
* **Successful Response:**
  * **Status Code:** 200
  * **Headers:**
    * `Content-Type: application/json`
  * **Body:**
    ```json
    {
      "message": "Successfully deleted"
    }
    ```
* **Error Response: Couldn't find a Business with the specified id**
  * **Status Code:** 404

## REVIEWS ⭐️

### Get all Reviews of the Current User

Returns all the reviews written by the current user.

* **Require Authentication:** true
* **Request:**
  * **Method:** GET
  * **URL:** `/api/reviews/current`
  * **Body:** none
* **Successful Response:**
  * **Status Code:** 200

### Get all Reviews by a Business’s id

Returns all the reviews that belong to a business specified by id.

* **Require Authentication:** false
* **Request:**
  * **Method:** GET
  * **URL:** `/api/bus/:bus_id/reviews`
  * **Body:** none
* **Successful Response:**
  * **Status Code:** 200
* **Error Response: Couldn't find a business with the specified id**
  * **Status Code:** 404

### Create a Review for a Business based on the Business’s id

Create and return a new review for a business specified by id.

* **Require Authentication:** true
* **Request:**
  * **Method:** POST
  * **URL:** `/api/bus/:bus_id/reviews`
* **Successful Response:**
  * **Status Code:** 201
* **Error Response: Body validation errors**
  * **Status Code:** 400
* **Error Response: Couldn't find a Business with the specified id**
  * **Status Code:** 404
* **Error Response: Review from the current user already exists for the Business**
  * **Status Code:** 500

### Edit a Review

Update and return an existing review.

* **Require Authentication:** true
* **Require proper authorization:** Review must belong to the current user
* **Request:**
  * **Method:** PUT
  * **URL:** `/api/reviews/:review_id`
* **Successful Response:**
  * **Status Code:** 200
* **Error Response: Body validation errors**
  * **Status Code:** 400
* **Error Response: Couldn't find a Review with the specified id**
  * **Status Code:** 404

### Delete a Review

Delete an existing review.

* **Require Authentication:** true
* **Require proper authorization:** Review must belong to the current user
* **Request:**
  * **Method:** DELETE
  * **URL:** `/api/reviews/:review_id`
  * **Body:** none
* **Successful Response:**
  * **Status Code:** 200
* **Error Response: Couldn't find a Review with the specified id**
  * **Status Code:** 404

## IMAGES 📸

### Delete a Business's Image

Delete an existing image for a Business.

* **Require Authentication:** true
* **Require proper authorization:** Business must belong to the current user
* **Request:**
  * **Method:** DELETE
  * **URL:** `/api/images/:image_id`
  * **Body:** none
* **Successful Response:**
  * **Status Code:** 200
* **Error Response: Couldn't find a Business Image with the specified id**
  * **Status Code:** 404

## ADD QUERY FILTERS TO GET ALL BUSINESSES 🔎

### Query Filters on Search 
Return businesses filtered by query parameters.

* **Require Authentication:** false
* **Request:**
  * **Method:** GET
  * **URL:** `/api/bus`
  * **Query Parameters:**
    * `page`: integer, minimum: 1, maximum: 10, default: 1
    * `size`: integer, minimum: 1, maximum: 20, default: 20
    * `minLat`: decimal, optional
    * `maxLat`: decimal, optional
    * `minLng`: decimal, optional
    * `maxLng`: decimal, optional
    * `minPrice`: decimal, optional, minimum: 0
    * `maxPrice`: decimal, optional, minimum: 0
  * **Body:** none
* **Successful Response:**
  * **Status Code:** 200