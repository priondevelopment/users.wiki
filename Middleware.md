Roles/permissions are automatically handled in the middleware. The following documentation is how to require a user to have a specific role or permissions to access a route.

# Permission
On page load, we automatically look for a logged in user and pull all user permissions. Before loading a route, we compare the user's permissions in the server to the required permissions for the route. If the permissions match, we allow the route to load.

To include permission middleware on a specific route:
```
->middleware('permission:{comma separated permissions}')
```

For example:
```
->middleware('permission:write-payment,read-payment,write-user,read-user')
```

# Role
To include role middleware on a specific route:
```
->middleware('role:{comma separated permissions}')
```

For example:
```
->middleware('permission:write-user,read-user,edit-user')
```