# Frontend API Routes for Review Royal

## Businesses

### 1. Create Business
- **Route**: `/business/new`
- **Description**: Allows logged-in users to create new business.
- **Functionality**:
  - Users can provide information about their business.

---

### 2. View All Businesses for User
- **Route**: `/user/my-businesses`
- **Description**: Allows logged-in users to view all their businesses.
- **Functionality**:
  - Displays a list of all businesses.

---

### 3. View All Businesses
- **Route**: `/search`
- **Description**: Allows users to view all businesses.
- **Functionality**:
  - Displays a list of all businesses.

---

### 4. View a Specific Business
- **Route**: `/business-details/:business-id`
- **Description**: Allows users to view a specific business and its details.
- **Functionality**:
  - Displays the business's details, including associated reviews and images.

---

### 5. Edit a Business
- **Route**: `/user/my-businesses/:business-id`
- **Description**: Allows logged-in users to edit business details.
- **Functionality**:
  - Users can update information about the business.

---

### 6. Delete a Business
- **Route**: `/user/my-businesses/:business-id`
- **Description**: Allows logged-in users to delete a business.
- **Functionality**:
  - Clicking "Delete" removes the business and all its associated reviews and images.

---

## Reviews

### 1. Create Review
- **Route**: `/business-details/:business-id`
- **Description**: Allows logged-in users to create new review.
- **Functionality**:
  - Users can provide information such as message and stars.

---

### 2. View All Reviews for User
- **Route**: `/user/reviews`
- **Description**: Allows logged-in users to view all their reviews.
- **Functionality**:
  - Displays a list of all reviews.

---

### 3. View All Reviews for Business
- **Route**: `/business-details/:business-id`
- **Description**: Allows users to view all reviews for businesses.
- **Functionality**:
  - Displays a list of all reviews for business.

---

### 4. Edit a Review
- **Route**: `/user/reviews/:review-id`
- **Description**: Allows logged-in users to edit review details.
- **Functionality**:
  - Users can update information in the review.

---

### 5. Delete a Review
- **Route**: `/user/reviews/:review-id`
- **Description**: Allows logged-in users to delete a review.
- **Functionality**:
  - Clicking "Delete" removes the review.

---

## Images

### 1. Create Image
- **Route**: `/business-details/:business-id`
- **Description**: Allows logged-in users to create new image.
- **Functionality**:
  - Users can provide url.

---

### 2. View All Images for User
- **Route**: `/user/images`
- **Description**: Allows logged-in users to view all their images.
- **Functionality**:
  - Displays a list of all images.

---

### 3. View All Images for Business
- **Route**: `/business-details/:business-id`
- **Description**: Allows users to view all images for businesses.
- **Functionality**:
  - Displays a list of all images for business.

---

### 4. Edit an Image
- **Route**: `/user/images/:image-id`
- **Description**: Allows logged-in users to edit images.
- **Functionality**:
  - Users can update the url.

---

### 5. Delete an Image
- **Route**: `/user/images/:image-id`
- **Description**: Allows logged-in users to delete an image.
- **Functionality**:
  - Clicking "Delete" removes the image.

---