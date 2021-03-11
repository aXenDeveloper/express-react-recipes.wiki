- [Authentication (Account)](#authentication-account)
  - [🔑 Register (Post)](#-register-post),
  - [🔓 Login (Post)](#-login-post)
  - [🛂 VerifyCSRF (Get)](#-verifycsrf-post)
  - [🔐 Logout (Delete)](#-logout-delete)
- [Recipes](#recipes)
  - [➕ Add (Post)](#-add-post)
  - [🖊 Edit (Patch)](#-edit-patch)
  - [🗑 Delete (Delete)](#-delete-delete)
  - [📕 Recipe Item (Get)](#-recipe-item-get)
  - [📂 Recipe Array (Get)](#-recipe-array-get)
  - [Upload file (Post) 💾](#upload-file-post-)



## Authentication (Account)

### 🔑 Register _(Post)_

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
### 🔓 Login _(Post)_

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
### 🛂 VerifyCSRF _(Post)_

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
### 🔐 Logout _(Delete)_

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

## Recipes
### ➕ Add _(Post)_

URL:
``
http://localhost:8000/recipes/add
``

Saves recipes in the database.

**Header params:**
- **CSRF_Token** _(String)_ - CSRF Key

**Body params _(from-data)_:**
- **title** _(String)_ - Title
- **category** _(String)_ - Category
- **description** _(String)_ - Description from CKEditor
- **ingredients** _(String)_ - Ingredients list _(The script itself converts string to array)_
- **productImage** _(File)_ - Graphics

**Return JSON:**
```
{
  message: "The recipe has been added!",
  recipe_id: "5ff48639695df34368df9fde"
}
```

***
### 🖊 Edit _(Patch)_

URL:
``
http://localhost:8000/recipes/edit?id={id recipe}
``

Update recipes in the database.

**Header params:**
- **CSRF_Token** _(String)_ - CSRF Key

**Body params _(from-data)_:**
- **title** _(String)_ - Title
- **category** _(String)_ - Category
- **description** _(String)_ - Description from CKEditor
- **ingredients** _(String)_ - Ingredients list _(The script itself converts string to array)_

**Return JSON:**
```
{
  message: 'Edit success!',
  recipe: {
    category: "breakfast",
    date: "2021-01-11T10:39:58.324Z",
    description: "<p>test</p>",
    image_url: "2021-01-11T10_48_15.834Z453456.jpg",
    ingredients: "[{"id":"ingredient-kjsg0h11","text":"sdfsdf"}]",
    member_id: "5fec6fe275cb8e49ac7ec289",
    member_name: "aXen",
    title: "test",
    _id: "5ffc2ceff1910b2598b70582"
  }
}
```

***
### 🗑 Delete _(Delete)_

URL:
``
http://localhost:8000/recipes/delete?id={id recipe}
``

Delete recipes in the database.

**Header params:**
- **CSRF_Token** _(String)_ - CSRF Key

**Return JSON:**
```
{
  message: 'Successfully deleted!',
}
```

***
### 📕 Recipe Item _(Get)_

URL:
``
http://localhost:8000/recipes/item?id={id recipe}
``

Show item recipe by ID in the database.


**Return JSON:**
```
{
  recipe: {
    category: "breakfast",
    date: "2021-01-11T10:39:58.324Z",
    description: "<p>test</p>",
    image_url: "2021-01-11T10_48_15.834Z453456.jpg",
    ingredients: "[{"id":"ingredient-kjsg0h11","text":"sdfsdf"}]",
    member_id: "5fec6fe275cb8e49ac7ec289",
    member_name: "aXen",
    title: "test",
    _id: "5ffc2ceff1910b2598b70582"
  }
}
```

***
### 📂 Recipe Array _(Get)_

URL:
``
http://localhost:8000/recipes/
``

Show items array recipes in the database.

***
### Upload file (Post) 💾
URL:
``
http://localhost:8000/recipes/upload-image?csrf=${tokenCSRF}
``

Upload file by using CSRF key.