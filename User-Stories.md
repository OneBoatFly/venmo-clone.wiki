## Users (Partial CRUD)

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * [ ] I would like to be able to enter my email, first and last name, and preferred password on a clearly laid out form.
    * [ ] I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * [ ] I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * [ ] So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * [ ] I would like to be able to enter my email and password on a clearly laid out form.
    * [ ] I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * [ ] I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * [ ] I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * [ ] I can log out of my account and be redirected to the `/login` page.
      * So that I can easily log out to keep my information secure.

## Open Requests (Full CRUD)

### Get All Requests

* As a logged-in user, I want to see a list of all my open requests so that I can manage my outstanding payments or pending requests. 
* When I'm on the home page: 
  * [ ] I can click the ‘Open’ button that takes me to the `/open` page where I see two tabs, one for open requests I sent and one for outstanding payments. 
  * [ ] Open requests ordered by dates. 
  * [ ] Each request shows receiver/sender name, amount, time since the request in minute, hour, or days, request note.
  * [ ] Under each request, there's a button for cancellation/decline and edit.

### Create a Request

* As a logged-in user, I want to send requests for money to another user. 
* When I'm on the home page: 
  * [ ] I can click the ‘Pay or request’ button that takes me to the `/pay` page where I can enter an amount, a note, receiver for the request. 
  * [ ] I can click 'Request' to create the request and will be redirected back to the home page.

### Edit a Request

* As a logged-in user, I want to edit a request I sent.
* When I'm on the `/pay` page, I can click an 'Edit' button: 
  * [ ] The request will turn into a form where I can update the amount and note. 
  * [ ] Then I can click an “Update” on the form to submit the changes, and the `/pay` page will be updated with the new information.

### Delete a Request

* As a logged-in user, I want to cancel a request I made or decline a request from others so that I can signify if I still need the payment or refuse to make a payment. 
  * When I'm on the `/pay` page, I can click an 'Cancel' or 'Decline' button and the `/pay` page will be updated with the new information.

## Transactions (Partial CRUD)

### View Transactions

* As a logged in user, I want to be able to view my transactions ordered by time with most recent ones at the top. 
* When I'm on the home page: 
  * [ ] I can view my transactions. So that I can easily access each transaction.

### Create Transactions 

* As a logged in user, I want to be able to create a transaction. 
* When I'm on the home page: 
  * [ ] I can click the ‘Pay or request’ button that takes me to the `/pay` page where I can enter an amount, a note, receiver for the transaction. 
  * [ ] I can click 'Pay' to create the transaction and will be redirected back to the home page with the newly created transaction showing at the top.

## Comments (Full CRUD)

### Get Comments

* As a logged-in user, I want to see a list of all comments related to a transaction. 
* When I'm on the home page, I can click a dialog icon button and be directed to the `/story/transactionId` page: 
  * [ ] One this page, I'll see the receiver/sender name, amount, time since transaction in minute or hour or day, note, a heart icon showing the number of likes and a dialog icon showing the number of comments. 

### Create a Comment

* As a logged-in user, I want to make comments to my transactions.
* When I'm on the `/story/transactionId`, I'll also see a box with 'Write a comment...' placeholder indicating I can write a comment:
  * [ ] When I type in a comment, I'll see a 'X' to clear the comment
  * [ ] After I type in a comment, I can hit 'enter' on my keyboard to submit my comment.
  * [ ] After the comment is submitted, the new comment will popup at the bottom of the transaction with the dialog icon showing a new number of comments.

### Edit a Comment

* As a logged-in user, I want to edit comments I made.
* When I'm on the `/story/transactionId`, I'll also see an edit button next to each of my comments:
  * [ ] When I click on the edit button, the comment will turn into a form where I can update it. 
  * [ ] I can hit 'enter' on my keyboard to submit my comment.
  * [ ] After the comment is submitted, the edited comment will popup at the bottom of the transaction. 

### Delete a Comment

* As a logged-in user, I want to delete comments I made.
* When I'm on the `/story/transactionId`, I'll also see a delete button next to each of my comments:
  * [ ] When I click on the delete button, the comment will disappear.

## Likes (partial CRUD)

### Like a transaction

* As a logged-in user, I want to be able to like my transactions. 
  * When I'm on the home page, I can click a heart icon button and the number of like will go up.
  * When I'm on the `/story/transactionId`, I can click a heart icon button and the number of like will go up.

### Unlike a transaction

* As a logged-in user, I want to be able to cancel likes I made to my transactions. 
  * When I'm on the home page, I can click a heart icon button and the number of like will go down.
  * When I'm on the `/story/transactionId`, I can click a heart icon button and the number of like will go down.


## Friends (Full CRUD) BONUS

### See all friends

* As a logged-in user, I want to be able to see all my friends. 
* When I'm on the home page, I can click a 'friend' button and be directed to the `/friends` page showing a list of friends I have.
  * [ ] I can see a search bar allowing me to search users.
  * [ ] I can see a list of pending friend requests at the top of the page.
  * [ ] I can see a list of friends after the pending request list.
  
### Add a friend

* As a logged-in user, I want to be able to add a friend. 
* When I'm on the `/friends` page, I can search users by emais.
  * [ ] I can click on a user in the search result.
  * [ ] I can click an 'Add friend' button to send a friend request.
  * [ ] In the pending friend list, I can click an 'Accept' button to accept the friend request.

### Delete a friend

* As a logged-in user, I want to be able to unfriend a user. 
  * When I'm on the `/friends` page, I can click an 'Unfriend' button next to each friend.