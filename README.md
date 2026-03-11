# Library-management-system-
The Library Management System is a MySQL-based project used to manage library records efficiently. It stores information about books, authors, members, and issued books. The system helps librarians track book availability, manage member records, and maintain issue and return details in an organized database.
-- Create Database
CREATE DATABASE IF NOT EXISTS LibraryDB;

-- Use the database
USE LibraryDB;

-- Authors Table
CREATE TABLE Authors (
    AuthorID INT PRIMARY KEY,
    AuthorName VARCHAR(100)
);

-- Books Table
CREATE TABLE Books (
    BookID INT PRIMARY KEY,
    Title VARCHAR(150),
    AuthorID INT,
    Category VARCHAR(50),
    Quantity INT,
    FOREIGN KEY (AuthorID) REFERENCES Authors(AuthorID)
);

-- Members Table
CREATE TABLE Members (
    MemberID INT PRIMARY KEY,
    MemberName VARCHAR(100),
    Department VARCHAR(50),
    Phone VARCHAR(15)
);

-- Issue and Return Table
CREATE TABLE Issue_Return (
    IssueID INT PRIMARY KEY,
    BookID INT,
    MemberID INT,
    IssueDate DATE,
    ReturnDate DATE,
    FOREIGN KEY (BookID) REFERENCES Books(BookID),
    FOREIGN KEY (MemberID) REFERENCES Members(MemberID)
);

-- Insert data into Authors
INSERT INTO Authors (AuthorID, AuthorName) VALUES
(1, 'J.K. Rowling'),
(2, 'George Orwell'),
(3, 'Chetan Bhagat');

-- Insert data into Books
INSERT INTO Books (BookID, Title, AuthorID, Category, Quantity) VALUES
(101, 'Harry Potter', 1, 'Fantasy', 10),
(102, '1984', 2, 'Dystopian', 5),
(103, 'Half Girlfriend', 3, 'Novel', 7);

-- Insert data into Members
INSERT INTO Members (MemberID, MemberName, Department, Phone) VALUES
(201, 'Rahul', 'Computer Science', '9876543210'),
(202, 'Priya', 'Electronics', '9876543211'),
(203, 'Arjun', 'Mechanical', '9876543212');

-- Insert data into Issue_Return
INSERT INTO Issue_Return (IssueID, BookID, MemberID, IssueDate, ReturnDate) VALUES
(1, 101, 201, '2026-03-01', '2026-03-10'),
(2, 102, 202, '2026-03-05', '2026-03-15');

-- Display all books
SELECT * FROM Books;

-- Show books with author names
SELECT B.Title, A.AuthorName
FROM Books B
JOIN Authors A ON B.AuthorID = A.AuthorID;

-- Show issued books with member name
SELECT M.MemberName, B.Title, I.IssueDate
FROM Issue_Return I
JOIN Members M ON I.MemberID = M.MemberID
JOIN Books B ON I.BookID = B.BookID;

-- Show available books
SELECT Title, Quantity
FROM Books
WHERE Quantity > 0;

-- Count total books
SELECT COUNT(*) AS TotalBooks
FROM Books;
