Welcome to the Proyecto-03 wiki!
## API ROUTES
Please note that all routes in this API should be called with the `/api` prefix before the endpoint:
```
POST http://localhost:3000/api/auth/signup
```
### AUTHENTICATION ENDPOINTS
METHOD | URL                | What does it do
-------|--------------------|---------------------------------
POST   | `auth/signup`      | Create a new account
POST   | `auth/login`       | Authenticates a user

### ENDPOINTS 

METHOD | URL                             | What does it do
-------|-------------------------------- |---------------------------------
| GET  | /centers                        | List of centers|
| GET  | /centers/:centerId              | Information of a center|
| GET  | /centers/:centerId/opinions     | Opinions of a center|
| POST | /centers/:centerId/opinions     | Add an opinion |




METHOD    | URL                                    | What does it do
-------   |----------------------------------------|---------------------------------
| GET     | users/:userId/                         | User's information|
| PUT     | users/:userId                          | Update user's information |
| DELETE  | users/:userId                          | Delete an user|
| GET     | users/:userId/favourite                | See the favourite center of an user|
| POST    | users/:userId/favourites               | Add a favourite center|
| DELETE  | users/:userId/favourites/:centerId     | Delete a favourite center|

