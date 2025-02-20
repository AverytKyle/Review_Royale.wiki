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
      "name": "Work Notes",
      "user_id": 1,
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
  "name": "Work Notes"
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
  "name": "Work Notes",
  "user_id": 1,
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
  "name": "Updated Work Notes"
}
```

Successful Response:

Status Code: 200

Headers:



- Content-Type: application/json


Body:

```json

{
  "id": 1,
  "name": "Updated Work Notes",
  "user_id": 1,
  "createdAt": "2023-10-01T12:00:00Z",
  "updatedAt": "2023-10-02T10:00:00Z"
}
```

Error Response: Notebook not found:

Status Code: 404

Headers:



- Content-Type: application/jsonn


Body:

```json

{
  "message": "Notebook couldn't be found"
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