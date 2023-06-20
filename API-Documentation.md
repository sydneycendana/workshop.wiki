#  User Authentication and Authorization
### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: Endpoints that require authentication

 *  Error Response: Require authentication

    * Status Code: 401
    * Headers:
      * Content-Type: application/json
    * Body:

    ```json
    {
    "message": "Authentication required",
    "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

* Request: Endpoints that require proper authorization

* Error Response: Require proper authorization

  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "message": "Forbidden",
    "statusCode": 403
    }
    ```

##  User Endpoints
###  Sign Up a User

Creates a new user, logs them in as the current user, and returns the current user's information.

* Require Authentication: No
* Require Authorization: No

* Request

  * Method: POST
  * URL: /api/auth/signup
  * Headers:
     * Content-Type: application/json
  * Body:

    ```json
    {
    "firstName": "John",
    "lastName": "Smith",
    "email": "john.smith@gmail.com",
    "password": "password"
    }
    ```
* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "id": 1,
  "firstName": "John",
  "lastName": "Smith",
  "email": "john.smith@gmail.com",
  "created_at": "2023-06-15T12:34:56Z",
}
```

* Error Response: User already exists with the specified email

  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "message": "User already exists",
    "statusCode": 403,
    "errors": {
        "email": "User with that email already exists"
    }
    }
    ```

* Error Response: Body validation errors

  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "errors": {
        "firstName": "First Name is required",
        "lastName": "Last Name is required",
        "email": "Invalid email address"
    }
    }
    ```

###  Log In a User

Authenticate and log in a user.

* Require Authentication: No
* Require Authorization: No

* Request

  * Method: POST
  * URL: /api/login
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
    "email": "john.smith@gmail.com",
    "password": "secret password"
    }
    ```

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "assigned_tasks": [
        1
    ],
    "comments": [
        2
    ],
    "created_at": "05/31/2023",
    "email": "marnie@aa.io",
    "firstName": "Marnie",
    "id": 2,
    "lastName": "Johnson",
    "owned_projects": [
        2
    ],
    "owned_tasks": [
        2
    ],
    "owned_teams": [
        2
    ],
    "user_teams": []
    }
    ```

* Error Response: Invalid credentials

  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "errors": [
        "password : Invalid credentials."
    ]
    }
    ```

* Error response: Body validation errors

  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "errors": [
        "email : Email is required.",
        "password : Password is required."
    ]
    }
    ```

#  Google Places API
## Autocomplete
### Search for a place

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: GET
  * URL: /api/autocomplete/

* Successful Response:

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "predictions":
    [
      {
        "description": "Paris, France",
        "matched_substrings": [{ "length": 5, "offset": 0 }],
        "place_id": "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",
        "reference": "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",
        "structured_formatting":
          {
            "main_text": "Paris",
            "main_text_matched_substrings": [{ "length": 5, "offset": 0 }],
            "secondary_text": "France",
          },
        "terms":
          [
            { "offset": 0, "value": "Paris" },
            { "offset": 7, "value": "France" },
          ],
        "types": ["locality", "political", "geocode"],
      },
      {
        "description": "Paris, TX, USA",
        "matched_substrings": [{ "length": 5, "offset": 0 }],
        "place_id": "ChIJmysnFgZYSoYRSfPTL2YJuck",
        "reference": "ChIJmysnFgZYSoYRSfPTL2YJuck",
        "structured_formatting":
          {
            "main_text": "Paris",
            "main_text_matched_substrings": [{ "length": 5, "offset": 0 }],
            "secondary_text": "TX, USA",
          },
        "terms":
          [
            { "offset": 0, "value": "Paris" },
            { "offset": 7, "value": "TX" },
            { "offset": 11, "value": "USA" },
          ],
        "types": ["locality", "political", "geocode"],
      },
      {
        "description": "Paris, TN, USA",
        "matched_substrings": [{ "length": 5, "offset": 0 }],
        "place_id": "ChIJ4zHP-Sije4gRBDEsVxunOWg",
        "reference": "ChIJ4zHP-Sije4gRBDEsVxunOWg",
        "structured_formatting":
          {
            "main_text": "Paris",
            "main_text_matched_substrings": [{ "length": 5, "offset": 0 }],
            "secondary_text": "TN, USA",
          },
        "terms":
          [
            { "offset": 0, "value": "Paris" },
            { "offset": 7, "value": "TN" },
            { "offset": 11, "value": "USA" },
          ],
        "types": ["locality", "political", "geocode"],
      },
      {
        "description": "Paris, Brant, ON, Canada",
        "matched_substrings": [{ "length": 5, "offset": 0 }],
        "place_id": "ChIJsamfQbVtLIgR-X18G75Hyi0",
        "reference": "ChIJsamfQbVtLIgR-X18G75Hyi0",
        "structured_formatting":
          {
            "main_text": "Paris",
            "main_text_matched_substrings": [{ "length": 5, "offset": 0 }],
            "secondary_text": "Brant, ON, Canada",
          },
        "terms":
          [
            { "offset": 0, "value": "Paris" },
            { "offset": 7, "value": "Brant" },
            { "offset": 14, "value": "ON" },
            { "offset": 18, "value": "Canada" },
          ],
        "types": ["neighborhood", "political", "geocode"],
      },
      {
        "description": "Paris, KY, USA",
        "matched_substrings": [{ "length": 5, "offset": 0 }],
        "place_id": "ChIJsU7_xMfKQ4gReI89RJn0-RQ",
        "reference": "ChIJsU7_xMfKQ4gReI89RJn0-RQ",
        "structured_formatting":
          {
            "main_text": "Paris",
            "main_text_matched_substrings": [{ "length": 5, "offset": 0 }],
            "secondary_text": "KY, USA",
          },
        "terms":
          [
            { "offset": 0, "value": "Paris" },
            { "offset": 7, "value": "KY" },
            { "offset": 11, "value": "USA" },
          ],
        "types": ["locality", "political", "geocode"],
      },
    ],
  "status": "OK",
}
```

