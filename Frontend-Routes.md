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