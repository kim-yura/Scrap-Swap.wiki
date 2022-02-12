# `/`
### For Logged Out Users:
This page displays a landing page. The nav bar at the top displays the site logo and prompts users to sign up, log in, or try out the site with a Demo profile. The splash page explains the purpose of this website. Underneath, users may preview some of the latest Scraps that have been posted. Clicking on each of these Scraps will route users to `/scraps/:scrapId` where they may view the post as a logged-out user. The sidebar of the `/` page displays user information, but as a logged-out user, this will be replaced with additional prompts to log in or sign up.

### For Logged In Users:
The page will render similarly to logged out users. However, the user information sidebar will be populated with a greeting message "Hello, `username`!", under which user-specific information will be displayed. Eventually this will include notifications and message alerts for logged-in users.
* `GET /`


# `/login`
### For Logged Out Users:
This page displays a log in form.
* `GET /login`
* `POST /login`

### For Logged In Users:
Users will be redirected to the `/` page.
* `GET /login`


# `/signup`
### For Logged Out Users:
This page displays a sign up form.
* `GET /signup`
* `POST /signup`

### For Logged In Users:
Users will be redirected to the `/` page.
* `GET /login`


# `/scraps`
### For Logged Out Users:
This page displays posted Scraps in reverse chronological order. Clicking on any of the scraps will redirect users to the `/scraps/:scrapId` route.
* `GET /scraps`

### For Logged In Users:
This page displays posted Scraps in reverse chronological order. Clicking on any of the scraps will redirect users to the `/scraps/:scrapId` route. Logged-in users will also have the option to create their own Scraps post, which will redirect them to the `/scraps/create` route.
* `GET /scraps`


# `/scraps/create`
### For Logged Out Users:
Users will be redirected to the `/login` page.
* `GET /scraps/create`

### For Logged In Users:
This page displays a form with which users can post their own Scraps. Posting the Scraps will redirect them to that Scraps page at route `/scraps/:scrapId`.
* `GET /scraps/create`
* `POST /scraps`


# `/scraps/:scrapId`
### For Logged Out Users:
This page displays the posted Scrap.
* `GET /scraps/:scrapId`

### For Logged In Users:
This page displays the posted Scrap. Additionally, if the session user owns this Scrap post, they will be given the options to edit or delete the Scrap, which will route them to `/scraps/:scrapId/edit` and `/scraps/:scrapId/delete`, respectively.
* `GET /scraps/:scrapId`


# `/scraps/:scrapId/edit`
### For Logged In Users Who Own This Scrap:
This page displays a form with which users can edit their Scrap post. Upon successful edit, the user will be redirected to that Scrap post at `/scraps/:scrapId`.
* `GET /scraps/:scrapId/edit`
* `POST /scraps/:scrapId/edit`


# `/scraps/:scrapId/delete`
### For Logged In Users Who Own This Scrap:
This page displays a confirmation form for the deletion process. Upon successful deletion, the user will be redirected to their user profile page.
* `GET /scraps/:scrapId/delete`
* `POST /scraps/:scrapId/delete`


# `/users/:userId`
### For Logged Out Users
This page displays the user profile for user `userId`. Scraps posted by this user will be available to browse. Many of the functionalities, such as following, messaging, will be unavailable to logged out users.
* `GET /users/:userId`

### For Logged In Users
This page displays the user profile for user `userId`. Scraps posted by this user will be available to browse. The session user may follow or message this user.
* `GET /users/:userId`

### For Logged In Users Visiting Their Own Profile Page
This page displays the user's profile page. Scraps posted by this user will be available to browse. In addition to the aforementioned functionalities, the user may check notifications, messages, edit or delete any of their posted Scraps and comments.
* `GET /users/:userId`


# `/users/:userId/followers`
This page displays the followers of the user `userId`. Both logged out and logged in users will see the followers. For logged in users, they will also be able to follow the user `userId` using a `follow` button on the page.
* `GET /users/:userId/followers`


# `/users/:userId/following`
This page displays other users that user `userId` follow. Both logged out and logged in users will see the followers. For logged in users who are visiting their own following page, they will be able to unfollow other users using a `unfollow` button next to each of these users.
* `GET /users/:userId/following`