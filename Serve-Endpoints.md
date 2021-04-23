Endpoints related to user login and changing password.

### `GET /login`
Returns the user if credentials match, or `401` (not authorized) error if credentials do not match or user does not
exist.

Request body:

```js
{
    email: string,
    password: string
}
```

---

### `PATCH /changePassword`
Changes password to the new one specified in the request body, or returns `401` (not authorized) if the credentials do
not match. `404` if no user with the specified email exists. Returns the user if successful.

Request body:

```js
{
    email: string,
    password: string,
    newPassword: string,
}
```