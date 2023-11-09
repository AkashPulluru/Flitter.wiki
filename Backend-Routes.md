### Flittr Backend Routes (Flickr Clone)

## HTML
- GET `/` - StaticPagesController#FrontendIndex

## API Endpoints

### Users
- GET `/api/users` - Returns a list of all users
- POST `/api/users` - Create a new user
- GET `/api/users/:id` - Returns details of a specific user
- PATCH `/api/users/:id` - Updates a specific user
- DELETE `/api/users/:id` - Deletes a specific user

### Session
- POST `/api/session` - User log in
- DELETE `/api/session` - User log out

### Photos
- GET `/api/photos` - Returns a list of all photos
- POST `/api/photos` - Create a new photo
- GET `/api/photos/:id` - Returns details of a specific photo
- PATCH `/api/photos/:id` - Updates a specific photo
- DELETE `/api/photos/:id` - Deletes a specific photo

### Albums
- GET `/api/albums` - Returns a list of all albums
- POST `/api/albums` - Create a new album
- GET `/api/albums/:id` - Returns details of a specific album
- PATCH `/api/albums/:id` - Updates a specific album
- DELETE `/api/albums/:id` - Deletes a specific album

### Album Photos
- POST `/api/album_photos` - Create a new album-photo association
- DELETE `/api/album_photos/:id` - Deletes a specific album-photo association

### Tags
- GET `/api/tags` - Returns a list of all tags
- POST `/api/tags` - Create a new tag
- DELETE `/api/tags/:id` - Deletes a specific tag

### Photo Tags
- POST `/api/photo_tags` - Create a new photo-tag association
- DELETE `/api/photo_tags/:id` - Deletes a specific photo-tag association

### Comments
- GET `/api/comments` - Returns a list of all comments for a photo
- POST `/api/comments` - Create a new comment on a photo
- PATCH `/api/comments/:id` - Updates a specific comment
- DELETE `/api/comments/:id` - Deletes a specific comment

### Favorites
- POST `/api/favorites` - Favorite a photo
- DELETE `/api/favorites/:id` - Unfavorite a photo

### Followers
- POST `/api/followers` - Create a new follower-following association
- DELETE `/api/followers/:id` - Deletes a follower-following association
