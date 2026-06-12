# Postman API Samples — Library Management System

**Base URL:** `http://localhost:8080`

**Headers for POST/PUT:**  
`Content-Type: application/json`

---

## Recommended test order

1. Create Author  
2. Create Book (use `authorId` from step 1)  
3. Borrow Book  
4. Return Book (check fine if late)

---

## Author APIs

### 1. Create Author — `POST /api/authors`

```json
{
  "name": "J.K. Rowling",
  "email": "jk@example.com"
}
```

### 2. Get All Authors — `GET /api/authors`

No body.

### 3. Get Author by ID — `GET /api/authors/1`

Replace `1` with actual id.

### 4. Update Author — `PUT /api/authors/1`

```json
{
  "name": "Joanne Rowling",
  "email": "joanne@example.com"
}
```

### 5. Delete Author — `DELETE /api/authors/1`

---

## Book APIs

### 6. Create Book — `POST /api/books`

```json
{
  "title": "Harry Potter and the Philosopher's Stone",
  "isbn": "978-0747532699",
  "authorId": 1
}
```

**Response:** `available` should be `true`.

### 7. Get All Books — `GET /api/books`

### 8. Get Book by ID — `GET /api/books/1`

### 9. Update Book — `PUT /api/books/1`

```json
{
  "title": "Harry Potter Book 1",
  "isbn": "978-0747532699",
  "authorId": 1
}
```

### 10. Delete Book — `DELETE /api/books/1`

---

## Loan CRUD APIs

### 11. Create Loan (manual) — `POST /api/loans`

Uses same rules as borrow: book must be available.

```json
{
  "borrowerName": "Ashmi",
  "borrowDate": "2026-05-01",
  "dueDate": "2026-05-15",
  "bookId": 1
}
```

### 12. Get All Loans — `GET /api/loans`

### 13. Get Loan by ID — `GET /api/loans/1`

### 14. Update Loan — `PUT /api/loans/1`

```json
{
  "borrowerName": "Ashmi Kumar",
  "borrowDate": "2026-05-01",
  "dueDate": "2026-05-20",
  "bookId": 1
}
```

### 15. Delete Loan — `DELETE /api/loans/1`

---

## Borrow & Return (business logic)

### 16. Borrow Book — `POST /api/loans/borrow/{bookId}`

Example: `POST http://localhost:8080/api/loans/borrow/1`

```json
{
  "borrowerName": "Rahul",
  "dueDate": "2026-05-10"
}
```

**What happens:**
- `borrowDate` = today (automatic)
- Book `available` becomes `false`
- New loan created with `returned: false`

**Error test:** Borrow same book again → `Book is not available for borrowing`

---

### 17. Return Book — `POST /api/loans/return/{loanId}`

Example: `POST http://localhost:8080/api/loans/return/1`

No request body.

**What happens:**
- `returned` = `true`
- Book `available` = `true`
- `returnDate` = today
- **Fine:** if return is after `dueDate` → `late days × 10` (see `library.fine.per-day` in properties)

**Example fine:**  
Due date: `2026-05-10`, Return date: `2026-05-13` → 3 late days → fine = **30**

---

## Sample success response

```json
{
  "message": "Book borrowed successfully",
  "data": {
    "id": 1,
    "borrowerName": "Rahul",
    "borrowDate": "2026-05-21",
    "dueDate": "2026-05-10",
    "returnDate": null,
    "fineAmount": 0,
    "returned": false,
    "bookId": 1,
    "bookTitle": "Harry Potter and the Philosopher's Stone"
  }
}
```

---

## Sample error responses

### Not found (404)

```json
{
  "message": "Author not found with id: 99",
  "data": null
}
```

### Book unavailable (400)

```json
{
  "message": "Book is not available for borrowing: Harry Potter...",
  "data": null
}
```

### Validation error (400)

```json
{
  "message": "Validation failed",
  "data": {
    "email": "Email must be valid"
  }
}
```

---

## Viva demo script (5 minutes)

1. POST author → show `id` in response  
2. POST book with `authorId`  
3. GET books → show `available: true`  
4. POST borrow → show `available: false` in GET books  
5. POST return → show `fineAmount` and `returned: true`  
6. Show `GlobalExceptionHandler` and `@Valid` in code briefly
