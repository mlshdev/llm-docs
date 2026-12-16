> Pinned source for ZITADEL v4.22.1: [apps/docs/content/guides/manage/console/administrators.mdx](https://github.com/zitadel/zitadel/blob/1b27e35f3973b17da0ce04e6bbef114264401837/apps/docs/content/guides/manage/console/administrators.mdx)
> Canonical documentation: https://zitadel.com/docs/guides/manage/console/administrators

> **Terminology update**
>
> The term Administrators replaces Members, Memberships, Managers; they all refer to the same functionality.

Administrators are [users or service accounts](https://zitadel.com/docs/guides/manage/console/users-overview) who have permission to manage resources within ZITADEL.

Administrator permissions can be assigned to different levels in ZITADEL:

- **IAM Administrators**: This is the highest level. Users with IAM Administrator roles are able to manage the whole [Instance](https://zitadel.com/docs/concepts/structure/instance).
- **Organization Administrators**: Administrators at the Organization level are able to view or manage everything, according to their permissions, within the granted [Organization](https://zitadel.com/docs/guides/manage/console/organizations-overview).
- **Project Administrators**: In this level the user is able to manage a [project](https://zitadel.com/docs/guides/manage/console/projects-overview).
- **Project Grant Administrators**: The project grant administrator manages [projects granted](https://zitadel.com/docs/concepts/structure/granted_projects) by another organization.

The scope of the administrators is restricted based on their level.
Which means that an administrator, assigned to one organization, will have access only to the resources and settings of that organization.
Only the Administrators on the instance level can view resources, such as users, across all organizations.

To configure administrators in ZITADEL, go to the resource where you like to add it (e.g., Instance, Organization, Project, GrantedProject).
In the right part of the management console you can find **ADMINISTRATORS** in the details part. Here you have a list of the current administrators and can add a new one.

![Administrators](https://raw.githubusercontent.com/zitadel/zitadel/1b27e35f3973b17da0ce04e6bbef114264401837/apps/docs/public/img/guides/console/administrators.png)

When adding a new administrator, you can select multiple roles, some of which are only allowed to read data.
This can be especially useful if you add service account for one of your projects where you only need read access.

By default, you will only search for users within the selected organization. If you like to give a role to a user outside the organization, you need to switch to the global search and type the exact loginname of the users. This will prevent users from guessing users from other organizations.

![Administrators](https://raw.githubusercontent.com/zitadel/zitadel/1b27e35f3973b17da0ce04e6bbef114264401837/apps/docs/public/img/guides/console/add_administrator.png)

> **Note**
>
> For separation of instance administrators from application organizations, login settings alignment, and login client hygiene, see [Hardening instance administrators](https://zitadel.com/docs/guides/manage/console/administrator-hardening).

## Roles

| Name                          | Role                             | Description                                                                                                                                                            |
| ----------------------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Instance Owner                | IAM\_OWNER                       | Manage the Instance, manage all organizations with their content                                                                                                       |
| Instance Owner Viewer         | IAM\_OWNER\_VIEWER               | View the Instance and view all organizations with their content                                                                                                        |
| Instance Org Manager          | IAM\_ORG\_MANAGER                | Manage all organizations including their policies, projects and users. Includes the credentials of every user, see [Roles that manage users](#roles-that-manage-users) |
| Instance User Manager         | IAM\_USER\_MANAGER               | Manage all users and their authorizations over all organizations. Includes the credentials of every user, see [Roles that manage users](#roles-that-manage-users)      |
| Instance Admin Impersonator   | IAM\_ADMIN\_IMPERSONATOR         | Allow impersonation of admin and end users from all organizations                                                                                                      |
| Instance Impersonator         | IAM\_END\_USER\_IMPERSONATOR     | Allow impersonation of end users from all organizations                                                                                                                |
| Instance Login Client         | IAM\_LOGIN\_CLIENT               | Get all permissions needed to implement your own Login UI.                                                                                                             |
| Org Owner                     | ORG\_OWNER                       | Manage everything within an organization                                                                                                                               |
| Org Owner Viewer              | ORG\_OWNER\_VIEWER               | View everything within an organization                                                                                                                                 |
| Org User Manager              | ORG\_USER\_MANAGER               | Manage users and their authorizations within an organization                                                                                                           |
| Org User Permission Editor    | ORG\_USER\_PERMISSION\_EDITOR    | Manage user grants and view everything needed for this                                                                                                                 |
| Org Project Permission Editor | ORG\_PROJECT\_PERMISSION\_EDITOR | Grant Projects to other organizations and view everything needed for this                                                                                              |
| Org Project Creator           | ORG\_PROJECT\_CREATOR            | This role is used for users in the global organization. They are allowed to create projects and manage them.                                                           |
| Org Dynamic Client Registrar  | ORG\_DYNAMIC\_CLIENT\_REGISTRAR  | Register OAuth 2.0 clients through the [dynamic client registration](https://zitadel.com/docs/guides/integrate/dynamic-client-registration) endpoint, and nothing else |
| Org Admin Impersonator        | ORG\_ADMIN\_IMPERSONATOR         | Allow impersonation of admin and end users from the organization                                                                                                       |
| Org Impersonator              | ORG\_END\_USER\_IMPERSONATOR     | Allow impersonation of end users from the organization                                                                                                                 |
| Project Owner                 | PROJECT\_OWNER                   | Manage everything within a project. This includes to grant users for the project.                                                                                      |
| Project Owner Viewer          | PROJECT\_OWNER\_VIEWER           | View everything within a project.                                                                                                                                      |
| Project Owner Global          | PROJECT\_OWNER\_GLOBAL           | Same as PROJECT\_OWNER, but in the global organization.                                                                                                                |
| Project Owner Viewer Global   | PROJECT\_OWNER\_VIEWER\_GLOBAL   | Same as PROJECT\_OWNER\_VIEWER, but in the global organization.                                                                                                        |
| Project Grant Owner           | PROJECT\_GRANT\_OWNER            | Same as PROJECT\_OWNER but for a granted project.                                                                                                                      |
| Org User Self Manager         | ORG\_USER\_SELF\_MANAGER         | Grants a user permission to read policies and delete their own account.                                                                                                |
| Self Management Global        | SELF\_MANAGEMENT\_GLOBAL         | Grants a user permission to create organizations, read policies, and delete their own account, in the global organization.                                             |

### Roles that manage users

Roles are sets of permissions. They are not a hierarchy: ZITADEL does not compare the roles of the caller with the roles of the user being managed.

A role that can manage users can also manage their credentials. With `user.write`, an Administrator can create personal access tokens, keys and client secrets for Service Accounts, and set passwords or remove authentication factors for Users (Human). This applies to every user in scope of the role, including users who hold a more powerful role.

| Role                                                                   | Scope of user management                                                                             |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `IAM_OWNER`, `IAM_ORG_MANAGER`, `IAM_USER_MANAGER`, `IAM_LOGIN_CLIENT` | Every user in every Organization of the Instance, including users with `IAM_OWNER`                   |
| `ORG_OWNER`, `ORG_USER_MANAGER`                                        | Every user in the Organization, including Instance Administrators whose user is in that Organization |

> **Treat instance-wide user management like Instance Owner**
>
> An Administrator with `IAM_ORG_MANAGER` or `IAM_USER_MANAGER` can create a personal access token for a Service Account that holds `IAM_OWNER` and then act with that role.
> Not having `iam.member.write` only means these roles cannot change Instance Administrators directly.
> Grant `IAM_ORG_MANAGER` and `IAM_USER_MANAGER` only to users and Service Accounts you would also trust with `IAM_OWNER`, and protect their credentials the same way.

See [Hardening instance administrators](https://zitadel.com/docs/guides/manage/console/administrator-hardening) for the recommended layout and monitoring.

## Configure roles

If you run a self-hosted ZITADEL instance, you can define your custom roles by overwriting the defaults.yaml
In the InternalAuthZ section you will find all the roles and which permissions they have.

Example:

```bash
InternalAuthZ:
  RolePermissionMappings:
    - Role: "IAM_OWNER"
      Permissions:
        - "iam.read"
        - "iam.write"
```

## Administrator Permission Matrix

This table is generated dynamically from our settings file.
