# Frontend API Routes for Review Royal

## Notebooks

### 1. Create Notebooks
- **Route**: `/notebooks/new`
- **Description**: Allows logged-in users to create new notebooks.
- **Functionality**:
  - Users can provide a title and optional description.

---

### 2. View All Notebooks
- **Route**: `/notebooks`
- **Description**: Allows logged-in users to view all their notebooks.
- **Functionality**:
  - Displays a list of all notebooks.

---

### 3. View a Specific Notebook
- **Route**: `/notebooks/:notebookId`
- **Description**: Allows logged-in users to view a specific notebook and its contents.
- **Functionality**:
  - Displays the notebook's details, including associated notes, tasks, and tags.

---

### 4. Edit a Notebook
- **Route**: `/notebooks/:notebookId/edit`
- **Description**: Allows logged-in users to edit notebook details.
- **Functionality**:
  - Users can update the title or description of a notebook.

---

### 5. Delete a Notebook
- **Route**: `/notebooks/:notebookId/delete`
- **Description**: Allows logged-in users to delete a notebook.
- **Functionality**:
  - Clicking "Delete" removes the notebook and all its associated notes, tasks, and tags.

---