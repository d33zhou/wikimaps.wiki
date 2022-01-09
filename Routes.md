# Main
* `GET /` --home page/info

***

# Maps
* `GET /maps` --list of maps page
* `GET /maps/create` --create a new map page
* `GET /maps/:id` --specific map with points (add points from this page)
* `POST /maps/:id` --create a new map, update to database

***

# Users
* `GET /users/favourites` --list of user's favourite maps
* `GET /users/contributions` --list of user's contributions
* `GET /users/login` --user login
* `GET /users/logout` --user logout
* `GET /users/register` --user registration page
* `POST /users/login` --user login authentication
* `POST /users/register` --new user registration