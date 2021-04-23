When a project is being sent back, the following standard response should be expected:

```js
{
    id: int,
    description: string,
    text: string
}
```

---

### `POST project`
Creates a new project for the specified team. Returns created project, or `404` if the team that the project is being
created for does not exist.

Request body:

```js
{
    title: string 
    description: string 
    teamId: int
}
```

---

### `GET project/{projectId}`
Returns project specified by `projectId`, or `404` if the project does not exist.

---

### `PATCH project/{projectId}`
Updates specified project with new values. Returns updated project, or `404` if project does not exist, or `400` if the
request body is not correct.

Request body:

```js
{
    title: string 
    description: string 
}
```

---

### `DELETE project/{projectId}`
Deletes and returns the project if it exists, or sends `404` if the project specified does not exist.

---

### `PATCH project/{projectId}/complete`
Completes and returns the project if it exists, or sends `404` if the project specified does not exist. Sends 
bad request if the project is already completed.
