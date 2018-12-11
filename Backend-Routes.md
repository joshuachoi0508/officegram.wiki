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
* `GET /api/photos` - returns all photo informaion
* `GET /api/photos/:id` - returns a photo information
* `POST /api/photos/:id` - posts a new photo
* `PATCH /api/photos/:id` - edits a photo
* `DELETE /api/photos/:id` - deletes a photo
### **`likes`**
* `POST /api/photos/:photoId/likes` - likes a post
* `DELETE /api/photos/:photoId/likes` - removes a like
### **`comments`**
* `POST /api/photos/:photoId/comments` - creates a comment
* `DELETE /api/photos/:photoId/comments` - removes a comment
### **`follow`**
* `POST /api/users/:userId/follows` - follows a user
* `DELETE /api/users/:userId/follows` - unfollows a user