* Error Response: Places not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "message": "No places found",
    "statusCode": 404
    }
    ```

## Places Details API
### Get a place's details

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: GET
  * URL: /api/place-details/

* Successful Response:

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "place_id": "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",
  "name": "Eiffel Tower",
  "formatted_address": "Champ de Mars, 5 Avenue Anatole France, 75007 Paris, France",
  "formatted_phone_number": "+33 892 70 12 39",
  "latitude": 48.85837009999999,
  "longitude": 2.2944813
}
```

* Error Response: Place not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "message": "Place details not found",
    "statusCode": 404
    }
    ```

# Workshops
## Create workshop and first review

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: POST
  * URL: /api/workshops/
  * Headers:
    * Content-Type: application/json
  * Request Body:
```json
{
  "workshop": {
    "google_id": "workshop123",
    "name": "Example Workshop",
    "lat": 40.7128,
    "lng": -74.0060,
    "formatted_address": "123 Example St, New York, NY",
    "phone_number": "555-1234"
  },
  "review": {
    "user_id": 123,
    "description": "Great workshop! Highly recommend.",
    "wifi": 4.5,
    "pet_friendliness": 3.0,
    "noise_level": 2.5
  },
  "review_images": [
    {
      "url": "https://example.com/image1.jpg"
    },
    {
      "url": "https://example.com/image2.jpg"
    }
  ]
}
```

* Successful Response:

  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "workshop": {
    "id": 1,
    "google_id": "workshop123",
    "name": "Example Workshop",
    "lat": 40.7128,
    "lng": -74.0060,
    "formatted_address": "123 Example St, New York, NY",
    "phone_number": "555-1234",
    "preview_image": "https://example.com/image1.jpg"
    "avgWifiReview": 4.2,
    "avgPetFriendlinessReview": 3.8,
    "avgNoiseLevelReview": 4.5
  },
  "review": {
    "id": 1,
    "workshop_id": 1,
    "user_id": 123,
    "description": "Great workshop! Highly recommend.",
    "wifi": 4.5,
    "pet_friendliness": 3.0,
    "noise_level": 2.5
  },
  "review_images": [
    {
      "id": 1,
      "review_id": 1,
      "url": "https://example.com/image1.jpg"
    },
    {
      "id": 2,
      "review_id": 1
      "url": "https://example.com/image2.jpg"
    }
  ]
}
```

* Error Response: Body validation error

  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Response Body:
