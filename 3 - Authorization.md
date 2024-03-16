# Authorization
SympAuthy is an authorization server. It defines how users interacts with resources. 

The authorization works on two design principles:
- user can be granted [permission](#permissions) to perform on a [resource](#resources) or on a group of resources.
- user can be granted a [role](#roles).

## Resources
This project assume your resources have an hierarchical organization. For example, members can only exists if they are member of an organization. 

### Resource fully qualified name (fqn)
The resource fully qualified name identifies a resource or a type of resources.

```<resource type>(.<resource id>(.<resource type>(.<resource id>)?)+)?```
- ```<resource type>``` identifies the resources of the given type as a whole. **Ex.** all the organizations: ```org```
- ```<resource type>.<resource id>``` identifies a specific resource of the given type. **Ex.** an organization: ```org.8a2f4540-8c7b-4987-be8f-16d252e9ff68```
- ```<resource type>.<resource id>.<sub resource type>``` **Ex.** members of an organization: ```org.8a2f4540-8c7b-4987-be8f-16d252e9ff68.members```
- ```<resource type>.<resource id>.<sub resource type>.<sub resource id>``` **Ex.** a member of an organization ```org.8a2f4540-8c7b-4987-be8f-16d252e9ff68.members.d15b5c2f-39c9-41d2-a589-ad77c5ff726f```

## Permissions
A permission allow a user to perform an action on a resource or a type of resources.

A permission will be represented by the following ```<resource fqn|resource group>:<action>```:
- ```<resource fqn>```: the fully qualified name of the resource. **Ex.** ```org```.
- ```<action>```: the name of the action. **Ex.** ```list```.

### Examples
- ```org:create```: Allow to create an organization.
- ```org.8a2f4540-8c7b-4987-be8f-16d252e9ff68.members:list```: List all members of the 8a2f4540-8c7b-4987-be8f-16d252e9ff68 organization.

## Roles
A role is a collection of permissions. Each user that will be granted the role, will be granted all permissions that are part of the role.

### Parametrized role
The identifier of a role can contains one or more variables. They are identified in the role fully qualified name: ```{variable}```.

#### Example
We create the role for a member of an organization: ```{orgId}.member```. It grants the permissions:
- ```org.{orgId}.tournaments:list.open```: Member can list tournaments that are open for registration.

Therefore if an end- user has the role ```8a2f4540-8c7b-4987-be8f-16d252e9ff68.member```, it will be granted the permission ```org.8a2f4540-8c7b-4987-be8f-16d252e9ff68.tournaments:list.open```.

<!--stackedit_data:
eyJoaXN0b3J5IjpbMzY4MjU0OTgyLDQ5NjAxMTUzMl19
-->