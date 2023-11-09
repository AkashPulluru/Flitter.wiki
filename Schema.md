# Flittr Schema (Flickr Clone)

## Users Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| UserID          | INT       | PRIMARY KEY |
| Username        | VARCHAR   | UNIQUE, NOT NULL          |
| Email           | VARCHAR   | UNIQUE, NOT NULL          |
| PasswordHash    | VARCHAR   | NOT NULL                  |
| FullName        | VARCHAR   |                           |
| JoinDate        | DATE      | NOT NULL                  |
| Bio             | TEXT      |                           |
| Website         | VARCHAR   |                           |
| ProfilePicture  | VARCHAR   |                           |

## Photos Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| PhotoID         | INT       | PRIMARY KEY |
| UserID          | INT       | FOREIGN KEY, NOT NULL     |
| Title           | VARCHAR   | NOT NULL                  |
| Description     | TEXT      |                           |
| UploadDate      | DATETIME  | NOT NULL                  |
| URL             | VARCHAR   | NOT NULL                  |
| Visibility      | ENUM      | NOT NULL                  |

## Albums Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| AlbumID         | INT       | PRIMARY KEY |
| UserID          | INT       | FOREIGN KEY, NOT NULL     |
| Title           | VARCHAR   | NOT NULL                  |
| Description     | TEXT      |                           |
| CreationDate    | DATE      | NOT NULL                  |

## Album_Photos Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| AlbumID         | INT       | FOREIGN KEY, NOT NULL     |
| PhotoID         | INT       | FOREIGN KEY, NOT NULL     |

## Tags Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| TagID           | INT       | PRIMARY KEY |
| TagName         | VARCHAR   | UNIQUE, NOT NULL          |

## Photo_Tags Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| PhotoID         | INT       | FOREIGN KEY, NOT NULL     |
| TagID           | INT       | FOREIGN KEY, NOT NULL     |

## Comments Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| CommentID       | INT       | PRIMARY KEY |
| PhotoID         | INT       | FOREIGN KEY, NOT NULL     |
| UserID          | INT       | FOREIGN KEY, NOT NULL     |
| CommentText     | TEXT      | NOT NULL                  |
| CommentDate     | DATETIME  | NOT NULL                  |

## Favorites Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| FavoriteID      | INT       | PRIMARY KEY |
| PhotoID         | INT       | FOREIGN KEY, NOT NULL     |
| UserID          | INT       | FOREIGN KEY, NOT NULL     |
| FavoriteDate    | DATETIME  | NOT NULL                  |

## Followers Table
| Column Name       | Data Type | Constraints               |
|-------------------|-----------|---------------------------|
| FollowerID        | INT       | PRIMARY KEY |
| FollowingUserID   | INT       | FOREIGN KEY, NOT NULL     |
| FollowerUserID    | INT       | FOREIGN KEY, NOT NULL     |
| FollowDate        | DATETIME  | NOT NULL                  |