```json
{
  "message": "Validation Error",
  "statusCode": 400,
  "errors": {
    "google_id": ["This field is required."],
    "name": ["This field is required."],
    "lat": ["This field is required."],
    "lng": ["This field is required."],
    "formatted_address": ["This field is required."],
    "phone_number": ["This field is required."]
  },
  "review_errors": {
    "user_id": ["This field is required."],
    "wifi": ["This field is required."],
    "pet_friendliness": ["This field is required."],
    "noise_level": ["This field is required."]
  }
}
```
## Get featured workshops for home page

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: GET
  * URL: /api/featured-workshops/

* Successful Response:

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "featuredSpots": [
    {
      "id": 1,
      "googleId": "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",
      "name": "Paris, France",
      "formattedAddress": "Paris, France",
      "previewImage": "https://example.com/images/preview1.jpg",
      "avgWifiReview": 4.2,
      "avgPetFriendlinessReview": 3.8,
      "avgNoiseLevelReview": 4.5
    },
    {
      "id": 2,
      "googleId": "ChIJmysnFgZYSoYRSfPTL2YJuck",
      "name": "Paris, TX, USA",
      "formattedAddress": "Paris, TX, USA",
      "previewImage": "https://example.com/images/preview2.jpg",
      "avgWifiReview": 3.9,
      "avgPetFriendlinessReview": 4.1,
      "avgNoiseLevelReview": 3.6
    },
    {
      "id": 3,
      "googleId": "ChIJ4zHP-Sije4gRBDEsVxunOWg",
      "name": "Paris, TN, USA",
      "formattedAddress": "Paris, TN, USA",
      "previewImage": "https://example.com/images/preview3.jpg",
      "avgWifiReview": 4.5,
      "avgPetFriendlinessReview": 3.7,
      "avgNoiseLevelReview": 4.2
    }
  ]
}
```

* Error Response: Featured spots not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "message": "Featured spots not found",
    "statusCode": 404
    }
    ```
## Get workshops that current user has left reviews for 

* Require Authentication: Yes
* Require Authorization: Yes

* Request

  * Method: GET
  * URL: /api/workshops/current

* Successful Response:

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "userWorkshopVisits": [
    {
      "id": 1,
      "googleId": "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",
      "name": "Paris, France",
      "formattedAddress": "Paris, France",
      "previewImage": "https://example.com/images/preview1.jpg",
      "avgWifiReview": 4.2,
      "avgPetFriendlinessReview": 3.8,
      "avgNoiseLevelReview": 4.5
    },
    {
      "id": 2,
      "googleId": "ChIJmysnFgZYSoYRSfPTL2YJuck",
      "name": "Paris, TX, USA",
      "formattedAddress": "Paris, TX, USA",
      "previewImage": "https://example.com/images/preview2.jpg",
      "avgWifiReview": 3.9,
      "avgPetFriendlinessReview": 4.1,
      "avgNoiseLevelReview": 3.6
    },
    {
      "id": 3,
      "googleId": "ChIJ4zHP-Sije4gRBDEsVxunOWg",
      "name": "Paris, TN, USA",
      "formattedAddress": "Paris, TN, USA",
      "previewImage": "https://example.com/images/preview3.jpg",
      "avgWifiReview": 4.5,
      "avgPetFriendlinessReview": 3.7,
      "avgNoiseLevelReview": 4.2
    }
  ]
}
```

* Error Response: User's workshop visits not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "message": "User's workshop visits not found",
    "statusCode": 404
    }
    ```


## Get workshop by id

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: GET
  * URL: /api/workshops/:id

