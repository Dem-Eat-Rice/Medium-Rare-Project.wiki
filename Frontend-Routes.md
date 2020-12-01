# /login
### Log In Page
* API Routes Used
    * POST /api/session


# /sign-up
### Sign Up Page
* API Routes Used
    * POST /api/users


# /stories
### All Stories Page, authentication required to access
Navigation bar, list of stories, create story form, edit story form, like/unlike button, comment form, delete comment button
* API Routes Used
    * GET /api/stories
    * POST /api/stories/create
    * DELETE /api/stories/:id/delete
    * PUT /api/stories/:id/update
    * PUT /api/stories/:id/likes
    * DELETE /api/stories/:id/likes
   


# /searchPage
### Searches users, tags, stories
Search bar, and a search button. User will be able to select what type of search they're wanting to conduct (user, tags, stories)
* API Routes Used
    * GET /api/stories
    * GET /api/users
    * GET /api/tags

# /profile
Users first name, users last name, favorite tags, bio section, edit profile button, and a delete profile button
* API Routes Used
    * GET /api/users/:id
    * PUT /api/users/:id
    * DELETE /api/users/:id
    * DELETE /api/session