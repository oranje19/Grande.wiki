# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### **`users`**
* `POST /api/users` - sign up
* `GET /api/users` - return the user information of displayed stories and for the search feature
* `GET /api/users/:id` - return to the user page

### **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **`stories`**
* `GET /api/stories` - show stories
* `GET /api/stories/:id` - show a story
* `POST /api/stories` - create a story
* `PATCH /api/stories/:id` - edit a story
* `DELETE /api/stories/:id` - remove a story

### **`comments`**
* `POST /api/stories/:story_id/comments` - create a comment
* `PATCH /api/stories/:story_id/comments/:id` - edit a comment
* `DELETE /api/stories/:story_id/comments/:id` - remove a comment

### **`follows`**
* `POST /api/users/:user_id/follows` - follow a user
* `DELETE /api/users/:user_id/follows` - unfollow a user

### **`claps`**
* `POST /api/stories/:story_id/claps` - clap a story
* `DELETE /api/stories/:story_id/claps` - unclap a story

### **`categories`**
* `GET /api/categories/:id` - show a category with the stories
* `GET /api/categories` - show all categories