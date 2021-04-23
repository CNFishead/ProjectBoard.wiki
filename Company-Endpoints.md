When a company is being sent back, the following standard response should be expected:

```js
{
    id: int,
    name: string,
    description: string
}
```

---

### `GET company`
Returns a list of the companies in the database, an empty list if there are no companies.

---

### `GET company/{companyId}`
Returns the company specified by `companyId`if it exists, `404` if there is no company with that ID in the database.

---

### `GET company/{companyId}/users`
Returns a list of users in the company, an empty list if company has no users, or `404` if there is no company with
the requested ID in the database.

---

### `GET company/{companyId}/admins`
Returns a list of the company's admins, an empty list if company has no admins, or `404` if there is no company with 
the requested ID in the database.

---

### `GET company/{companyId}/teams`
Returns a list of teams if they exist, empty list if company has no teams, `404` if company does not exist in the
database.

_Simplify this so that it doesn't send projects and users back, frontend can request that separately_

```js
{
    {
        id: int,
        name: string,
        text: string
        projects: [
            {
                id: int,
                title: string,
                description: string,
                completed: boolean
            },
            {...}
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
            {...}
        ]
    },
    {...}
}
```

---

### `GET company/{companyId}/projects`
Returns a list of company projects, empty list if no projects exist, or `404` if company doesn't exist in the database.

---

### `PATCH company/{companyId}`
Returns updated company specified by `companyId` or `404` if company is not found, or `400` if request body was
incorrect.

Request body: 

```js
{
    name: string,
    description: string
}
```