## MVP EndPoints:

# Frontend Routes:

| Method         | Path                     | Purpose              |
|---             |---                       |---                   |
| Get            | /                        |  Home Page           |
| Get            | /users/signup            |  Sign-Up Form        |
| Get            | /users/login             |  User Login Form     |
| Get            | /quizzes/<quizId>        |  View Quiz           |
| Get            | /visualizations          |  View Algo Visualizations |

# Backend Routes:
| Method         | Path                     | Purpose              |
|---             |---                       |---                   |
| Post           | /api/users                   |  Create User Account |
| Post           | /api/users/login             |  Authenticate User   |
| Post           | /api/quizzes                 |  Create New Quiz |
| Put            | /api/quizzes/<quizId>        |  Edit Quiz |
| DELETE         | /api/quizzes/<quizId>        |  Delete Quiz |
| Post           | /api/quizzes/submit          |  Submit a Quiz |
