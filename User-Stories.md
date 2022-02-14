# User Stories

## User Story 1: Login

As an **unauthorized user**, I want to **be able to login to the website via a form**, so that I can **access my private information**.

* User will login via email and password.
* User will login via `/login` route.
* User will be redirected to the `/` homepage.
* If the user doesn't exist yet, display the message `Invalid Login`.
* If the user enters the wrong password, display the message `Invalid Login`.

### Acceptance criteria

1. **Given** that I'm a logged-out user...
  * **When** I'm on the `/login` route
    * **Then** there will be a login form with an email and password field and a "Login" button to submit the form.

  * **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
    * **Then** at the top of the form, I will see a red message `Invalid Login: Please try again.`

  * **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
    * **Then** at the top of the form, I will see a red message `Invalid Login: Please try again.`

  * **When** I try to fill out the form with a valid email and password and press Enter or press the "Login" button
    * **Then** I will be redirected to the homepage at the `/` route.

2. **Given** that I am a logged-in user
  * **When** I refresh the homepage at the `/` route
    * **Then** I will still be logged in.

***

## User Story 2: Logout

As an **authorized user**, I want to **be able to logout of the website via a button**, so that I can **close my session**.

* User will logout via `/logout` button.
* User will be redirected to the `/` homepage.

### Acceptance criteria

1. **Given** that I'm a logged-in user...

* **When** I am on the website,
  * **Then** there will be a button to logout in the navbar.

* **When** I click the `logout` button,
  * **Then** I will be logged out, my session will be terminated, and I will be redirected to the `/` homepage.

***

## User Story 3: Sign Up

As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access this awesome website**.

* User will register via `/signup` route.
* User will be redirected to the `/` homepage with a personalized feed.
* Users will signup using an email, username, and password.
* If the password does not match password requirements, display the message `Invalid password`.
* If the password does not match the confirm password, display the message `Passwords do not match`.
* If the email provided exists in the database, display the message `This email address is unavailable`.
* If the username provided exists in the database, display the message `Username is unavailable`.

### Acceptance criteria

1. **Given** that I'm a logged-out user without an existing account...
  * **When** I'm on the `/signup` route
    * **Then** there will be a signup form with an email, password, and confirm password field and a "Sign Up" button to submit the form.

  * **When** I try to fill out the form with a password that does not match password requirements and press Enter or press the "Sign Up" button
    * **Then** at the top of the form, I will see a red message `Invalid password`.

  * **When** I try to fill out the form with a password and a confirm password that do not match, and press Enter or press the "Sign Up" button
    * **Then** at the top of the form, I will see a red message `Passwords must match!`.

  * **When** I try to fill out the form with an email address that already exists in the database and press Enter or press the "Sign Up" button
    * **Then** at the top of the form, I will see a red message `Existing account found with provided email address`.

  * **When** I try to fill out the form with an invalid email address and press Enter or press the "Sign Up" button
    * **Then** at the top of the form, I will see a red message `Invalid email address`.

  * **When** I try to fill out the form with a username that already exists in the database and press Enter or press the "Sign Up" button
    * **Then** at the top of the form, I will see a red message `Username is unavailable`.

  * **When** I have an empty field and press Enter or press the "Sign Up" button
    * **Then** at the top of the form, I will see a red message `Please provide valid email address, username, and password`.

***

## User Story 4: Home Page for Users Not Signed In

As a **signed out user**, I want to **be able to access the home page of ScrapSwap**, so that I can **see a generic feed of recently uploaded Scraps**.

* User accesses the feed via the `/` route.
* User will see 10 most recently uploaded Scraps.
* User will be able to use the search bar to browse through specific search queries of Scraps.

### Acceptance criteria

1. **Given** that I'm a signed out user...
  * **When** I'm on the `/` route
    * **Then** I will see a generic feed of recently uploaded Scraps, a navbar with options to post and sign in/sign up, and a search bar to filter Scraps by search queries.

  * **When** I submit a search form,
    * **Then** I will be redirect to a page displaying Scraps filtered by that query, or an advanced search/filter page.

  * **When** I click on the Post button on the navbar,
    * **Then** I will be redirected to a Sign In/Sign Up page.

  * **When** I click on the Sign In button on the navbar,
    * **Then** I will be redirected to the `/login` route.

  * **When** I click on the Sign Up button on the navbar,
    * **Then** I will be redirected to the `/signup` route.

  * **When** I click on any Scrap,
    * **Then** I will be redirected to a page containing the contents and details of that Scrap post.

***

## User Story 5: Home Page for Users Signed In

