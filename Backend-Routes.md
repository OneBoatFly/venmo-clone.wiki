**All Endpoints Except Login Require User Authentication**

# Session
## Login
Return an authenticated user
* Request:
    * Method: POST
    * URL: `/api/auth/login
    * Body:
      ```
      {
         "email": "user@email.com",
         "password": "password"
      }
      ```

## Logout
Return a message
* Request:
    * Method: GET
    * URL: `/api/auth/logout

## Signup
Return an authenticated user
* Request:
    * Method: POST
    * URL: `/api/auth/signup
    * Body:
      ```
      {
         "email": "user@email.com",
         "password": "password",
         "firstName": "Yizhou",
         "LastName": "Zhang",
         "imageUrl": "img/url"
      }
      ```

# Transactions
## Get one transaction of user
Return one transaction info by id
* Request:
    * Method: GET
    * URL: `/api/transactions/:id`
    * Body: None

## Get all transaction of user
Return all transaction info
* Request:
    * Method: GET
    * URL: `/api/transactions`
    * Body: None

## Create one transaction
Creates and returns a new transaction
* Request:
    * Method: POST
    * URL: `/api/transactions`
    * Body: 
        ```
        {
            "toUserId": 1,
            "amount": 19900,
            "note": "Pizza"
        }
        ```

# Open Requests (Full CRUD)
## Get open requests
Return all open requests of the current user
* Request
    * Method: GET 
    * URL: `/api/requests`
    * Body: None

## Create an open request
Return a newly created open request
* Request
    * Method: POST
    * URL: `/api/requests`
    * Body: 
        ```
        {
            "toUserId": 1,
            "amount": 19900,
            "note": "Pizza"
        }
        ```

## Edit an open request
Return the edited open request
* Request:
    * Method: PUT
    * URL: `/api/requests` 
    * Body:
        ```
        {
            "amount": 19900,
            "note": "Pizza"
        }
        ```

## Delete an open request
Return deleted message
* Request
    * Method: DELETE
    * URL: `/api/requests`
    * Body: None


# Direct Messages - Live Chat
## Get direct messages 
Return all messages from a group
* Request:
  * Method: GET
  * URL: `/api/messages/groups/:groupId`
  * Body: None

## Create a message from a group
Create and return a new direct message
* Request:
  * Method: POST
  * URL: `/api/messages/groups/:groupId`
  * Body: 
    ```
    {
        groupId: 1,
        userId: 1,
        context: “Hello World!”
    }
    ```

# Search Messages
## Get search messages results
Return all messages responding to the keyword(s)
* Request:
  * Method: GET
  * URL: `/api/messages/`
  * Query Parameters:
    * content: keywords
  * Body: None

## Update a user
Return the updated user
* Request:
    * Method: PUT
    * URL: `/api/users/:id` 
    * Body:
        ```
        {
            username: “blablabla”,
            is_active: True,
            status: "new status",
        }
        ```