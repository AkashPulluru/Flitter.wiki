## Sample State for Flittr (Flickr clone)

```json
{
  "entities": {
    "users": {
      "1": {
        "UserID": 1,
        "Username": "photographyenthusiast",
        "Email": "enthusiast@example.com",
        "PasswordHash": "hashed_password",
        "FullName": "Shutter Clicker",
        "JoinDate": "2023-01-01",
        "Bio": "Capturing moments, one click at a time.",
        "Website": "https://photographyenthusiast.com",
        "ProfilePicture": "https://examplecdn.com/users/1/profile.jpg"
      }
    },
    "photos": {
      "101": {
        "PhotoID": 101,
        "UserID": 1,
        "Title": "Sunset Bliss",
        "Description": "A serene sunset by the lake.",
        "UploadDate": "2023-02-15T18:25:43.511Z",
        "URL": "https://examplecdn.com/photos/101.jpg",
        "Visibility": "public"
      }
    },
    "albums": {
      "201": {
        "AlbumID": 201,
        "UserID": 1,
        "Title": "Nature's Wonders",
        "Description": "A collection of nature photography.",
        "CreationDate": "2023-03-10"
      }
    },
    "album_photos": {
      "301": {
        "AlbumID": 201,
        "PhotoID": 101
      }
    },
    "tags": {
      "401": {
        "TagID": 401,
        "TagName": "sunset"
      }
    },
    "photo_tags": {
      "501": {
        "PhotoID": 101,
        "TagID": 401
      }
    },
    "comments": {
      "601": {
        "CommentID": 601,
        "PhotoID": 101,
        "UserID": 1,
        "CommentText": "Thank you for the kind words!",
        "CommentDate": "2023-02-16T09:30:26.123Z"
      }
    },
    "favorites": {
      "701": {
        "FavoriteID": 701,
        "PhotoID": 101,
        "UserID": 1,
        "FavoriteDate": "2023-02-16T10:00:00.000Z"
      }
    },
    "followers": {
      "801": {
        "FollowerID": 801,
        "FollowingUserID": 1,
        "FollowerUserID": 2,
        "FollowDate": "2023-02-14T15:45:00.000Z"
      }
    }
  },
  "ui": {
    "loading": false,
    "modal": false
  },
  "errors": {
    "photoUpload": ["The photo file is too large"],
    "albumCreation": ["Album title cannot be blank"]
  },
  "session": {
    "currentUserId": 1
  }
}
