**NOTE**: The returned object when returning teams shouldn't contain projects and users, 
as separate calls can be used for that. This will probably change soon.

When response is a team, expect the response to follow the following format:

```js
{
    id: int,
    name: string,
    text: string,
    projects: [
        {
            id: int,
            title: string,
            description: string,
            completed: boolean
        },
        {...},
    ],
    users: [
        {
            id: int,
            email: string,
            profile: {
                firstName: string,
                lastName: string,
                phone: string
            },
            companyId: int,
            teamId: int,
            admin: boolean
        },
        {...},
    ]
}
```

---

### `POST team`
Creates and returns a new team for specified company with the provided information. Returns `404` if the specified
company does not exist, `400` (bad request) if the request body is not correct.

Request body: 

```js 
{
    name: string,
    text: string,
    companyId: int
}
```

---

### `GET team/{teamId}`
Returns the team specified by the `teamId` or `404` if the specified team does not exist.

---

### `PATCH team/{teamId}/addUser/{userId}`
Adds a single user to the specified team. Returns the team the user was added to, or `404` if the team or user do not
exist, `401` if the user does not belong to the company the team belongs to.

---

### `PATCH team/{teamId}/addProject/{projectId}`
Adds a single project to the specified team. Returns the team that the project is being added to, or `404` if the team
or project do not exist.

Request Body:
```js
{
  name: string,
  description: string,
  projectId: int
}
```

---

### `GET team/{teamId}/users`
Returns a list of all active users in the specified team, empty list if there are no users in the team, or `404` if the
specified team does not exist.

---

### `GET team/{teamId}/projects`
Returns a list of all projects in the specified team, an empty list if team has no projects, or `404` if the specified
team does not exist.
