## Create/Manage User
Create and manage users, including the ability to import contacts into the platform. If a contact already exists, the existing contact will be updated. We will not update a user's email address and we will not overwrite the unsubscribe/GDPR opt out with an import.

| Route | | Description |
|:----- |-|:----------- |
| **/users** | _(GET)_ | Pull a list of users. |
| **/users/import** | _(POST)_ | Import users from a CSV or JSON object. |
| **/users/export** | _(GET)_ | Export users into a CSV or JSON object. |
| **/user/{id}** | _(GET)_ | Pull a user from a user id or email address. |
| **/user/{id}** | _(POST)_ | Update a user. |
| **/user/{id}/password/request** | _(POST)_ | Request a password request through email. |
| **/user/{id}/password/reset** | _(GET)_ | Check a password reset request (user clicked on link) |
| **/user/{id}/password/reset** | _(POST)_ | Attempt to reset a password |
| **/user/check** | _(GET)_ | Check if a user is logged in with the token |
| **/user/create** | _(POST)_ | Create a user in a single step |
| **/user/create/username** | _(POST)_ | Create all pieces of a user except the password. Return an encryption token for the password. |
| **/user/create/password** | _(POST)_ | Create a password for a new user |

## User Login/Logout
Log a user into our out of a session. A user id is associated with an API token when a user is successfully logged into the API. There's two ways to login a user to the API, a one step and two step process. The two step process allows us to send a password to the server with one-way encryption.

| Route | | Description |
|:----- |-|:----------- |
| **/user/login** | _(POST)_ | Attempt to login a user in one step |
| **/user/login/username** | _(POST)_ | Attempt to login a user with a username (email address), return a token to encrypt the password 
| **/user/login/password** | _(POST)_ | Attempt to login with the password and encrypted token |
| **/user/login/verification** | _(POST)_ | If 2-step verification is turned on, a user receives a verification token by email or text. Return the verification token in this step to verify the login attempt.  |
| **/user/logout** | _(GET)_ | Logout current user |
| **/user/logout/all** | _(GET)_ | Log the current user out of all sessions |
| **/user/{id}/logout** | _(GET)_ | Log a user out of all sessions |

## Verify User
Users provide the API with various means to contact them. These routes allow use to verify email addresses and phone numbers.

| Route | | Description |
|:----- |-|:----------- |
| **/user/verify/email** | _(GET)_ | Send the email address a verification link. |
| **/user/verify/email** | _(POST)_ | Verify a user's email address from a link. |
| **/user/verify/phone** | _(GET)_ | Text a verification code or link to a phone number. |
| **/user/verify/phone** | _(POST)_ | Verify a phone number from a link. |

## Load User Data on the Site
| Route | | Description |
|:----- |-|:----------- |
| **/user/load** | _(GET)_ | Load user data on the website. |
| **/user/load/dashboard** | _(GET)_ | Load user data on dashboard pages. |

## User's Account
| Route | | Description |
|:----- |-|:----------- |
| **/user/accounts** | _(GET)_ | Load all available user accounts. |
| **/user/account/{id}** | _(GET)_ | Load data for the selected user account. |

## View and Manage Account
| Route | | Description |
|:----- |-|:----------- |
| **/account/{id}** | _(GET)_ | Load data for the account. |
| **/account/{id}** | _(POST)_ | Update an account. |
| **/account/{id}/deactivate** | _(GET)_ | Deactivate an account. |
| **/account/{id}/delete** | _(GET)_ | Delete an account. |
| **/account/{id}/users** | _(GET)_ | All users with access to the account. |
| **/account/{id}/user/{user_id}** | _(GET)_ | View permissions for a specific user on an account. |

## Manage Account Permissions
| Route | | Description |
|:----- |-|:----------- |
| **/account/permissions** | _(GET)_ | Show all permissions available |
| **/account/permission** | _(POST)_ | Create a new account permission |
| **/account/permission/{id}/deactivate** | _(GET)_ | Deactivate a Permission |
| **/account/permission/{id}/delete** | _(GET)_ | Delete a Permission |
| **/account/permission/{id or slug}** | _(GET)_ | Pull details for an account permission |
| **/account/permission/{id or slug}** | _(POST)_ | Update an account permission |
| **/account/permission/{id or slug}/users** | _(GET)_ | Show all users of a permission |
| **/account/permission/{id or slug}/user/{id or email}** | _(POST)_ | Add or remove a user from a permission |
| **/account/permissions/groups** | _(GET)_ | Show all permissions groups available |
| **/account/permissions/group** | _(POST)_ | Create a new permission group |
| **/account/permissions/group/{id}** | _(GET)_ | Show details of a permission group including all permissions |
| **/account/permissions/group/{id}/deactivate** | _(GET)_ | Deactivate a group |
| **/account/permissions/group/{id}/delete** | _(GET)_ | Delete a group |
| **/account/permissions/group/{id}/permission** | _(POST)_ | Add or remove permission/s from a group |
| **/account/permissions/group/{id}/users** | _(GET)_ | Show all users in a permission group |
| **/account/permissions/group/{id}/user** | _(POST)_ | Add or remove a user from a group |

## Manage Roles
| Route | | Description |
|:----- |-|:----------- |
| **/user/roles** | _(GET)_ | Show all roles in the platform. |
| **/user/role** | _(POST)_ | Create a new role |
| **/user/role/{id}** | _(GET)_ | Show all details about a single role |
| **/user/role/{id}** | _(POST)_ | Update a single role |
| **/user/{id}/roles** | _(GET)_ | Show all roles for a user |
| **/user/{id}/roles** | _(POST)_ | Update roles for a user |
| **/user/role/{id}/users** | _(GET)_ | Show all users with a specific role |
| **/user/role/{id}/users** | _(POST)_ | Add multiple users to a role |
| **/user/roles/groups** | _(GET)_ | Show all role groups |
| **/user/roles/group** | _(POST)_ | Create a new role group |
| **/user/roles/group/{id}** | _(GET)_ | Pull details for a single role group |
| **/user/roles/group/{id}** | _(POST)_ | Update a role group |
| **/user/roles/group/{id}/users** | _(GET)_ | Show all users in a group |
| **/user/roles/group/{id}/users** | _(POST)_ | Update users in the group |
| **/user/roles/group/{id}/role** | _(POST)_ | Add or remove roles from the group |