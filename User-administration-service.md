This service allows to manage users, add new ones, getting information about them, etc

# Usage
You can check working of our service by launching local server. There are some REST API endpoints, which allows to use this service. You can launch local server by

`python 3 -m uvicorn main:app --reload`

 try out endpoins in your browser on http://127.0.0.1:8000/docs

# Users database
Now users are saved in usual python dictionary. In the future we will create a real database by Mongo.

# Types
## UserMeta
Contains meta information about user:
- email
- identifier
- name
- birth date

# Methods

## Adding users
New user can be added to database by function:

`def add_user(email: str, password: str, name: str, birth_date: date) -> Tuple[bool, str]:`

It checks if the email is correct and free. Also password and name must be not empty and birth year must be less than current.
Returns `[True, "User added"]` if all conditions are met, otherwise returns `[False, <Error string>]`.

## Authorization
User can be authorized by function:

`def authorization(email: str, password: str) -> Tuple[bool, str]:`

It checks if the email is in database and password is correct. Returns `[True, "Ok"]` if success, `[False, "Incorrect email or password"]` otherwise.

## Getting user's profile
User's profile can be gotten by function:

`def get_meta_by_mail(email: str) -> Optional[UserMeta]:`

If database contains user with those email, function returns [UserMeta](#usermeta) class, otherwise -- returns `None`.