As a **signed in user**, I want to **be able to access the home page of ScrapSwap**, so that I can **see a personalized feed of Scraps posted by other accounts that I follow**.

* User accesses the feed via the `/` route.
* User will see 10 most recently uploaded Scraps posted by accounts that they follow.
* User will be able to use the search bar to browse through specific search queries of Scraps.

### Acceptance criteria

1. **Given** that I'm a signed in user...
  * **When** I'm on the `/` route
    * **Then** I will see a feed containing Scraps posted by other accounts that I follow, a navbar with options to post, sign out, or go into account settings, and a search bar to browse through specific search queries of Scraps.

  * **When** I submit a search form,
    * **Then** I will be redirect to a page displaying Scraps filtered by that query, or an advanced search/filter page.

  * **When** I click on the Post button on the navbar,
    * **Then** I will be redirected to the `/scraps/create` route.

  * **When** I click on the Sign Out button on the navbar,
    * **Then** I will be signed out and redirected to the `/` route.

  * **When** I click on the account settings button on the navbar,
    * **Then** I will be redirected to the `/users/:id` route with various user options.

  * **When** I click on any Scrap,
    * **Then** I will be redirected to a page containing the contents and details of that Scrap post.

***

## User Story 6: Scraps for Signed In Users

As an **authorized user**, I want to **be able to create new Scraps, edit my published Scraps, and delete my Scraps**.

* User will create new Scraps via `/scraps/create` route.
* User will be able to view published Scraps via `/scraps/:scrapId` route.
* User will be able to edit published Scraps via `/scraps/:scrapId/edit` route.
* User will be able to delete published Scraps via `/scraps/:scrapId/delete` route.

### Acceptance criteria

1. **Given** that I'm a logged-in user...
* **When** I'm on the `/users/:userId` route,
  * **Then** there will be a list of Scraps that I have published, with an `edit` and `delete` button for each Scraps, and a `create` button to create a new Scraps.

* **When** I click the `create` button to create a new Scrap,
  * **Then** I will be redirected to the `/scraps/create` route, where I can fill out a form to create a new Scraps.

* **When** I click the `edit` button for a Scrap,
  * **Then** I will be redirected to the `/scraps/:scrapId/edit` route.

* **When** I click the `delete` button for a Scrap,
  * **Then** the selected Scrap will be deleted, and the contents of the `/users/:userId` route will refresh.

* **When** I'm on the `/scraps/:scrapId/delete` route **and** I am not the owner of this Scrap,
  * **Then** at the top of the page, I will see a red message `You do not have permission to delete this Scrap`, and a button that will redirect the user to the `/` route.

* **When** I'm on the `/scraps/create` route,
  * **Then** I will see a form that will intake information related to the Scrap I am creating.

* **When** I try to submit the `create` form with a missing title,
  * **Then** at the top of the form, I will see a red message `Please provide a valid title`.

* **When** I try to submit the `create` form with missing content,
  * **Then** at the top of the form, I will see a red message relevant to the type of missing content.

* **When** I successfully submit the `create` form with the requisite data,
  * **Then** I will be redirected to the `/scraps/:scrapId` route showing the successfully created Scrap.

* **When** I'm on the `/scraps/:scrapId/edit` route **and** I am the owner of this Scrap,
  * **Then** I will see a form that is prefilled with information from the Scrap. This will include the `title` and the `content`, as well as a `submit` button that I can click to submit the edits.

* **When** I'm on the `/scraps/:scrapId/edit` route **and** I am not the owner of this Scrap,
  * **Then** at the top of the page, I will see a red message `You do not have permission to delete this Scrap`, and a button that will redirect the user to the `/` route.

* **When** I delete the `title` and try to submit the `edit` form with a missing title,
  * **Then** at the top of the form, I will see a red message `Please provide a valid title`.

* **When** I delete the `content` and try to submit the `edit` form with missing content,
  * **Then** at the top of the form, I will see a red message relevant to the type of missing content.


* **When** I successfully submit the `edit` form with the requisite data,
  * **Then** I will be redirected to the `/scraps/:scrapId` route showing the successfully edited Scrap.

***

## User Story 7: Scraps for Signed Out Users

As an **unauthorized user**, I should **be unable to create new Scraps, edit any published Scraps, or delete any published Scraps**. However, I will still be able to view uploaded Scraps.

* Unauthorized users will not have permissions to create, edit, or delete Scraps.
* Unauthorized users will be able to read existing Scraps.

### Acceptance criteria

1. **Given** that I'm a logged-out user...

