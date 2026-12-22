# Online-Library-Management-System.
The Online Library Management System (OLMS) is a web-based application designed to automate and simplify library operations. It allows students, faculty members, and librarians to manage books, search for available resources, borrow and return books, reserve books, and track borrowing history.
Stakeholders: Admin, 
              Students, 
              Librarian.
# User-Stories:- 
US-1: As a Student, I want to search books, So that i can find study material easily.
US-2: As a Student, I want to view my borrowed books and due dates, so that I can return them on time.
US-3: As a Librarian, I want to add and update books in the system, so that the catalog stays accurate.
US-4: As a Librarian, I want to issue and return books, so that borrowing records are tracked properly.
US-5: As an Admin, I want to manage student and librarian accounts, so that only authorized users can log in.
US-6: As an Admin, I want to set borrowing rules and fine rates, so that library policies are followed automatically.

# Acceptance Criteria (Given-When-Then):-
  US-1: Student
    Given the student is loggedin.
    When student search for book.
    Then matching books should be displayed.

  US-2: Student
    Given the student is logged in.
    When the student opens their borrowed books section.
    Then their borrowed books and due dates should be displayed.

  US-3: Librarian
    Given the librarian is logged in.
    When the librarian adds or updates book details.
    Then the catalog should be updated with the new information.

  US-4: Librarian
    Given the librarian is logged in.
    When the librarian issues or returns a book for a student.
    Then the borrowing record and book availability should be updated.

  US-5: Admin
    Given the admin is logged in.
    When the admin creates, updates, or deactivates a user account.
    Then the account status and system access should be updated accordingly.

  US-6: Admin
    Given the admin is logged in.
    When the admin sets or modifies borrowing limits and fine rates.
    Then the updated rules should automatically apply to all library transactions.
