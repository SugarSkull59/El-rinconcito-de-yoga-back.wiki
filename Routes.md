Welcome to the Proyecto-03 wiki!
## API ROUTES
Please note that all routes in this API should be called with the `/api` prefix before the endpoint:
```
POST http://localhost:3000/api/auth/signup
```
### AUTHENTICATION ENDPOINTS
METHOD | URL                | What does it do
-------|--------------------|---------------------------------
POST   | `auth/signup`  | Create a new account
POST   | `auth/login`   | Authenticates a user

### ENDPOINTS (Rutas de backend)

METHOD | URL                     | What does it do
-------|-------------------------|---------------------------------
| GET  | /centers                | List of centers|
| GET  | /center/:id             | Information of a center|
| GET  | /product                | List of products|
| GET  | /products/:id           | Information of a product|

### ROUTES - FRONT
METHOD | URL                     | What does it do
-------|-------------------------|---------------------------------
| GET  | /home                   | Main page|
| GET  | /yoga                   | Yoga general information, benefits and types|
| GET  | /centers                | List of centers|
| GET  | /center/:id             | Information of a center|
| GET  | /product                | List of products|
| GET  | /products/:id           | Information of a product|

