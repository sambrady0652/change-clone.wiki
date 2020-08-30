# Routes

## API Routes

| Route                    | Method | Description                           |
| ------------------------ | ------ | ------------------------------------- |
| /users                   | POST   | User sign up action                   |
| /users/:id               | GET    | User page                             |
|                          | PATCH  | Editing user details                  |
|                          | DELETE | Deleting your account                 |
| /users/signin            | POST   | Sign in                               |
| /pettions                | GET    | List all petitions, filter from there |
|                          | POST   | Create a new petition                 |
| petitions/:id            | GET    | Show petition details                 |
|                          | PATCH  | Edit petition details                 |
|                          | DELETE | Delete petition                       |
| petitions/:id/comments   | GET    | Load the comments on a petition       |
|                          | POST   | Add a comment to a petition           |
| comments/:id             | DELETE | Delete a comment                      |
| petitions/:id/signatures | GET    | List the signatures on a petition     |
|                          | POST   | Sign a petition                       |
| petitions/:id/updates    | GET    | Get all the updates for a petition    |
|                          | POST   | Create an update for a petition       |
| updates/:id              | GET    | Read a petition update                |
|                          | PATCH  | Edit a petition update                |
|                          | DELETE | Delete an update                      |
| update/:id/comments      | GET    | Load the comments on an update        |
|                          | POST   | Add a comment to an update            |

## Front End Routes

| Route                         | Description                                                                                             |
| ----------------------------- | ------------------------------------------------------------------------------------------------------- |
| /                             | Home page, list featured petitions and victories                                                        |
| /start-a-petition             | Form for creating a petition                                                                            |
| /u/me                         | Current User's page containing the petitions the user has created and the petitions the user has signed |
| /u/:userid/edit               | User profile edit page
| /petitions                    | List Featured, Popular, Recent petitions as well as victories                                           |
| /search                       | Search for petitions                                                                                    |
| /p/:petition-name             | Petition page, includes signature form, comments, petition details and link to updates                  |
| /p/:petition-name/u/:updateid | Details for a petition update, includes comments                                                        |
