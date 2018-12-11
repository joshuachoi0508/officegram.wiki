### HTML
* `GET /` - StaticPagesController#root
### API Endpoints
### **`users`**
* `GET /api/users` - returns all users information
* `GET /api/users/:id` - returns a user information
* `POST /api/users` - signs up a user
* `PATCH /api/users` - edits a user information
### **`session`**
* `POST /api/session` - signs in a user
* `DELETE /api/session` - logs off a user
### **`photos`**
* `GET /api/photos` - returns all photos on a user's feed (photos posted by the people current user is following in chronological order)
* `GET /api/users/:id/photos` - returns all photos on a user's profile
* `GET /api/photos/:id` - returns a photo information
* `POST /api/photos/:id` - posts a new photo
* `PATCH /api/photos/:id` - edits a photo
* `DELETE /api/photos/:id` - deletes a photo
### **`likes`**
* `POST /api/photos/:photo_id/likes` - likes a post
* `DELETE /api/photos/:photo_id/likes` - removes a like
### **`comments`**
* `POST /api/photos/:photo_id/comments` - creates a comment
* `DELETE /api/photos/:photo_id/comments` - removes a comment
### **`follow`**
* `POST /api/users/:user_id/follows` - follows a user
* `DELETE /api/users/:user_id/follows` - unfollows a user
