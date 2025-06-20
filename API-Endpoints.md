
# API Documentation for Movie Review and Social Site Features

---

## User Accounts

### Sign Up
- **URI:** POST /api/users/signup
- **Description:** Create a new user account.
- **Request Body:**
  ```json
  {
    "username": "string",
    "email": "string",
    "password": "string"
  }
  ```
- **Response Body:**
  ```json
  {
    "id": 1,
    "username": "string",
    "email": "string",
    "profile_pic_url": "string or null",
    "is_private": false
  }
  ```

### Log In
- **URI:** POST /api/users/login
- **Description:** Authenticate user and return a session token.
- **Request Body:**
  ```json
  {
    "email": "string",
    "password": "string"
  }
  ```
- **Response Body:**
  ```json
  {
    "token": "jwt-token-string",
    "user": {
      "id": 1,
      "username": "string",
      "email": "string"
    }
  }
  ```

### Log Out
- **URI:** POST /api/users/logout
- **Description:** Invalidate the user session/token.
- **Request Body:** None
- **Response Body:**
  ```json
  {
    "message": "Successfully logged out."
  }
  ```

### Edit Profile
- **URI:** PUT /api/users/{userId}
- **Description:** Update user profile details.
- **Request Body:**
  ```json
  {
    "username": "string (optional)",
    "profile_pic_url": "string (optional)",
    "is_private": "boolean (optional)"
  }
  ```
- **Response Body:**
  ```json
  {
    "id": 1,
    "username": "string",
    "email": "string",
    "profile_pic_url": "string or null",
    "is_private": false
  }
  ```

### Delete Account
- **URI:** DELETE /api/users/{userId}
- **Description:** Delete the user account.
- **Request Body:** None
- **Response Body:**
  ```json
  {
    "message": "User deleted successfully."
  }
  ```

---

## Films

### Get Film Details
- **URI:** GET /api/films/{api_id}
- **Description:** Fetch film details from TMDb using the film's API ID.
- **Request Body:** None
- **Response Body:** (Example from TMDb)
  ```json
  {
    "id": "string",
    "title": "string",
    "overview": "string",
    "release_date": "YYYY-MM-DD",
    "genres": ["string"],
    "poster_path": "string",
    "vote_average": "number"
  }
  ```

### Add Film to Watchlist ("Want to Watch")
- **URI:** POST /api/users/{userId}/films-to-watch
- **Description:** Add a film to the user's watchlist.
- **Request Body:**
  ```json
  {
    "film_api_id": "string"
  }
  ```
- **Response Body:**
  ```json
  {
    "id": 1,
    "film_api_id": "string",
    "user_id": 1,
    "createdAt": "timestamp"
  }
  ```

### Remove Film from Watchlist
- **URI:** DELETE /api/users/{userId}/films-to-watch/{film_api_id}
- **Description:** Remove a film from the user's watchlist.
- **Request Body:** None
- **Response Body:**
  ```json
  {
    "message": "Film removed from watchlist."
  }
  ```

---

## Shows

### Get Show Details
- **URI:** GET /api/shows/{api_id}
- **Description:** Fetch show details from TMDb using the show's API ID.
- **Request Body:** None
- **Response Body:** (Example from TMDb)
  ```json
  {
    "id": "string",
    "name": "string",
    "overview": "string",
    "first_air_date": "YYYY-MM-DD",
    "genres": ["string"],
    "poster_path": "string",
    "vote_average": "number"
  }
  ```

### Add Show to Watchlist ("Want to Watch")
- **URI:** POST /api/users/{userId}/shows-to-watch
- **Description:** Add a show to the user's watchlist.
- **Request Body:**
  ```json
  {
    "show_api_id": "string"
  }
  ```
- **Response Body:**
  ```json
  {
    "id": 1,
    "show_api_id": "string",
    "user_id": 1,
    "createdAt": "timestamp"
  }
  ```

### Remove Show from Watchlist
- **URI:** DELETE /api/users/{userId}/shows-to-watch/{show_api_id}
- **Description:** Remove a show from the user's watchlist.
- **Request Body:** None
- **Response Body:**
  ```json
  {
    "message": "Show removed from watchlist."
  }
  ```

