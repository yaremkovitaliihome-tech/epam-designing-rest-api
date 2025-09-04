# Catalogue → Library (Books, Authors, Categories, BookItems)

## Functional requirements
- Authors: can add, edit, delete, view list.
- Categories: can add, edit, delete, view list.
- Books: create, edit, delete, view; a book has author(s) and categories.
- Book items (BookItem): each has a status available | checked_out.
- Search and filters: find books by title, author, category, status.
- Pagination and sorting: for long lists (books, authors, categories).

## Non-functional requirements
- Access: API with JWT token (to verify that the user is logged in).
- Performance: GET responses ≤ 200 ms (reasonable for a learning example).
- Reliability: return meaningful codes on errors (404, 400, etc.).
- Caching: GET requests can be cached for a short time.
- Versioning: all endpoints under /v1.
- Documentation: API described in OpenAPI (yaml/json).

---

## Model description

```json
{
  "Author": {
    "type": "object",
    "required": ["id", "fullName"],
    "properties": {
      "id": { "type": "string", "format": "uuid" },
      "fullName": { "type": "string" },
      "birthYear": { "type": "integer" },
      "deathYear": { "type": "integer" }
    }
  },

  "Category": {
    "type": "object",
    "required": ["id", "name"],
    "properties": {
      "id": { "type": "string", "format": "uuid" },
      "name": { "type": "string" },
      "parentId": { "type": ["string", "null"], "format": "uuid" }
    }
  },

  "Book": {
    "type": "object",
    "required": ["id", "title"],
    "properties": {
      "id": { "type": "string", "format": "uuid" },
      "title": { "type": "string" },
      "isbn": { "type": "string" },
      "publicationYear": { "type": "integer" },
      "language": { "type": "string" },
      "description": { "type": "string" },
      "authorIds": {
        "type": "array",
        "items": { "type": "string", "format": "uuid" }
      },
      "categoryIds": {
        "type": "array",
        "items": { "type": "string", "format": "uuid" }
      }
    }
  },

  "BookItem": {
    "type": "object",
    "required": ["id", "bookId", "inventoryCode", "status"],
    "properties": {
      "id": { "type": "string", "format": "uuid" },
      "bookId": { "type": "string", "format": "uuid" },
      "inventoryCode": { "type": "string" },
      "status": {
        "type": "string",
        "enum": ["available", "checked_out"]
      },
      "location": { "type": "string" }
    }
  }
}
```

---

## Operations Description

### Conventions
- Base path: /v1  
- Authentication: Authorization: Bearer <JWT>  
- Content type: Content-Type: application/json, Accept: application/json  
- Error format: RFC 7807 (application/problem+json)  
- Pagination: cursor-based with page[size] (≤200), page[after]; responses include Link header and page object  
- Caching: ETag, Last-Modified, and Cache-Control headers on GET requests; mutation endpoints invalidate cached entries  
- RMM level: Level 2 (resources + methods + status codes). Optional HATEOAS via _links  

### Authors
**GET /v1/authors**  
- Purpose: Retrieve list of authors with filters and pagination  
- Query params: filter[name], sort=name|-name, page[size], page[after]  
- Response codes: 200, 304, 401, 403  
- Response headers: ETag, Last-Modified, Cache-Control, Link  

```json
{
  "data": [
    { "id": "a1", "fullName": "Robert C. Martin" },
    { "id": "a2", "fullName": "Eric Evans" }
  ],
  "page": { "size": 2, "nextCursor": "cur_abc" }
}
```

**POST /v1/authors**  
- Purpose: Create a new author  
- Request body:
```json
{ "fullName": "Robert C. Martin", "birthYear": 1952 }
```
- Response codes: 201 (+Location), 400, 401, 403, 409  

**Other operations**  
- GET /v1/authors/{id} — 200/304, 401, 403, 404  
- PATCH /v1/authors/{id} — 200, 400, 401, 403, 404, 409  
- DELETE /v1/authors/{id} — 204, 401, 403, 404  

### Categories
**GET /v1/categories**  
- Purpose: Retrieve list of categories (supports hierarchy)  
- Query params: filter[parentId], filter[name], sort=name|-name, page[size], page[after]  
- Response codes: 200, 304, 401, 403  

**POST /v1/categories**  
- Request body:
```json
{ "name": "Software", "parentId": null }
```
- Response codes: 201, 400, 401, 403, 409  

