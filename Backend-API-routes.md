# Review Royale API Documentation

## Businesses Routes

---

### Get All businesses
Returns all the businesses owned by the current user.

- **Require Authentication**: `true`

**Request:**

- **Method**: `GET`
- **Route Path**: `/api/businesses`
- **Body**: `none`

**Successful Response:**

- **Status Code**: `200`
- **Headers**:
 
  - Content-Type: application/json

Body:

```json

{
  "Businesses": [
    {
      "id": 1,
      "name": "Tug-On",
      "userid": 1,
      "email": "example@aa.io",
      "phoneNumber": 5556454889,
      "website": "www.tugon.com",
      "addressLineOne": "486 W Lindsay St",
      "addressLineTwo": "Bldg 5",
      "city": "Port Royal",
      "state": "Fl",
      "zip": "33569",
      "createdAt": "2023-10-01T12:00:00Z",
      "updatedAt": "2023-10-01T12:00:00Z"
    }
  ]
}
```

### Create a business
Creates and returns a new business.

- **Require Authentication**: `true`

**Request:**

- **Method**: `POST`
- **Route Path**: `/api/businesses`
- **Headers**:
  
  - Content-Type: application/json
 
Body:

```json

    {
      "id": 1,
      "name": "Tug-On",
      "email": "example@aa.io",
      "phoneNumber": 5556454889,
      "website": "www.tugon.com",
      "addressLineOne": "486 W Lindsay St",
      "addressLineTwo": "Bldg 5",
      "city": "Port Royal",
      "state": "Fl",
      "zip": "33569",
    }
```
Successful Response:

Status Code: 201

Headers:



- Content-Type: application/json


Body:

```json

    {
      "id": 1,
      "name": "Tug-On",
      "userid": 1,
      "email": "example@aa.io",
      "phoneNumber": 5556454889,
      "website": "www.tugon.com",
      "addressLineOne": "486 W Lindsay St",
      "addressLineTwo": "Bldg 5",
      "city": "Port Royal",
      "state": "Fl",
      "zip": "33569",
      "createdAt": "2023-10-01T12:00:00Z",
      "updatedAt": "2023-10-01T12:00:00Z"
    }
```

### Edit a business
Updates and returns an existing business.

- **Require Authentication**: `true`
- **Require Proper Authorization**: Business must belong to the current user

**Request:**

- **Method**: `PUT`
- **Route Path**: `/api/businesses/:businessId`
- **Headers**:
  
  - Content-Type: application/json
  

Body:

```json

    {
      "id": 1,
      "name": "Tug-On",
      "email": "example@aa.io",
      "phoneNumber": 5556454889,
      "website": "www.tugon.com",
      "addressLineOne": "555 W Lindsay St",
      "addressLineTwo": "Bldg 5",
      "city": "Port Royal",
      "state": "Fl",
      "zip": "33569",
    }
```

Successful Response:

Status Code: 200

Headers:



- Content-Type: application/json


Body:

```json

  {
    {
      "id": 1,
      "name": "Tug-On",
      "userid": 1,
      "email": "example@aa.io",
      "phoneNumber": 5556454889,
      "website": "www.tugon.com",
      "addressLineOne": "555 W Lindsay St",
      "addressLineTwo": "Bldg 5",
      "city": "Port Royal",
      "state": "Fl",
      "zip": "33569",
      "createdAt": "2023-10-01T12:00:00Z",
      "updatedAt": "2023-10-01T12:00:00Z"
    }
  }
```

Error Response: Notebook not found:

Status Code: 404

Headers:



- Content-Type: application/json


Body:

```json

{
  "message": "Business couldn't be found"
}
```

### Delete a business
Deletes an existing business.

- **Require Authentication**: `true`
- **Require Proper Authorization**: Business must belong to the current user

**Request:**

- **Method**: `DELETE`
- **Route Path**: `/api/businesses/:businessId`
- **Body**: `none`

**Successful Response:**

- **Status Code**: `200`
- **Headers**:

  Content-Type: application/json

Body:

```json

{
  "message": "Successfully deleted"
}
```
Error Response: Business not found:

Status Code: 404

Headers:



Content-Type: application/json


Body:

```json

{
  "message": "Business couldn't be found"
}
```
## Reviews

### Get All reviews
Returns all the reviews owned by the current user.

- **Require Authentication**: `true`

**Request:**

- **Method**: `GET`
- **Route Path**: `/api/reviews`
- **Body**: `none`

**Successful Response:**

- **Status Code**: `200`
- **Headers**:
 
  - Content-Type: application/json

Body:

```json

{
  "Reviews": [
    {
      "id": 1,
      "userid": 1,
      "message": "Great place, would come back again!",
      "stars": 5,
      "createdAt": "2023-10-01T12:00:00Z",
      "updatedAt": "2023-10-01T12:00:00Z"
    }
  ]
}
```
### Create a review
Creates and returns a new review.