* Successful Response:

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "workshop": {
    "id": 1,
    "google_id": "workshop123",
    "name": "Example Workshop",
    "lat": 40.7128,
    "lng": -74.0060,
    "formatted_address": "123 Example St, New York, NY",
    "phone_number": "555-1234"
    "avgWifiReview": 3.9,
    "avgPetFriendlinessReview": 4.1,
    "avgNoiseLevelReview": 3.6
  },
  "reviews": [
    {
      "id": 1,
      "place_id": 1,
      "user_id": 123,
      "description": "Great workshop! Highly recommend.",
      "wifi": 4.5,
      "pet_friendliness": 3.0,
      "noise_level": 2.5,
      "review_images": [
        {
          "id": 1,
          "review_id": 1,
          "url": "https://example.com/image1.jpg"
        },
        {
          "id": 2,
          "review_id": 1,
          "url": "https://example.com/image2.jpg"
        }
      ],
      "user_vote": {
        "has_voted": true,
        "vote_type": 1
      },
      "total_votes": 7
    },
    {
      "id": 2,
      "place_id": 1,
      "user_id": 456,
      "description": "Awesome experience! Will come back again.",
      "wifi": 5.0,
      "pet_friendliness": 4.0,
      "noise_level": 3.5,
      "review_images": [
        {
          "id": 3,
          "url": "https://example.com/image3.jpg"
        },
        {
          "id": 4,
          "url": "https://example.com/image4.jpg"
        }
      ],
       "user_vote": {
         "has_voted": true,
         "vote_type": 1
       },
       "total_votes": 7
    }
  ]
}
```

* Error Response: Workshop not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "message": "Workshop not found",
    "statusCode": 404
    }
    ```

## Get nearby workshops
* Require Authentication: Yes
* Require Authorization: No

* Request

   * Method: GET
   * URL: /api/workshops?address={user_address}
   * Headers:
     * Content-Type: application/json
   * The user_address parameter should be replaced with the user's inputted address.

* Successful Response

   * Status Code: 200
   * Headers:
     * Content-Type: application/json
   * Response Body:
```json
{
  "nearbyWorkshops": [
    {
      "id": "1",
      "name": "Example Hotel 1",
      "address": "123 Main Street, City 1, State",
      "distance": 5.2, // Distance in kilometers
      "preview_image": "https://example.com/images/hotel1.jpg",
      "avgWifiReview": 3.9,
      "avgPetFriendlinessReview": 4.1,
      "avgNoiseLevelReview": 3.6
    },
    {
      "id": "2",
      "name": "Example Hotel 2",
      "address": "456 Elm Street, City 2, State",
      "distance": 7.8, // Distance in kilometers
      "preview_image": "https://example.com/images/hotel2.jpg",
      "avgWifiReview": 3.9,
      "avgPetFriendlinessReview": 4.1,
      "avgNoiseLevelReview": 3.6
    }
  ]
}
```

* Error Response: Address not found or invalid

     * Status Code: 404
     * Headers:
       * Content-Type: application/json
     * Response Body:
```json
{
  "message": "Address not found or invalid",
  "statusCode": 404
}

```

# Reviews
## Add a review to workshop
* Require authentication: Yes
* Require authorization: Yes

* Request

  * Method: POST
  * URL: /api/workshops/:id/reviews
  * Request Body:

```json
{
  "description": "Great workshop! Highly recommend.",
  "wifi": 4.5,
  "pet_friendliness": 3.0,
  "noise_level": 2.5,
}

```

* Successful Response:

  * Status Code: 201
  * Headers:
    * Content-Type: application/json

```json
    review: {
      "id": 1,
      "workshop_id": 1,
      "user_id": 123,
      "description": "Great workshop! Highly recommend.",
      "wifi": 4.5,
      "pet_friendliness": 3.0,
      "noise_level": 2.5,
      "created_at": "2023-06-17T10:00:00Z",
      "updated_at": "2023-06-17T10:30:00Z"
    },
```

* Error Response: Workshop not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "message": "Workshop not found",
    "statusCode": 404
    }
    ```

* Error Response: Body validation errors

  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "errors": {
        "wifi": "Wifi rating is required",
        "pet_friendliness": "Pet friendliness rating is required",
        "noise_level": "Noise level rating is required"
    }
    }
    ```

## Edit a review

*  Require Authentication: Yes
*  Require Authorization: Yes

  *  Method: PUT
  *  URL: /api/reviews/:reviewId
  *  Headers:
    *  Content-Type: application/json
  * Request Body:

```json
{
  "description": "Great workshop! Highly recommend.",
  "wifi": 4.5,
  "pet_friendliness": 3.0,
  "noise_level": 2.5,
}

```

*  Successful Response

    *  Status Code: 200
    *  Headers:
    *  Content-Type: application/json
    *  Body:

