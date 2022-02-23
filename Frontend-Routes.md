## `/`
### For Unauthenticated Users:
This page displays a landing page. The nav bar at the top displays the site logo and prompts users to sign up or log in, as well as options to post a Scrap or search Scraps. If unauthenticated users attempt to post a Scrap, they will be redirected to the login page. The splash page explains the purpose of this website. Underneath, users may preview some of the most recent Scraps that have been posted. Clicking on each of these Scraps will route users to `/scraps/:scrapId` where they may view the post as an unauthenticated user.

### For Authenticated Users:
This page will render similarly to logged out users. However, clicking Post a Scrap will no longer redirect users to the login page. Additionally, underneath the gallery of recent Scraps, authenticated users will be presented with a small gallery of recent Scraps from other users they follow. If the session user does not follow any other user, a section indicating that they don't follow any users will be rendered.


## `/login`
### For Unauthenticated Users:
This page displays a login form. The page will also allow users to try out the site with a Demo user.

### For Authenticated Users:
Users will be redirected to the `/` page.


## `/signup`
### For Unauthenticated Users:
This page displays a sign up form, on which users may sign up for an account.

### For Authenticated Users:
Users will be redirected to the `/` page.


## `/scraps/:scrapId`
### For Unauthenticated Users:
This page displays information about the selected Scrap, including photo, link to the Scrap owner's user profile, like count, and user-provided information. If any comments are available, the comments section will be rendered. As an unauthenticated user, the user will be unable to like or leave comments on this page.

### For Authenticated Users:
This page will render similarly to logged out users. However, authenticated users are able to like Scraps, leave comments, and edit or delete any comments they may have left. If the session user is the Scrap owner, options for editing or deleting the Scrap will also be rendered.


## `/scraps/create`
### For Unauthenticated Users:
Users will be redirected to the `/login` page.

### For Authenticated Users:
This page displays a form with which users can submit new Scraps. The form, with error handling, allows users to upload a photo of their Scrap, select a title, yarn weight, any and all applicable colors, fiber content, yardage, household allergens, swap targets, and any additional details of the Scrap swap. Successfully submitting this form will redirect the user to that Scrap page.


## `/scraps/:scrapId/edit`
### For Unauthenticated Users:
Users will be redirected to the `/login` page.

### For Authenticated Users Who Do Not Own This Scrap:
Users will be redirected to the `/` page.

### For Authenticated Users Who Do Own This Scrap:
This page displays a form with which users can edit their existing Scraps. Input fields are pre-filled with previously submitted information. The same error handling as creating new Scraps apply. Successfully submitting this form will redirect the user to that Scrap page.


## `/scraps/:scrapId/delete`
### For Unauthenticated Users:
Users will be redirected to the `/login` page.

### For Authenticated Users Who Do Not Own This Scrap:
Users will be redirected to the `/` page.

### For Authenticated Users Who Do Own This Scrap:
The user will be presented with a confirmation page, display the to-be-deleted Scrap's title and primary photo. Users may either confirm deletion or cancel deletion. Successfully deletion will display a confirmation page, and a button that redirects the user to the `/` page.


## `/users/:userId`
### For Unauthenticated Users:
Users will be redirected to the `/login` page.

### For Authenticated Users Visiting Other Users' Pages:
This page will display the selected user's information, including their profile picture, username, user bio, and the number of that user's followers and followings (these are also links to each list, respectively). If the session user is not following this user, a button with the option to follow the selected user will appear. If the session user is following this user, a button with the option to unfollow the selected user will appear. If the selected user has posted Scraps, they will be displayed in a gallery. Otherwise, a message "This user has no Scraps!" will be displayed.

### For Authenticated Users Visiting Their Own Pages:
This page will render similarly to other authenticated users. However, instead of a button to follow or unfollow the user, the button displayed will allow users to edit their own profiles. Additionally, the user will be presented with a gallery of "Scraps that Slap" underneath the gallery of published Scraps. This is a gallery of all of the Scraps the user has liked.


## `/users/edit`
### For Unauthenticated Users:
Users will be redirected to the `/login` page.

### For Authenticated Users:
This page displays a form with which the user may edit their user profile. If applicable, the input fields will be pre-filled with existing information. Error handling ensures that the user cannot submit the form with an empty username.


## `/users/:userId/followers`
### For Unauthenticated Users:
Users will be redirected to the `/login` page.

### For Authenticated Users:
This page displays a list of users that follow the selected user. Each listed user links to that user profile. The page also displays a button for the session user to return to the selected user's profile.


## `/users/:userId/followings`
### For Unauthenticated Users:
Users will be redirected to the `/login` page.

### For Authenticated Users:
This page displays a list of users that the selected user follows. Each listed user links to that user profile. The page also displays a button for the session user to return to the selected user's profile.