---

## Lists

### Create a List
- **URI:** POST /api/users/{userId}/lists
- **Description:** Create a new custom list.
- **Request Body:**
  ```json
  {
    "name": "string",
    "description": "string (optional)",
    "is_private": "boolean"
  }
  ```
- **Response Body:**
  ```json
  {
    "id": 1,
    "name": "string",
    "description": "string",
    "is_private": false,
    "user_id": 1
  }
  ```

### Add Film or Show to List
- **URI:** POST /api/lists/{listId}/items
- **Description:** Add a film or show to a list.
- **Request Body:**
  ```json
  {
    "type": "film" | "show",
    "api_id": "string"
  }
  ```
- **Response Body:**
  ```json
  {
    "id": 1,
    "list_id": 1,
    "item_type": "film",
    "api_id": "string"
  }
  ```

### Remove Item from List
- **URI:** DELETE /api/lists/{listId}/items/{itemId}
- **Description:** Remove a film or show from a list.
- **Request Body:** None
- **Response Body:**
  ```json
  {
    "message": "Item removed from list."
  }
  ```

---

## Reviews

### Write a Review
- **URI:** POST /api/reviews
- **Description:** Submit a review for a film or show.
- **Request Body:**
  ```json
  {
    "user_id": 1,
    "film_api_id": "string (optional)",
    "show_api_id": "string (optional)",
    "review_text": "string",
    "rating": 4.5
  }
  ```
- **Response Body:**
  ```json
  {
    "id": 1,
    "review_text": "string",
    "rating": 4.5,
    "user_id": 1,
    "film_api_id": "string or null",
    "show_api_id": "string or null"
  }
  ```

### Get Reviews for Film or Show
- **URI:** GET /api/reviews?film_api_id=string
- **Description:** Get all reviews for a film or show.
- **Request Body:** None
- **Response Body:**
  ```json
  [
    {
      "id": 1,
      "review_text": "string",
      "rating": 4.5,
      "user": {
        "id": 1,
        "username": "string"
      }
    }
  ]
  ```

---

## Ratings

Ratings are part of reviews, so no separate endpoints needed.

---

## Favorites

### Add Favorite
- **URI:** POST /api/users/{userId}/favorites
- **Description:** Mark a film or show as favorite.
- **Request Body:**
  ```json
  {
    "type": "film" | "show",
    "api_id": "string"
  }
  ```
- **Response Body:**
  ```json
  {
    "id": 1,
    "user_id": 1,
    "type": "film",
    "api_id": "string"
  }
  ```

### Remove Favorite
- **URI:** DELETE /api/users/{userId}/favorites/{favoriteId}
- **Description:** Remove a favorite.
- **Request Body:** None
- **Response Body:**
  ```json
  {
    "message": "Favorite removed."
  }
  ```

---

## Follows

### Follow a User
- **URI:** POST /api/users/{userId}/follow/{targetUserId}
- **Description:** Follow another user.
- **Request Body:** None
- **Response Body:**
  ```json
  {
    "message": "Followed user successfully."
  }
  ```

### Unfollow a User
- **URI:** DELETE /api/users/{userId}/follow/{targetUserId}
- **Description:** Unfollow a user.
- **Request Body:** None
- **Response Body:**
  ```json
  {
    "message": "Unfollowed user successfully."
  }
  ```

---

## Direct Messages

### Send a Direct Message
- **URI:** POST /api/direct-messages
- **Description:** Send a private message to another user.
- **Request Body:**
  ```json
  {
    "sender_id": 1,
    "recipient_id": 2,
    "message": "string"
  }
  ```
- **Response Body:**
  ```json
  {
    "id": 1,
    "sender_id": 1,
    "recipient_id": 2,
    "message": "string",
    "createdAt": "timestamp"
  }
  ```

### Get Conversation with a User
- **URI:** GET /api/direct-messages/conversation?user1=1&user2=2
- **Description:** Retrieve all messages between two users.
- **Request Body:** None
- **Response Body:**
  ```json
  [
    {
      "id": 1,
      "sender_id": 1,
      "recipient_id": 2,
      "message": "string",
      "createdAt": "timestamp"
    }
  ]
  ```

