# online-library-management-system
A Library Management System automates library operations, including book management, member registration, book issuing, returns, reservations, and fine tracking, improving efficiency, accuracy, and user experience.
Stakeholders: Admin,
              Students,
              Librarian.
# User-Stories:-
US-1: As a student,I want to search books so that I can find study material easily.
US-2: As a student, I want to view book availability so that I can know which books are available for borrowing.
US-3: As an admin, I want to manage user accounts so that I can control system access.
US-4: As an admin, I want to generate library reports so that I can monitor library activities.
US-5: As a librarian, I want to add and update books so that the library catalogue stays accurate.
US-6: As a librarian, I want to issue and return books so that borrowing transactions are managed efficiently.

# Acceptance Criteria:-
US-1 Student
Given the student is logged in.
When student search for book.
Then matching books should be displayed.
US-2 Student
Given: The student is viewing the book catalogue.
When: The student selects a book.
Then: The system should display its availability status.
US-3 Admin:
Given: The admin is logged into the system.
When: The admin creates, updates, or deletes a user account.
Then: The system should save the changes and update the user records.
US-4 Admin:
Given: The admin is logged into the system.
When: The admin requests a library report.
Then: The system should generate and display the report with relevant library information.
US-5 Librairian:
Given: The librarian is logged into the system.
When: The librarian adds a new book or updates existing book details.
Then: The system should save the information and update the book catalogue.
US-6 Librarian:
    Given: The librarian is logged into the system and the book is available.
    When: The librarian issues or records the return of a book.
    Then: The system should update the transaction records and book availability accordingly.



