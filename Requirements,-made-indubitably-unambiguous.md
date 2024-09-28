### What is it?
The application is a LMS/ILS for **one** library.

### Who use it?
1. **Staff** i.e. librarians
2. **Patrons**, those who borrow documents
3. **Anons**, those who enjoy voyeurism

### What can it do?
1. A **Staff** can:
- Add a Document to the library
- Delete an existing Document
- Update the information of an existing Document
- Search for Documents via ID, name, author, genre, etc.

2. A **Patron** can:
- Borrow an existing Document (validation applies)
- Return a Document that they are currently borrowing
- View their information e.g. borrow status
- Search for Documents via ID, name, author, genre, etc.

3. Any **Anon** can:
- Search for Documents via ID, name, author, genre, etc.
- Register for a **Patron** account

### Implementation details (optional)
- Integration of API e.g. [Google Books API](https://developers.google.com/books) for simplification/automation of common CRUD operations
- Multithreading
- QR code for Documents
- Suggestion for Documents
- Review for Documents