- **Require Authentication**: `true`

**Request:**

- **Method**: `POST`
- **Route Path**: `/api/reviews`
- **Headers**:
  
  - Content-Type: application/json
 
Body:

```json

    {
      "message": "Great place, would come back again!",
      "stars": 5,
    }
```
Successful Response:

Status Code: 201

Headers:



- Content-Type: application/json


Body:

```json

    {
      "id": 1,
      "userid": 1,
      "message": "Great place, would come back again!",
      "stars": 5,
      "createdAt": "2023-10-01T12:00:00Z",
      "updatedAt": "2023-10-01T12:00:00Z"
    }
```

### Edit a review
Updates and returns an existing review.

- **Require Authentication**: `true`
- **Require Proper Authorization**: Review must belong to the current user

**Request:**

- **Method**: `PUT`
- **Route Path**: `/api/reviews/:reviewId`
- **Headers**:
  
  - Content-Type: application/json
  

Body:

```json

    {
      "message": "Great place, would come back again!",
      "stars": 4,
    }
```

Successful Response:

Status Code: 200

Headers:



- Content-Type: application/json


Body:

```json

{
    {
      "id": 1,
      "userid": 1,
      "message": "Great place, would come back again!",
      "stars": 4,
      "createdAt": "2023-10-01T12:00:00Z",
      "updatedAt": "2023-10-01T12:00:00Z"
    }
}
```

Error Response: Review not found:

Status Code: 404

Headers:



- Content-Type: application/json


Body:

```json

{
  "message": "Review couldn't be found"
}
```

### Delete a review
Deletes an existing review.

- **Require Authentication**: `true`
- **Require Proper Authorization**: Review must belong to the current user

**Request:**

- **Method**: `DELETE`
- **Route Path**: `/api/reviews/:reviewId`
- **Body**: `none`

**Successful Response:**

- **Status Code**: `200`
- **Headers**:

  Content-Type: application/json

Body:

```json

{
  "message": "Successfully deleted"
}
```
Error Response: Review not found:

Status Code: 404

Headers:



Content-Type: application/json


Body:

```json

{
  "message": "Review couldn't be found"
}
```
## Images

### Get All images
Returns all the images owned by the current business.

- **Require Authentication**: `true`

**Request:**

- **Method**: `GET`
- **Route Path**: `/api/images`
- **Body**: `none`

**Successful Response:**

- **Status Code**: `200`
- **Headers**:
 
  - Content-Type: application/json

Body:

```json

{
  "Images": [
    {
      "id": 1,
      "businessId": 1,
      "url": "www.fakeimg.com",
      "createdAt": "2023-10-01T12:00:00Z",
      "updatedAt": "2023-10-01T12:00:00Z"
    }
  ]
}
```
### Create an image
Creates and returns a new image.

- **Require Authentication**: `true`

**Request:**

- **Method**: `POST`
- **Route Path**: `/api/images`
- **Headers**:
  
  - Content-Type: application/json
 
Body:

```json

    {
      "url": "www.fakeimg.com",
    }
```
Successful Response:

Status Code: 201

Headers:



- Content-Type: application/json


Body:

```json

    {
      "id": 1,
      "businessId": 1,
      "img": "www.fakeimg.com",
      "createdAt": "2023-10-01T12:00:00Z",
      "updatedAt": "2023-10-01T12:00:00Z"
    }
```

### Edit an image
Updates and returns an existing image.

- **Require Authentication**: `true`
- **Require Proper Authorization**: Review must belong to the current business owner

**Request:**

- **Method**: `PUT`
- **Route Path**: `/api/images/:imageId`
- **Headers**:
  
  - Content-Type: application/json
  

Body:

```json

    {
      "url": "www.betterfakeimg.com",
    }
```

Successful Response:

Status Code: 200

Headers:



- Content-Type: application/json


Body:

```json

{
    {
      "id": 1,
      "businessId": 1,
      "img": "www.betterfakeimg.com",
      "createdAt": "2023-10-01T12:00:00Z",
      "updatedAt": "2023-10-01T12:00:00Z"
    }
}
```

Error Response: Image not found:

Status Code: 404

Headers:



- Content-Type: application/json


Body:

```json

{
  "message": "Image couldn't be found"
}
```

### Delete an image
Deletes an existing image.

- **Require Authentication**: `true`
- **Require Proper Authorization**: Image must belong to the current business owner

**Request:**

- **Method**: `DELETE`
- **Route Path**: `/api/images/:imageId`
- **Body**: `none`

**Successful Response:**

- **Status Code**: `200`
- **Headers**:

  Content-Type: application/json

Body:

```json

{
  "message": "Successfully deleted"
}
```
Error Response: Image not found:

Status Code: 404

Headers:



Content-Type: application/json


Body:

```json

{
  "message": "Image couldn't be found"
}
```