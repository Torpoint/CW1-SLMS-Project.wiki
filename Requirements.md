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
* Display matching results.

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