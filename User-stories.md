# User Stories for Review Royale

## **Users**

### **Sign Up**
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
- When I'm on the `/signup` page(module):
  - I would like to be able to enter my email, username, and preferred password on a clearly laid-out form.
  - I would like the website to log me in upon successful completion of the sign-up form.
- **So that** I can seamlessly access the site's functionality.
- When I enter invalid data on the sign-up form:
  - I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
- **So that** I can try again without needing to refill forms I entered valid data into.

---

### **Log In**
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
- When I'm on the `/login` page(module):
  - I would like to be able to enter my email and password on a clearly laid-out form.
  - I would like the website to log me in upon successful completion of the log-in form.
- **So that** I can seamlessly access the site's functionality.
- When I enter invalid data on the log-in form:
  - I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
- **So that** I can try again without needing to refill forms I entered valid data into.

---

### **Demo User**
As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
- When I'm on either the `/signup` or `/login` pages:
  - I can click on a **Demo User** button to log me in and allow me access as a normal user.
- **So that** I can test the site's features and functionality without needing to stop and enter credentials.

---

### **Log Out**
As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
- While on any page of the site:
  - I can log out of my account and be redirected to a page displaying recent **Notes** or **Tasks**.
- **So that** I can easily log out to keep my information secure.

---

## **Businesses**

### **Create Business**
As a logged-in user, I want to be able to create a business.
- When I'm on the `/businesses` page:
  - I can create a new business by providing information.

---

### **View Businesses**
As a logged-in user, I want to view all my businesses.
- When I'm on the `/businesses` page:
  - I can see a list of all my businesses.
  - I can click on a business to view its information.

---

### **Edit Business**
As a logged-in user, I want to be able to edit the information on my businesses.
- When I'm on the `/businesses/:id` page:
  - I can click an **Edit** button to update the business.

---

### **Delete Business**
As a logged-in user, I want to be able to delete a business.
- When I'm on the `/businesses/:id` page(module):
  - I can click a **Delete** button to permanently remove the business and its associated reviews.

---

## **Reviews**

### **Create Review**
As a logged-in user, I want to be able to create a review.
- When I'm on the `/reviews/new` page(module):
  - I can create a new review by providing a message and stars.

---

### **View Reviews**
As a logged-in user, I want to view all my reviews and their details.
- When I'm on the `/reviews` page:
  - I can see a list of all my reviews.
  - I can click on a review to view its full content.

---

### **Edit Review**
As a logged-in user, I want to be able to edit the review.
- When I'm on the `/review/:id` page:
  - I can click an **Edit** button to update the review.

---

### **Delete Review**
As a logged-in user, I want to be able to delete a review.
- When I'm on the `/review/:id` page(module):
  - I can click a **Delete** button to permanently remove the review.

---
