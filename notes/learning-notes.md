# Learning Notes: Web Application Basics

## How a web application works
The browser (client) sends a request, the server processes it (often using a database) and sends back a response.

## HTTP request and response
- Request: method, URL, headers, body
- Response: status code, headers, body
- Methods: GET (read), POST (create/send), PUT/PATCH (update), DELETE (remove)
- Status codes: 200 OK, 302 Redirect, 401 Unauthenticated, 403 Forbidden, 404 Not Found, 500 Server Error
- HTTPS encrypts this traffic using TLS

## Cookies
Small data stored by the browser and sent back to the site.
- HttpOnly: JavaScript cannot read it
- Secure: sent only over HTTPS
- SameSite: limits cross-site sending (helps against CSRF)

## Sessions
HTTP is stateless. After login, the server creates a session ID and usually stores it in a cookie to recognise the user.

## Authentication vs Authorization
- Authentication: who are you? (login)
- Authorization: what are you allowed to do? (permissions)
