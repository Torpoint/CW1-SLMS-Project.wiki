# Requirements - Functional

## 1. User Authentication

Login System
* The system shall allow users to log in using a unique ID.
* The system shall validate user credentials.
* The system shall deny access if credentials are invalid.

Role Identification - The system shall identify whether the user is:
* Member
* Librarian
* Administrator

## 2. Book Management

Search Books - The system shall allow users to search by:
* Title
* Author
* Display matching results

View Book Details - The system shall display:
* Title
* Author
* Status (Available / Borrowed / Reserved)

## 3. Borrowing System

Borrow Book - The system shall allow a member to borrow a book if:
* The book is available
* The member has borrowed fewer than 5 books

Update Book Status
* The system shall automatically update book status to “Borrowed” after borrowing

Due Date
* The system shall assign a due date when a book is borrowed

## 4. Returning System

Return Book
* The system shall allow members to return borrowed books

Status Reset
* The system shall update the book status to “Available” after return

## 5. Reservation System

Reserve Book - The system shall allow members to reserve a book if:
The book is currently borrowed

Reservation Tracking
* The system shall mark the book as “Reserved”

Reservation Expiry
* The system shall automatically cancel reservations after 3 days

## 6. Notifications

Due Date Alerts
* The system shall notify users when a due date is near

Overdue Alerts
* The system shall notify users if a book is overdue

Reservation Alerts
* The system shall notify users when a reserved book becomes available

## 7. Librarian Functions

Add Book
* Librarians shall be able to add new books

Update Book
* Librarians shall be able to edit book details

Remove Book
* Librarians shall be able to delete books

Handle Requests
* Librarians shall manage borrowing and reservations

## 8. Administrator Functions

Admins
* Add members/librarians
* Remove users

Rules
* Borrowing limit (5)
* Late penalties

# Requirements - Non-Functional

## 9. Performance

Fast Response
* Search results should appear within 2 seconds

Efficient Processing
* Borrow/return operations should be immediate

## 10. Security

Authentication Required
* Only logged-in users can perform actions

Data Protection
* User data must not be directly accessible (encapsulation)

## 11. Usability

Simple Interface
* The system should be easy to use (menu-based or simple UI)

Clear Messages
* The system should display understandable messages

## 12 Reliability

Data Consistency
* Book status must always reflect real state

Error Handling - The system must handle:
* Invalid inputs
* Failed operations

## 13. Scalability

Scalability / Expansion Options
* The system should allow adding more features later

# Requirements - Constraints

## 14. Object-Oriented Requirement

The system must use:
* Classes
* Inheritance
* Encapsulation
* Polymorphism

## 15. Programming Language
Must be implemented in an OO language
* Python, Java, C#

## 16. GitHub Requirement

Code must be uploaded with:
* Version history
* Wiki documentation