**Other operations**  
- GET /v1/categories/{id} — 200/304, 401, 403, 404  
- PATCH /v1/categories/{id} — 200, 400, 401, 403, 404, 409  
- DELETE /v1/categories/{id} — 204, 401, 403, 404  

### Books
**GET /v1/books**  
- Purpose: Retrieve list of books with filters, search, and pagination  
- Query params: filter[authorId], filter[categoryId], filter[language], filter[year], search; sort=title|-title|publicationYear|-publicationYear; page[size], page[after]  
- Response codes: 200, 304, 401, 403  
- Response headers: ETag, Last-Modified, Cache-Control, Link  

```json
{
  "data": [
    { "id": "b1", "title": "Clean Architecture", "authorIds": ["a1"], "categoryIds": ["c1"], "language": "en", "publicationYear": 2017 },
    { "id": "b2", "title": "Domain-Driven Design", "authorIds": ["a2"], "categoryIds": ["c1","c2"], "language": "en", "publicationYear": 2003 }
  ],
  "page": { "size": 2, "nextCursor": "cur_xyz" }
}
```

**POST /v1/books**  
- Purpose: Create a new book  
- Request body:
```json
{
  "title": "Clean Architecture",
  "isbn": "9780134494166",
  "publicationYear": 2017,
  "language": "en",
  "description": "Optional description",
  "authorIds": ["a1"],
  "categoryIds": ["c1"]
}
```
- Response codes: 201 (+Location), 400, 401, 403, 409 (duplicate ISBN), 422 (validation error)  

**Other operations**  
- GET /v1/books/{id} — 200/304, 401, 403, 404  
- PATCH /v1/books/{id} — 200, 400, 401, 403, 404, 409, 422  
- DELETE /v1/books/{id} — 204, 401, 403, 404  
- Optional: GET /v1/books/{id}/items — list BookItems for one book (filter by status)  

### BookItems
**GET /v1/book-items**  
- Purpose: Retrieve list of inventory items  
- Query params: filter[bookId], filter[status], sort=inventoryCode|-inventoryCode, page[size], page[after]  
- Caching: short TTL (frequent updates)  
- Response codes: 200, 304, 401, 403  

```json
{
  "data": [
    { "id": "i1", "bookId": "b1", "inventoryCode": "INV-001", "status": "available", "location": "Shelf A3" },
    { "id": "i2", "bookId": "b1", "inventoryCode": "INV-002", "status": "checked_out" }
  ],
  "page": { "size": 2, "nextCursor": "cur_items" }
}
```

**POST /v1/book-items**  
- Request body:
```json
{ "bookId": "b1", "inventoryCode": "INV-003", "status": "available", "location": "Shelf A1" }
```
- Response codes: 201, 400, 401, 403, 409 (duplicate inventoryCode)  

**Other operations**  
- GET /v1/book-items/{id} — 200/304, 401, 403, 404  
- PATCH /v1/book-items/{id} — update status or location; 200, 400, 401, 403, 404, 409  
- DELETE /v1/book-items/{id} — 204, 401, 403, 404  

---

## Common Status Codes
- 200 OK — successful GET/PATCH  
- 201 Created — successful POST (+Location header)  
- 204 No Content — successful DELETE  
- 304 Not Modified — conditional GET with If-None-Match/If-Modified-Since  
- 400 Bad Request — invalid JSON or parameters  
- 401 Unauthorized — missing or invalid token  
- 403 Forbidden — token valid, insufficient rights  
- 404 Not Found — resource missing  
- 409 Conflict — uniqueness constraint violation (isbn, inventoryCode)  
- 422 Unprocessable Entity — semantic validation error (invalid ISBN, etc.)  
- 429 Too Many Requests — rate limit exceeded  

---

## Meaningful Status Codes
### Success codes
- 200 OK — Returned by successful GET (item or list) and PATCH operations.  
- 201 Created — Returned by successful POST (resource created). The response includes the created entity and a Location header pointing to /v1/<resource>/<id>.  
- 204 No Content — Returned by successful DELETE when the resource is removed.  
- 304 Not Modified — Returned for conditional GET when If-None-Match or If-Modified-Since indicates no changes (ETag/Last-Modified supported).  

### Client error codes
- 400 Bad Request — Malformed JSON, invalid field types, or unsupported query parameters (e.g., non-integer page[size]).  
- 401 Unauthorized — Missing or invalid Authorization: Bearer <JWT>; response includes WWW-Authenticate: Bearer with error details.  
- 403 Forbidden — JWT is valid but lacks required scope/permissions (e.g., attempting POST /v1/books without books:write).  
- 404 Not Found — Resource does not exist (e.g., GET /v1/books/{id} with unknown id).  
- 409 Conflict — Uniqueness or state conflict:  
  - Duplicate isbn on POST /v1/books.  
  - Duplicate inventoryCode on POST /v1/book-items.  
  - Concurrent update conflict on PATCH (optional ETag precondition).  
