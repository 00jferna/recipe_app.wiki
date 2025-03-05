## AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication
  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization
  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

---

## USER (_/api/auth_)

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/auth
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "user": {
        "id": 1,
        "username": "user1"
      }
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/auth/login
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "username": "user1",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "username": "user1"
      }
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

- Error response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "username": "Username is required",
        "password": "Password is required"
      }
    }
    ```

### Log Out a User

Logs out the current user.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/auth/logout
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "User logged out"
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/auth/signup
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "username": "user1",
      "email": "noone@somewhere.com",
      "password": "password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "id": 1,
      "username": "user1",
      "token": ""
    }
    ```

- Error response: User already exists with the specified username

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists",
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required"
      }
    }
    ```

---

## RECIPES (_/api/recipes_)

### Get all Recipes

Returns all Recipes

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/recipes
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "Recipes": {
        {
            "1":{
            "id": 1,
            "name": "Recipe 1",
            "desc": "Notes on Recipe 1",
            "cat": "Breakfast",
            "picture": {}
            },
            "2":{
            "id": 2,
            "name": "Recipe 2",
            "desc": "Notes on Recipe 2",
            "cat": "Snack",
            "picture": {}
            }
        }
      }
    }
    ```

- Error Response: Couldn't find the Recipe list
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Recipe list couldn't be found",
      "statusCode": 404
    }
    ```

### Get Recipe details

Returns details of a Recipe specified by Recipe ID

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/recipes/:id
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "id": 1,
      "name": "Recipe 1",
      "desc": "Notes on Recipe 1",
      "cat": "Breakfast",
      "serving_size": "",
      "ingredients": "",
      "tools": "",
      "instructions": "",
      "picture": {}
    }
    ```

- Error Response: Couldn't find a Recipe with the speicifed id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Recipe couldn't be found",
      "statusCode": 404
    }
    ```

### Create Recipe

Creates and returns new Recipe

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/recipes/create
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "name": "Recipe 1",
      "desc": "Notes on Recipe 1",
      "cat": "Breakfast",
      "serving_size": "",
      "ingredients": "",
      "tools": "",
      "instructions": "",
      "picture": {}
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "id": 1,
      "name": "Recipe 1",
      "desc": "Notes on Recipe 1",
      "cat": "Breakfast",
      "serving_size": "",
      "ingredients": "",
      "tools": "",
      "instructions": "",
      "picture": {}
    }
    ```

- Error Response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Update Recipe

Updates and returns details of a Recipe specified by Recipe ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: PUT
  - URL: /api/recipes/:id
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "name": "Recipe 1",
      "desc": "Notes on Recipe 1",
      "cat": "Breakfast",
      "serving_size": "",
      "ingredients": "",
      "tools": "",
      "instructions": "",
      "picture": {}
    }
    ```

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "id": 1,
      "name": "Recipe 1",
      "desc": "Notes on Recipe 1",
      "cat": "Breakfast",
      "serving_size": "",
      "ingredients": "",
      "tools": "",
      "instructions": "",
      "picture": {}
    }
    ```
- Error Response: Couldn't find a Recipe with the speicifed id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Recipe couldn't be found",
      "statusCode": 404
    }
    ```

- Error Response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {}
    }
    ```

### Delete Recipe

Deletes a Recipe specified by Recipe ID

- Require Authentication: true
- Require Authorization: true
- Request

  - Method: DELETE
  - URL: /api/recipes/:id
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "id": 1,
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```
- Error Response: Couldn't find a Recipe with the speicifed id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Recipe couldn't be found",
      "statusCode": 404
    }
    ```

---

## Ingredients (_/api/ingredients_)

### Get Ingredient List

Returns Ingredient list by specified Recipe ID
