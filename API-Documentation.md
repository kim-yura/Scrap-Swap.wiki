## API-Routes
This web app uses the following API routes to dynamically update the page with user-provided data.

## Users
* Authenticated users may view user profiles.
  * `GET /api/users/:userId/`
* Authenticated users may edit their own user profiles.
  * `PUT /api/users/`

## Follows
* Authenticated users may follow other users, or unfollow users they already follow.
  * `POST /api/users/follow/`
  * `DELETE /api/users/follow/`

## Scraps
* All users may view existing Scraps.
  * `GET /api/scraps/`
* Authenticated users may create a new Scrap, or edit / delete one of their own Scraps.
  * `POST /api/scraps/`
  * `PUT /api/scraps/`
  * `DELETE /api/scraps/`

## Images
* Authenticated users may upload images, either in Scrap posts or in their user profile.
  * `POST /api/images/`

## Comments
* Authenticated users may comment on existing Scraps, either by starting a new comment thread or by replying to an existing comment. Authenticated users may also edit / delete comments that they have previously made.
  * `GET /api/comments/`
  * `POST /api/comments/`
  * `PUT /api/comments/`
  * `DELETE /api/comments/`

## Likes
* Authenticated users may like a Scrap post with visible confirmation without causing a refresh/redirect. Authenticated users may also unlike Scrap posts that they have previously liked. Each Scrap post will also display the total number of likes received.
  * `GET /api/likes/`
  * `POST /api/likes/`
  * `DELETE /api/likes/`