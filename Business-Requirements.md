### What is it?
The application is a LMS/ILS for **one** library.

## Use cases
> (exposed to the end user)

### For **User**
1. Log in
- Request: `User.Credentials credentials`
- Response: `<T extends User> T user`
- Procedure:
  - Check if `credentials` is valid, else throw `ValidationException`
  - Attempt to find `user` by `credentials`, if not found throw `UserNotFoundException`
  - Check if `user` is not already logged in (somewhere else), else throw `UserAlreadyLoggedInException`
  - Mark `user` as logged in
2. Log out
- Request: `<T extends User> T user`
- Procedure:
  - Mark `user` as logged out

### For **Admin**
(does everything that a **User** can do)
1. Create a **Staff** account
- Request: `Admin admin`, `Staff.Credentials credentials`
- Response: `Staff staff`
- Procedure:
  - Check if `credentials` is valid, else throw `ValidationException`
  - Check whether a **Staff** with `credentials` already exists, if yes throw `StaffAlreadyExistsException`
  - Instantiate a new `staff` with `credentials` and add it to the **Staff** repository
  - Mark `staff` to be created by `admin.id`
2. Delete a **Staff** account
- Request: `Admin admin`, `Staff.ID id`
- Procedure:
  - Check if whether a **Staff** `staff` with `id` already exists, if not found throw `StaffNotFOundException`
  - Remove `staff` from the repository
3. Modify a **Staff** account
- Request: `Admin admin`, `Staff.ID id`, `Staff.Credentials credentials`
- Procedure:
  - Check if whether a **Staff** `staff` with `id` already exists, if not found throw `StaffNotFOundException`
  - Assign `credentials` to `staff`
  - Mark `staff` as last modified by `admin.id`
4. Have **Read access** of **Staff** accounts

### For **Staff**
(does everything that a **User** can do)
1. Add a **Document** to the library
2. Remove a **Document** from the library
3. Modify a **Document**
4. Have **Read access** of **Documents**
5. Modify their account
> Note that a **Staff** are not allowed to delete or modify their account. This should normally done by issuing a request to an **Admin**, which should not be something that a LMS cares about.

### For **Patron**
(does everything that a **User** can do)
1. Borrow a **Document**
2. Return a borrowed **Document**
3. View information about themselves
4. Have **Read access** of **Documents** and borrowed **Documents** and suggested **Documents**
5. Modify their account
6. Delete their account
7. Rate a borrowed **Document**

### For anonymous users/new visitors
1. Create a **Patron** account

## Use cases
> (known only to the application)
1. Generate QR code for a **Document**
2. Generate **Document** suggestion for a **Patron**

### Implementation details (optional)
- Integration of API e.g. [Google Books API](https://developers.google.com/books) for simplification/automation of common CRUD operations
- Multithreading
- QR code for Documents
- Suggestion for Documents
- Review for Documents

### Appendix
**Read Access** of **T** include all following operations:
- Get information of **T** by **T.ID**
- Search for **Ts** by some specific criteria
- Show all **Ts**