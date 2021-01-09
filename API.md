-   [🔐 Authentication (Account)](#-authentication-account)
    - [Register (Post)](#register-post),
    - [Login (Post)](#login-post)
    - [VerifyCSRF (Get)](#verifycsrf-post)
    - [Logout (Delete)](#logout-delete)

## 🔐 Authentication (Account)

### Register _(Post)_

URL:
``
http://localhost:8000/account/register
``

Saves data user to the database.

**Body params:**
- **name** _(String)_ - Display name
- **email** _(String)_ - Email address
- **password** _(String)_ - Password

**Return JSON:**
```
{
  message: "Created account success!",
  id_member: "5fec6fe275cb8e49ac7ec289"
}
```

***
### Login _(Post)_

URL:
``
http://localhost:8000/account/login
``

Creates CSRF key for the user.

**Body params:**
- **email** _(String)_ - Email address
- **password** _(String)_ - Password

**Return JSON:**
```
{
  message: "Logged in!",
  member: {
    date: "2020-12-30T12:17:38.724Z"
    email: "admin@admin.pl"
    group_id: 3
    name: "aXen"
    password: "$2b$10$rGCMlutBt2vrM/0mZzjcbeKGcBSc65n0S7f9gCja81Ic1au3oL9wq"
    __v: 0
    _id: "5fec6fe275cb8e49ac7ec289"
  },
  CSRF_token: "eyJhbGciOisIUzI1NiIsInR5cfI6IkpXVCJ9.eyJfaWQiOiI1ZmVjNmZlMjc1Y2I4ZTQ5YWM3ZWMyODkiLCJpsXQiOjE2MDk4NzA0MjZ9.DueYhqTIdG7ebUx7NoTsLnpVUWIRt9DvPPmAdbLHQY0"
}
```

***
### VerifyCSRF _(Post)_

URL:
``
http://localhost:8000/account/verifyCSRF
``

Validates the CSRF key against in the database.

**Header params:**
- **CSRF_Token** _(String)_ - CSRF Key

**Return JSON:**
```
{
  message: "CSRF Token is correct!",
  member: {
    date: "2020-12-30T12:17:38.724Z"
    email: "admin@admin.pl"
    group_id: 3
    name: "aXen"
    password: "$2b$10$rGCMlutBt2vrM/0mZzjcbeKGcBSc65n0S7f9gCja81Ic1au3oL9wq"
    __v: 0
    _id: "5fec6fe275cb8e49ac7ec289"
  }
}
```

***
### Logout _(Delete)_

URL:
``
http://localhost:8000/account/logout
``

Deletes the CSRF key from the database.

**Header params:**
- **CSRF_Token** _(String)_ - CSRF Key

**Return JSON:**
```
{
  message: 'Successfully logout.'
}
```