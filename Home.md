API call example

# API Call: Get User Data

**Endpoint**: `GET https://api.example.com/users/{id}`

**Headers**:
- `Authorization: Bearer <token>`
- `Content-Type: application/json`

**Example Request**:
```bash
curl -X GET "https://api.example.com/users/123" \
-H "Authorization: Bearer your_token_here" \
-H "Content-Type: application/json"

{
  "id": 123,
  "name": "John Doe",
  "email": "john.doe@example.com"
}


### 2. **Embed Code Snippets**
You can use Markdown code blocks to embed snippets for programming languages or tools (like cURL) to demonstrate how to make API calls.

### 3. **Link to Executable Tools**
If you want users to test the API, you can link to external tools like [Postman](https://www.postman.com/) or include links to executable API test environments like Swagger or OpenAPI documentation.

### 4. **Automating API Examples**
If you want real-time updates or interactive API documentation, consider integrating tools like:
- **Swagger/OpenAPI**: Host the documentation on a public URL and link it in the Wiki.
- **GitHub Pages**: Use GitHub Pages to serve interactive documentation with tools like Redoc or Swagger UI.

While GitHub Wiki itself doesn't support executing API calls directly, it is a great place to document and describe them.
