# User-facing Routes

# `'/'`
## landing page
### Home landing page requesting the user ether sign up or log in
* `GET '/'`


# `'/login'`
## Login page
### This page displays a login form
* `GET '/login'`
* `POST '/login'`

# `'/signup'`
## Signup page
### This page displays a signup form
* `GET '/signup'`
* `POST '/signup'`

# `'/:id'`
## User main page that they will see once they are logged in
### this is the user main page
the top of the page will have a navigation bar.
Below the navigation bar will be the users information (ie: pic, level, health...)
Below the user information bar with display the users daily, tasks, and To Do's
The user will be able to check off completed tasks or delete created tasks and To Do's
The user will be able to increase and/or decrease the amount of times that they have done habit's.

* `GET '/users/int:id'`
* `PUT '/users/int:id'`

* `GET '/users/int:user_id/todos'`
* `POST '/users/int:user_id/todos'`
* `DELETE '/users/int:user_id/todos/int:todo_id'`
* `PUT '/users/int:user_id/todos/int:todo_id'`

* `GET '/habits'`
* `POST '/habits'`
* `DELETE '/habits/:id'`
* `PUT '/habits/:id'`
 
* `GET '/dailies'`
* `POST '/dailies'`
* `DELETE '/dailies/int:id'`
* `PUT '/dailies/int:id'`
