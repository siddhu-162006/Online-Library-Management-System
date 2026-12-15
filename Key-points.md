# Online-Library-Management-System
A digital library management system for seamless book tracking, inventory management, and online borrowing.

## Stakeholders: Admin, 
                 Student, 
                 Librarian

## User-Stories
US-1:
As a Student, I want to search books, So that I can find study materials easily!

US-2:
As a Student, I want to check book availability, So that I know if a book is in stock!

US-3:
As a Librarian, I want to manage book records, So that the catalog stays up to date!

US-4:
As a Librarian, I want to track book issues and returns, So that circulation stays organized!

US-5:
As an Admin, I want to manage user accounts, So that system access stays secure!

US-6:
As an Admin, I want to view inventory and borrowing reports, So that I can track library activity!

## Acceptance-Criteria
US-1:
Given the student is Log-in
When student search for a book
Then matching books should be display

US-2:
Given the student is logged in
When student checks a book's availability
Then the stock status (in stock or out of stock) and available copy count should be displayed

US-3:
Given the librarian is logged in
When librarian adds, updates, or deletes a book record
Then the catalog should reflect the changes immediately

US-4:
Given the librarian is logged in
When librarian records a book issue or return
Then the book status and borrowing records should update automatically

US-5:
Given the admin is logged in
When admin creates, updates, or deactivates a user account
Then user access permissions should update accordingly

US-6:
Given the admin is logged in
When admin opens the reports section
Then inventory and borrowing summary reports should be displayed
