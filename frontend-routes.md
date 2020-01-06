Our components are organized as follows:

- `Root`
  * `App`
  * `NavBar`
  * (main component goes here)
  * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

- /
  * Home
- /login
  * SessionForm
- /signup
  * SessionForm
- /feed
  * PictureIndex
    ** PictureIndexItem
- /users/:userId
  * ProfileComponent
  * BoardComponent
    ** PictureIndex
    *** PictureIndexItem
  * FollowComponent
    ** CategoryIndex
- /pictures
  * PictureIndex
   ** PictureIndexItem
- /pictures/:pictureId
  * PictureShow
- /boards
  * BoardIndex
   ** BoardIndexItem
- /boards/:baordId/create
  * BoardForm
- /boards/:baordId/edit
  * BoardForm
- /follows
  * CategoryIndex
- /follows/:followId
  * CategoryShow 