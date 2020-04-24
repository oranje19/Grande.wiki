# Frontend Routes and Components

### Our components are organized as follows:
 * `Root` 
   * `App`
     * `NavBar`
     * (main component goes here)
     * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`            
   * `Welcome`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/stories`
   * `StoriesIndex`
     * `StoryIndexItem`
* `/users/:userId`
   * `UserProfile`
   * `UserStories`
   * `Followers`
   * `Following`
   * `ClappedStory`
   * `CommentedStory`
* `/stories/new`
   * `StoryForm`
* `/stories/:storyId`
   * `StoryShow`
* `/stories/:storyId/edit`
   * `StoryForm`
* `/stories/:storyId/comments/new`
   * `CommentForm`
* `/stories/:storyId/comments/:id`
   * `CommentShow`
* `/stories/:storyId/comments/:id/edit`
   * `CommentForm`
* `/categories`
   * `CategoryIndex`
* `/categories/:id`
   * `CategoryShow`