The Privileges route deserves special mention. This route is used to manage permissions granted to roles.

<img width="650" height="441" alt="image" src="https://github.com/user-attachments/assets/e8b207df-707d-45e3-8845-3480bd8d16a2" />

To begin, select a role from the dropdown. The permissions assigned to the role will be displayed. For each resource there are four permissions - `Create`, `View`, `Edit` and `Delete`. For each permission there are three options - `None`, `Own` and `All`. 

`All` and `Own` refer to resource ownership. `All` means the permission will have right over all instances of the resource, irrespective of the ownership. `Own` means the permission will only have rights over those instances of the resource that were created by the permission holder. `None` is the default and is used to un-assign a previously assigned permission. 

Whenever a new route or role is created, it will need to be granted permission before it can be accessed from the UI.