# Routes 
## HTML 
  * GET /  StaticPagesController#root
## API Endpoints
### users
  * GET /api/users - Returns the user information
  * POST /api/users - signs up a user
### session 
  * POST /api/session - log in
  * DELETE /api/session - log out
### stories 
  * GET /api/stories - returns relevant stories 
  * GET /api/stories/:id - shows the story as well as the liked and followed status as well as comments.
  * POST /api/stories - creates a story 
  * PATCH /api/stories/:id - edits a story 
  * DELETE /api/stories/:id - removes a story 
## Frontend Routes
  * /login
  * /signup 
  * /@username - user profile - has a modal for followed authors
  * /new-story - create a story 
  * /me/stories/drafts - list of story drafts
  * /me/stories/public - list of current_user published stories also shows a list of published comments
  * /p/:storyId/edit - edit already published story
  * /stream/recommendation - Has a list of recommended articles from follows
  * /@username/has-recommended - List of liked articles