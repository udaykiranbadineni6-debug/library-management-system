# Library Management System

A console-based Library Management System written in C++ (object-oriented),
covering:

- **Book & Member classes** — structured storage of book and member details
- **Issue / Return** — borrow records track book, member, issue date, and return date
- **Search** — find books by title or author (partial, case-insensitive match)

Data is saved to plain text files (`books.txt`, `members.txt`, `records.txt`)
in the working directory, so your library persists between runs.

## Project Structure

```
LibraryManagementSystem/
├── src/
│   └── main.cpp     # All source code (Book, Member, BorrowRecord, Library classes)
└── README.md
```

## Build

Requires a C++17 compiler (g++, clang++, or MSVC).

```bash
g++ -std=c++17 -O2 -o library src/main.cpp
```

## Run

```bash
./library
```

You'll see a menu:

```
1. Add Book
2. Add Member
3. Issue Book
4. Return Book
5. Search Books (title/author)
6. List All Books
7. List All Members
8. List Active Borrow Records
0. Exit
```

## Notes / Ideas for Extension

- Add due dates and overdue fines
- Add password-protected admin login
- Export reports to CSV
- Replace text-file storage with SQLite