```json
    review: {
      "id": 1,
      "workshop_id": 1,
      "user_id": 123,
      "description": "Great workshop! Highly recommend.",
      "wifi": 4.5,
      "pet_friendliness": 3.0,
      "noise_level": 2.5,
      "created_at": "2023-06-17T10:00:00Z",
      "updated_at": "2023-06-17T10:30:00Z"
    },
```

*  Error response: Couldn't find a Review with the specified id

  *  Status Code: 404
  *  Headers:
    *  Content-Type: application/json
  *  Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

## Delete a review

*  Require Authentication: Yes
*  Require Authorization: Yes
*  Request

  *  Method: DELETE
  *  URL: /api/reviews/:reviewId
  *  Headers:
    *  Content-Type: application/json

*  Successful Response

    *  Status Code: 200
    *  Headers:
    *  Content-Type: application/json
    *  Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

*  Error response: Couldn't find a Review with the specified id

  *  Status Code: 404
  *  Headers:
    *  Content-Type: application/json
  *  Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

# Review Images
## Add an Image to a Review based on the Review's id

*  Require Authentication: Yes
*  Require Authorization: Yes
*  Request

  *  Method: POST
  *  URL: /api/reviews/:reviewId/images
  *  Headers:
    *  Content-Type: application/json
  *  Body:

    ```json
    {
      "url": "image url"
    }
    ```

*  Successful Response

    *  Status Code: 200
    *  Headers:
    *  Content-Type: application/json
    *  Body:

    ```json
    {
      "id": 1,
      "url": "image url"
    }
    ```

*  Error response: Couldn't find a Review with the specified id

  *  Status Code: 404
  *  Headers:
    *  Content-Type: application/json
  *  Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

*  Error response: Cannot add any more images because there is a maximum of 3
  images per resource

  *  Status Code: 403
  *  Headers:
    *  Content-Type: application/json
  *  Body:

    ```json
    {
      "message": "Maximum number of images for this resource was reached",
      "statusCode": 403
    }
    ```

## Delete a review image

*  Require Authentication: Yes
*  Require Authorization: Yes
*  Request

  *  Method: DELETE
  *  URL: /api/images/:imageId
  *  Headers:
    *  Content-Type: application/json

*  Successful Response

    *  Status Code: 200
    *  Headers:
    *  Content-Type: application/json
    *  Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

*  Error response: Couldn't find an image with the specified id

  *  Status Code: 404
  *  Headers:
    *  Content-Type: application/json
  *  Body:

    ```json
    {
      "message": "Image couldn't be found",
      "statusCode": 404
    }
    ```

# Votes
## Add a vote to a review
* Require authentication: Yes
* Require authorization: Yes

* Request

  * Method: POST
  * URL: /api/reviews/:review_id/votes
  * Request Body:

```json
{
  "vote_type": 1
}

```

* Successful Response:

  * Status Code: 201
  * Headers:
    * Content-Type: application/json

```json
    vote: {
      "vote_type": 1
    },
```

* Error Response: Review not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "message": "Review not found",
    "statusCode": 404
    }
    ```

* Error Response: Body validation errors

  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "errors": {
        "vote_type": "Invalid vote_type. Vote type must be either 1 or -1.",
    }
    }
    ```

## Update a vote on a review
* Require authentication: Yes
* Require authorization: Yes

* Request

  * Method: PUT
  * URL: /api/votes/:voteId
  * Request Body:

```json
{
  "vote_type": -1
}

```

* Successful Response:

  * Status Code: 201
  * Headers:
    * Content-Type: application/json

```json
    vote: {
      "vote_type": -1
    },
```

* Error Response: Vote not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "message": "Vote not found",
    "statusCode": 404
    }
    ```

* Error Response: Body validation errors

  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "errors": {
        "vote_type": "Invalid vote_type. Vote type must be either 1 or -1.",
    }
    }
    ```

## Delete a vote on a review
* Require authentication: Yes
* Require authorization: Yes

* Request

  * Method: DELETE
  * URL: /api/reviews/:review_id/votes/:vote_id

* Successful Response:

  * Status Code: 201
  * Headers:
    * Content-Type: application/json

```json
{
  "message": "Vote deleted successfully"
}
```

* Error Response: Vote not found

  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Response Body:
    ```json
    {
    "message": "Vote not found",
    "statusCode": 404
    }
    ```