- 422 Unprocessable Entity — Semantic validation failed (e.g., invalid ISBN format, unknown authorIds/categoryIds, enum status not allowed).  
- 429 Too Many Requests — Rate limit exceeded; response includes X-RateLimit-* headers.  

### Server error codes
- 500 Internal Server Error — Unexpected server error (masked internal details).  
- 503 Service Unavailable — Temporary outage or dependency failure; clients should retry with backoff.  

### Per-operation mapping
- Lists (GET /v1/<resource>) → 200 / 304 / 401 / 403  
- Item read (GET /v1/<resource>/{id}) → 200 / 304 / 401 / 403 / 404  
- Create (POST /v1/<resource>) → 201 / 400 / 401 / 403 / 409 / 422  
- Update (PATCH /v1/<resource>/{id}) → 200 / 400 / 401 / 403 / 404 / 409 / 422  
- Delete (DELETE /v1/<resource>/{id}) → 204 / 401 / 403 / 404  

### Authentication error semantics
- 401 is used only when the client is not authenticated (missing/invalid token).  
- 403 is used when authenticated but not authorized (insufficient scopes/roles).  
- Authentication/authorization errors never return 400.  

### Conditional requests & caching
- For GET endpoints, clients may send If-None-Match or If-Modified-Since.  
  - If unchanged → 304 Not Modified with no body.  
  - If changed → 200 OK with updated entity and ETag/Last-Modified.  
- Mutation endpoints are non-cacheable and invalidate relevant ETags.  

---

## Authentication
The API requires authentication for all endpoints except /health.  
The chosen mechanism is Bearer JWT (JSON Web Token) passed in the Authorization header.  

### Request format
```
Authorization: Bearer <token>
```

### JWT structure
- sub — subject (user identifier, UUID)  
- exp — expiration time (Unix timestamp)  
- iat — issued-at timestamp  
- scope — optional list of permissions, e.g. books:read books:write  

Tokens are signed using a server-side secret (HS256) or public/private key pair (RS256).  

### Error handling
- 401 Unauthorized → missing, expired, or invalid token  
- 403 Forbidden → valid token but insufficient scope  

Example response header:  
```
WWW-Authenticate: Bearer error="invalid_token", error_description="The access token is invalid or expired"
```

---

## Pagination
### Request parameters
- page[size] — maximum number of items to return (default 20, maximum 200).  
- page[after] — opaque cursor returned from the previous response, indicating where the next page should start.  

### Response format
- Body: includes a page object with the current size and the cursor for the next page.  
- Headers: include a Link header with a relation to the next page.  

### Example
**Request:**
```
GET /v1/books?page[size]=2&page[after]=cur_abc123
```

**Response:**
```json
{
  "data": [
    { "id": "b1", "title": "Clean Architecture" },
    { "id": "b2", "title": "Domain-Driven Design" }
  ],
  "page": { "size": 2, "nextCursor": "cur_xyz456" }
}
```

**Response headers:**
```
Link: </v1/books?page[size]=2&page[after]=cur_xyz456>; rel="next"
```

### Behavior
- If no page[after] is provided, the first page is returned.  
- If no more results are available, the Link header and nextCursor are omitted.  
- Pagination is consistent across all list endpoints (/authors, /categories, /books, /book-items).  

---

## Caching
### GET requests
- **Entity endpoints** (/v1/books/{id}, /v1/authors/{id}, etc.):  
  - Include ETag and Last-Modified headers.  
  - Responses use Cache-Control: private, max-age=300.  
  - Clients may send If-None-Match or If-Modified-Since; if unchanged → 304 Not Modified.  

- **Collection endpoints** (/v1/books, /v1/authors, etc.):  
  - Include ETag and Last-Modified.  
  - Responses use shorter caching: Cache-Control: private, max-age=60, must-revalidate.  
  - Conditional requests return 304 Not Modified when data is unchanged.  

- **BookItems** (/v1/book-items):  
  - Status changes frequently; cache lifetime is very short.  
  - Example: Cache-Control: private, max-age=30.  

### Mutation requests
- POST, PATCH, and DELETE are not cacheable.  
- These operations invalidate or update relevant cached resources.  
