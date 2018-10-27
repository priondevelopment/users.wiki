Welcome to Prion Users, the user, account and permission management endpoints for your api.

# Users
A user is a single sign-in used to login to your API. A username (the user's email address) and password are required for authentication.

# Account
An account is a group of users. It allows users to share their data with other users. When a user is created, we also create an account for them (automatically). All data should be associated to an account and not to a user. This gives us the ability to add/remove any user from an account - including the individual who setup the account.

# Permissions
Permissions limit a user's access into the API. There's two levels of permissions, platform permissions and account permissions. Platform permissions manage the access of a user to the entire platform (for sales, IT and support). Account permission limits access of a user to a specific account.

## Permission Organization
At the highest level, `account_permissions` control access on an individual user level to each account. `account_permissions` are applied on the external_user and internal_user middleware and in controllers. In the platform, you should use the slug field to check for permissions.

When an account is setup, some `account_permissions` are provided by default. These permissions cannot be removed and are necessary to manage the application. Examples of permissions include:
* Manage Users
* View Users
* Change User Permissions
* Create API Credentials

| Table | Description |
|:----- |:----------- |
| account_permissions | All of the permissions of the platform, included automatically generated/default permissions and custom permissions. |
| account_permission_users | Associating users to a permission. These permissions are set by a user and override anything in `account_group_users` |
| account_groups | Groupings of permissions. |
| account_group_users | Associating a user to a permission group. Whenever a change is made to a group, the change is automatically applied to the users in the group. |
| account_group_permissions | Linking account permissions to a group |


# Roles
Roles control access granted to each user through internal_admin middleware. Roles define the access each user in your company has to the platform. Roles provide higher-level access than permissions. People outside your company should not be granted access to roles unless they are contracting directly for you.

| Table | Description |
|:----- |:----------- |
| roles | All of the roles that can be assigned to a user. These roles allow a user to interact with the platform |
| role_users | Associating a role to a user. Roles assigned in this table are done on a user-by-user basis and override `role_group_users` |
| role_groups | Groups of roles, can be assigned to users. |
| role_group_users | Assigning users to a role group. When a user is assigned to a role group, any changes to the role group will automatically apply to all users in the group. |