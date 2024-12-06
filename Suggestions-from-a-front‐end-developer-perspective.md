# Use cases:
- GetCurrentUserFromId: returns all the information about the account of the currently logged in user.
- GetNumberOfAvailableDocuments: returns the number of available documents.
- GetNumberOfPatrons: returns the number of patron accounts.

# Bugfix:
- Search by title is a lil freaky.
- Initial documents don't have proper cover images (not showing in /tmp).
- The function that calculates the number of pages (MaxPageIndex) may be bugged.

# New Features:
- Add a comment to a borrowed document.
- Add a document to favourite.
- QR code that takes user to a wiki site of the document.