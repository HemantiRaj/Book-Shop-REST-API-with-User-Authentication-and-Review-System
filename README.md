# Book Shop API

A RESTful API for a book shop with user authentication and book review functionality.

## Features

- Get all books in the shop
- Search books by ISBN, author, and title
- User registration and authentication
- Book review system (add, modify, delete)
- Async operations with callbacks and promises
- JWT-based authentication

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Start the Server

```bash
npm start
```

The server will start on `http://localhost:3000`

## API Endpoints

### Task 1: Get all books
**GET** `/api/books`

Returns all books available in the shop.

**Example:**
```bash
curl http://localhost:3000/api/books
```

### Task 2: Get book by ISBN
**GET** `/api/books/isbn/:isbn`

Returns a specific book by its ISBN.

**Example:**
```bash
curl http://localhost:3000/api/books/isbn/978-0-7475-3269-9
```

### Task 3: Get books by author
**GET** `/api/books/author/:author`

Returns all books by a specific author.

**Example:**
```bash
curl http://localhost:3000/api/books/author/J.K.%20Rowling
```

### Task 4: Get books by title
**GET** `/api/books/title/:title`

Returns all books matching a title search.

**Example:**
```bash
curl http://localhost:3000/api/books/title/Harry%20Potter
```

### Task 5: Get book reviews
**GET** `/api/books/:isbn/review`

Returns all reviews for a specific book.

**Example:**
```bash
curl http://localhost:3000/api/books/978-0-7475-3269-9/review
```

### Task 6: Register new user
**POST** `/api/register`

Register a new user account.

**Example:**
```bash
curl -X POST http://localhost:3000/api/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "email": "test@example.com",
    "password": "password123"
  }'
```

### Task 7: Login user
**POST** `/api/login`

Login with existing user credentials.

**Example:**
```bash
curl -X POST http://localhost:3000/api/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'
```

### Task 8: Add/modify book review
**POST** `/api/books/:isbn/review`

Add or modify a book review (requires authentication).

**Example:**
```bash
curl -X POST http://localhost:3000/api/books/978-0-7475-3269-9/review \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "rating": 5,
    "comment": "Excellent book! Highly recommended."
  }'
```

### Task 9: Delete book review
**DELETE** `/api/books/:isbn/review`

Delete a book review (requires authentication).

**Example:**
```bash
curl -X DELETE http://localhost:3000/api/books/978-0-7475-3269-9/review \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### Task 10: Get all books using async callback
**GET** `/api/books/async/callback`

Returns all books using an async callback function.

**Example:**
```bash
curl http://localhost:3000/api/books/async/callback
```

### Task 11: Search by ISBN using Promises
**GET** `/api/books/async/promise/isbn/:isbn`

Search for a book by ISBN using Promise-based approach.

**Example:**
```bash
curl http://localhost:3000/api/books/async/promise/isbn/978-0-7475-3269-9
```

### Task 12: Search by Author using async/await
**GET** `/api/books/async/author/:author`

Search for books by author using async/await.

**Example:**
```bash
curl http://localhost:3000/api/books/async/author/J.K.%20Rowling
```

### Task 13: Search by Title using async/await
**GET** `/api/books/async/title/:title`

Search for books by title using async/await.

**Example:**
```bash
curl http://localhost:3000/api/books/async/title/Harry%20Potter
```

## Testing with Postman

### Step-by-step testing guide:

1. **Start the server:**
   ```bash
   npm start
   ```

2. **Test Task 1 - Get all books:**
   - Method: GET
   - URL: `http://localhost:3000/api/books`
   - Take screenshot: `1-getallbooks.png`

3. **Test Task 2 - Get book by ISBN:**
   - Method: GET
   - URL: `http://localhost:3000/api/books/isbn/978-0-7475-3269-9`
   - Take screenshot: `2-getdetailsISBN.png`

4. **Test Task 3 - Get books by author:**
   - Method: GET
   - URL: `http://localhost:3000/api/books/author/J.K. Rowling`
   - Take screenshot: `3-getbooksbyauthor.png`

