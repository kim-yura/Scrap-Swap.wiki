## API-Routes
This web app uses the following API routes to dynamically update the page with user-provided data.

## Scraps
* All users may view existing Scraps either as a collection or as a single Scrap.
  * `GET /api/scraps`
  * `GET /api/scraps/:scrapId`
* Logged in users may create a new Scrap, or edit/delete one of their own Scraps.
  * `POST /api/scraps/`
  * `PUT /api/scraps/:scrapId`
  * `DELETE /api/scraps/:scrapId`

## Comments
* Logged in users may create a new comment on an existing Scrap, or edit/delete one of their own comments.
  * `POST /api/comments/:commentId`
  * `PUT /api/comments/:commentId`
  * `DELETE /api/comments/:commentId`

## Likes
* Logged in users may like a Scrap post or comment with visible confirmation without causing a refresh/redirect.
  * `POST /api/stories/:storyId/likes`
  * `POST /api/comments/:commentId/likes`

## Follows
* Logged in users may Follow or un-Follow another user with visible confirmation without causing a refresh/redirect.
  * `POST /api/users/:userId/follows`
  * `DELETE /api/users/:userId/follows/:followId`