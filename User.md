When a user is being sent back, the following standard response should be expected:

```js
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
    created: timestamp,
    updated: timestamp,
    role: {
        id: int,
        name: string
    }
}
```

---

### `GET /user`
Returns a list of all users in the database, or empty list if there are none.

---

### `POST /user`
Creates a single user. Returns created user if successful or `400` (bad request) error if user with the same email already exists or if the
request body was missing values. Returns `404` if the specified `companyId` does not belong to any company in the
database.

Request body: 

```js
{
    credentials: {
        email: string,
        password: string
    },
    profile: {
        firstName: string,
        lastName: string,
        phone: string
    },
    companyId: int
}
```

---

### `GET user/{userId}`
Gets a single user by `userId`. Returns user if found, otherwise returns a `404` error.

---

### `PATCH user/{userId}`
Updates a single user by `userId`. Fields `firstName`, `lastName`, and `phone` must be provided, even if they are not
all changed. Returns updated user if successful, `404` error if user does not exist or is deleted, `400` if request
body does not meet specifications.

Request body: 

```js
{
    profile: {
        firstName: string,
        lastName: string,
        phone: string
    }
}
```

---

### `DELETE user/{userId}`
Deletes a single user by `userId`. Returns deleted user if successful, or `404` error if user does not exist or
was already deleted.