5. **Test Task 4 - Get books by title:**
   - Method: GET
   - URL: `http://localhost:3000/api/books/title/Harry Potter`
   - Take screenshot: `4-getbooksbytitle.png`

6. **Test Task 5 - Get book reviews:**
   - Method: GET
   - URL: `http://localhost:3000/api/books/978-0-7475-3269-9/review`
   - Take screenshot: `5-getbookreview.png`

7. **Test Task 6 - Register user:**
   - Method: POST
   - URL: `http://localhost:3000/api/register`
   - Headers: `Content-Type: application/json`
   - Body: 
     ```json
     {
       "username": "testuser",
       "email": "test@example.com",
       "password": "password123"
     }
     ```
   - Take screenshot: `6-register.png`

8. **Test Task 7 - Login user:**
   - Method: POST
   - URL: `http://localhost:3000/api/login`
   - Headers: `Content-Type: application/json`
   - Body:
     ```json
     {
       "email": "test@example.com",
       "password": "password123"
     }
     ```
   - **Save the JWT token from the response for Tasks 8 and 9**
   - Take screenshot: `7-login.png`

9. **Test Task 8 - Add book review:**
   - Method: POST
   - URL: `http://localhost:3000/api/books/978-0-7475-3269-9/review`
   - Headers: 
     - `Content-Type: application/json`
     - `Authorization: Bearer YOUR_JWT_TOKEN`
   - Body:
     ```json
     {
       "rating": 5,
       "comment": "Excellent book! Highly recommended."
     }
     ```
   - Take screenshot: `8-reviewadded.png`

10. **Test Task 9 - Delete book review:**
    - Method: DELETE
    - URL: `http://localhost:3000/api/books/978-0-7475-3269-9/review`
    - Headers: `Authorization: Bearer YOUR_JWT_TOKEN`
    - Take screenshot: `9-deletereview.png`

11. **Test Task 10 - Async callback:**
    - Method: GET
    - URL: `http://localhost:3000/api/books/async/callback`
    - Take screenshot: `10-asynccallback.png`

12. **Test Task 11 - Promise-based search:**
    - Method: GET
    - URL: `http://localhost:3000/api/books/async/promise/isbn/978-0-7475-3269-9`
    - Take screenshot: `11-promiseisbn.png`

13. **Test Task 12 - Async/await author search:**
    - Method: GET
    - URL: `http://localhost:3000/api/books/async/author/J.K. Rowling`
    - Take screenshot: `12-asyncauthor.png`

14. **Test Task 13 - Async/await title search:**
    - Method: GET
    - URL: `http://localhost:3000/api/books/async/title/Harry Potter`
    - Take screenshot: `13-asynctitle.png`

## Available Books

The API comes with 10 pre-loaded books:

1. Harry Potter and the Philosopher's Stone (ISBN: 978-0-7475-3269-9)
2. Harry Potter and the Chamber of Secrets (ISBN: 978-0-7475-3849-3)
3. Harry Potter and the Prisoner of Azkaban (ISBN: 978-0-7475-4215-5)
4. Harry Potter and the Goblet of Fire (ISBN: 978-0-7475-4624-5)
5. Harry Potter and the Order of the Phoenix (ISBN: 978-0-7475-5100-3)
6. Harry Potter and the Half-Blood Prince (ISBN: 978-0-7475-8108-6)
7. Harry Potter and the Deathly Hallows (ISBN: 978-0-7475-9105-4)
8. To Kill a Mockingbird (ISBN: 978-0-06-112008-4)
9. 1984 (ISBN: 978-0-14-028333-4)
10. The Great Gatsby (ISBN: 978-0-679-72369-1)

## Notes

- The API uses in-memory storage for simplicity
- JWT tokens expire after 24 hours
- All passwords are hashed using bcrypt
- The server includes CORS support for cross-origin requests
- Error handling is implemented for all endpoints 
