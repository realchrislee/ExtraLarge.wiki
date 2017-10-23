# React Component Hierarchy
## Functional Component Hierarchy
  * Root
    * App
      * NavBar
      * LandingPage
      * Footer
## NavBar
  * NavBar
    * Components:
      * SessionButtonsContainer + Session Buttons
        * State: session
## Stories 
  * StoriesIndexContainer + StoriesIndex
    * Route: /#/me/stories
    * State: stories, users
    * Components: 
      * StoriesIndexItem
        * State: stories[:id], users[:id], ui
  * StoryShowContainer + StoryShow + CommentFormContainer + CommentForm + CommentIndex
    * Route: /#/stories/:storyId
    * State: stories[:id], users[:id], comments[:id], ui
    * Components: 
      * CommentIndexItem
  * StoryFormContainer + StoryForm
    * Route: /#/stories/new
    * State: errors.storyForm
## Session 
  * SessionFormContainer + SessionForm
    * Route: /#/login and /#/signup
    * State: errors.login