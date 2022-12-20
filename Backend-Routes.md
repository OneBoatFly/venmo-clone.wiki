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
## Get one transaction detail by id
Return one transaction info
* Request:
    * Method: GET
    * URL: `/api/transactions/:transactionId`
    * Body: None
* Return:
    * Body:
    ```
    {
      "id": 1,
      "fromUserId": 1
      "toUserId": 2,
      "amount": 19900,
      "note": "Pizza"
      "createdAt": "timestamp",
      "numberOfLikes": 4,
      "numberOfComments": 3,
      "comments": [
        {
          "id": 1,
          "body": "Great dinner!",
          "userId": 2,
          "transactionId": 1,
          "createdAt": "timestamp"
        },
        {...}
      ]  
    }
    ```

## Get all transaction of user
Return all transaction info
* Request:
    * Method: GET
    * URL: `/api/transactions`
    * Body: None
* Return:
    * Body:
    ```
    {
      "UserTransactions": [
        {
          "id": 1,
          "fromUserId": 1
          "toUserId": 2,
          "amount": 19900,
          "note": "Pizza"
          "createdAt": "timestamp",
          "numberOfLikes": 4,
          "numberOfComments": 3     
        },
        {
          ...
        }
      ],
      "FriendsTransactions": [...]
    }
    ```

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
* Return:
    * Body:
    * Body:
    ```
    {
      "RequestTos": [
        {
          "id": 1,
          "fromUserId": 1
          "toUserId": 2,
          "amount": 19900,
          "note": "Pizza"
          "createdAt": "timestamp"  
        },
        {
          ...
        }
      ],
      "RequestFroms": [...]
    } 
    ``` 

## Create an open request
Return a newly created open request
* Request
    * Method: POST
    * URL: `/api/requests`
    * Body: 
        ```
        {
            "to_user_id": 1,
            "amount": 19900,
            "note": "Pizza"
        }
        ```

## Edit an open request
Return the edited open request
* Request:
    * Method: PUT
    * URL: `/api/requests/:requestId` 
    * Body:
        ```
        {
            "amount": 19900,
            "note": "Pizza"
        }
        ```

## Delete an open request
Return success message
* Request
    * Method: DELETE
    * URL: `/api/requests/:requestId`
    * Body: None

# Comments (Full CRUD)
## Get all comments of a transaction
Return all comments of a transaction
* Request
    * Method: GET 
    * URL: `/api/comments`
    * Query parameter: `transactionId=1`
    * Body: None

## Create a comment
Return a newly created comment
* Request
    * Method: POST
    * URL: `/api/comments`
    * Query parameter: `transactionId=1`
    * Body: 
        ```
        {
            "body": "great dinner!"
        }
        ```

## Edit a comment
Return the edited comment
* Request:
    * Method: PUT
    * URL: `/api/comments/:commentId`
    * Body:
        ```
        {
            "body": "great brunch!"
        }
        ```

## Delete a comment
Return deleted message
* Request
    * Method: DELETE
    * URL: `/api/comments/:commentId`
    * Query parameter: `transactionId=1`
    * Body: None


# Friends (Full CRUD)
## Get all friend
Return a list of friends of the users
* Request:
  * Method: GET
  * URL: `/api/friends`
  * Body: None
* Return:
  ```
  {
    "Friends": [...],
    'PendingFriendsFrom': [...],
    'PendingFriendsTo': [...]
  }
  ```

## Create a friend request
Return friend request
* Request:
  * Method: POST
  * URL: `/api/friends`
  * Query parameter: `to_user_id=2`
  * Body: None

## Accept a friend request
Return friend request
* Request:
  * Method: PATCH
  * URL: `/api/friends`
  * Query parameter: `from_user_id=1`
  * Body: None

## Delete a friend
Return success message
* Request:
  * Method: DELETE
  * URL: `/api/friends`
  * Query parameter: `unfriend_user_id=2`
  * Body: None


# Likes
## Like a transaction
Return None
* Request:
  * Method: POST
  * URL: `/api/likes`
  * Query parameter: `transactionId=1`
  * Body: None

## Unlike a transaction
Return None
* Request:
  * Method: DELETE
  * URL: `/api/likes`
  * Query parameter: `transactionId=1`
  * Body: None

# Search by keyword
## Get search results
Return all users responding to the keyword(s)
* Request:
  * Method: GET
  * URL: `/api/search`
  * Query Parameters:
    * keyword="food"
  * Body: None

* Return:
  * Body:
    ```
       {
          Users: [{...}, {...}],
          Comments: [{...}, {...}],
          Transactions: [{...}, {...}],
          Requests: [{...}, {...}]
       }
    ```