* **When** I'm on the `/users/:userId`, `/scraps/create`, `/scraps/:scrapId/edit` or `/scraps/:scrapId/delete` routes,
  * **Then** I will be redirected to the `/login` route.

***

## User Story 8: Comments for Signed In Users

As an **authorized user**, I should **be able to leave a comment on any published Scrap, or edit/delete any comments that I have made on any published Scrap**, so that I can **interact with other users' content**.

### Acceptance criteria

1. **Given** that I'm a signed in user...
* **When** I'm on a `/scraps/:scrapId` route,
  * **Then** there will be a list of comments made under that specific Scrap.
  * **Then** there will be an option to add more comments without causing a refresh/redirect.

* **When** I'm on a `/scraps/:scrapId` route and there are comments that I have previously made,
  * **Then** there will be an option to edit any of my existing comments without causing a refresh/redirect.
  * **Then** there will be an option to delete any of my existing comments without causing a refresh/redirect.

***

## User Story 9: Comments for Signed Out Users

As an **unauthorized user**, I should **be unable to create new comments, edit any existing comments, or delete any existing comments**. However, I will still be able to view uploaded comments.

* Unauthorized users will not have permissions to create, edit, or delete comments.

### Acceptance criteria

1. **Given** that I'm a logged-out user...

* **When** I'm on the `/scraps/:scrapId` route,
  * **Then** there will be a list of visible comments made under that specific Scrap.

*** 

## User Story 10: Likes for Signed In Users

As an **authorized user**, I should **be able to like an existing Scrap or existing comment**, so that I can **interact with other users' content**.

### Acceptance criteria

1. **Given** that I'm a signed in user...
* **When** I'm on a `/scraps/:scrapId` route,
  * **Then** there will be a button to `like` that Scrap as well as a like count.
  * **Then** there will be a list of comments made under that specific Scrap, each with a button to `like` that comment and a like count.

* **When** I click on the `like` button for the Scrap,
  * **Then** there will be visual confirmation of the like being processed without causing a refresh/redirect.

* **When** I click on the `like` button for a comment,
  * **Then** there will be visual confirmation of the like being processed without causing a refresh/redirect.

* **When** I click on the `like` button for a Scrap that I have already liked,
  * **Then** there will be visual confirmation of the like being withdrawn without causing a refresh/redirect.

* **When** I click on the `like` button for a comment that I have already liked
  * **Then** there will be visual confirmation of the like being withdrawn without causing a refresh/redirect.

***

## User Story 11: Likes for Signed Out Users

As an **unauthorized user**, I should **be unable to like an existing Scrap or existing comment**. Instead, I should **be redirected to the `login` route**.

* Unauthorized users will not have permissions to like an existing Scrap/comment, or unlike an existing Scrap/comment.

### Acceptance criteria

1. **Given** that I'm a logged-out user...

* **When** I'm on a `/scraps/:scrapId` route,
  * **Then** there will be a button to `like` that Scrap as well as a like count.
  * **Then** there will be a list of comments made under that specific Scrap, each with a button to `like` that comment and a like count.

* **When** I click on the `like` button for the Scrap or any of its comments,
  * **Then** I will be redirected to the `login` route.

***

## User Story 12: Follows for Signed In Users

As an **authorized user**, I should **be able to follow other users or unfollow followed users**, so that I can **see their Scraps in my feed**.

### Acceptance criteria

1. **Given** that I'm a signed in user...

* **When** I'm on a `/scraps/:scrapId` route,
  * **Then** there will be a button to `follow` the creator of the Scrap,
  * **Then** there will be links to navigate to the `/users/:userId` of the creator of the Scrap, and those of any comments belonging to that Scrap.

* **When** I click on the `follow` button for the creator of the Scrap,
  * **Then** there will be visual confirmation of the follow being processed without causing a refresh/redirect.

* **When** I click on the `follow` button for a creator that I already follow,
  * **Then** there will be visual confirmation of the unfollow being processed without causing a refresh/redirect.

* **When** I'm on a `/users/:userId` route,
  * **Then** there will be a button to `follow` that user.

* **When** I click on the `follow` button for a user whose page I am on,
  * **Then** there will be visual confirmation of the follow being processed without causing a refresh/redirect.

* **When** I click on the `follow` button for a user that I already follow whose page I am on,
  * **Then** there will be visual confirmation of the unfollow being processed without causing a refresh/redirect.

* **When** I am on my own `/users/:userId` page,
  * **Then** there will be a list of other users that I currently follow.

* **When** I click on the `follow` button for any of the users that I currently follow while on my own `/users/:userId` page,
  * **Then** there will be visual confirmation of the unfollow being processed without causing a refresh/redirect.
