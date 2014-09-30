# Permissions

This page details the authorisation set-up and possible values for project permissions. Projects are the only model that are assigned permissions. Permissions are specified either on a Project (for anonymous access level and logged-in user access level), or via a Permission record (that includes Project, User, Level). The available access levels are, in order of abilities granted, `none`, `read`, `write`, `own`.

## Permission types

### Anonymous and logged-in access 
Anonymous and logged-in user access to a Project can be `none`, `read`, `write`. Anonymous and logged-in user access cannot be `own`.

### Per-user access
Access specified per user via a Permission can be `read`, `write`, `own`. Per user access cannot be `none`. This is implied through the lack of a specified permission.

## Permission levels

### `none`
No access to view or modify any part of the `Project`, or the `Sites`, `AudioRecordings`, or other sub-items contained by the site. The existence of the Project should not be available to a user with the `none` access level, except for enabling a user to request additional permissions.

### `read`
Non-modifying actions can be performed on the Project and all descendants. This includes viewing in lists, viewing details, and viewing and downloading audio/spectrograms/annotations/comments.

### `write`
The `read` actions and modifying actions, except for the actions listed in the `own` level. Allowed actions include modifying details for Sites in the Project, creating datasets/annotations/comments.

### `own`
The `write` actions and these special actions:
 - Change the details of the Project
 - Add and remove Sites for the Project
 - Change Permissions for the Project
 - Delete the Project

## Truth Table

The columns are the items that can be set, the rows specify the combination of settings. 

The project id is always available (as this is what is being checked). 

The user id may be available. If no user is logged in, the user id is `null`.

The Permission level is chosen by selecting the Permission records matching the current user id and current project id, then selecting the record with the highest level. If no Permission records match the current user id and current project id, or the current user id is `null`, then Permission Level is `none` (i.e. Permission level cannot be `null`).

Possible options:
 - Project Anon. Level
    - stored: `none`, `read`, `write`
 - Project Logged-In Level
    - stored: `none`, `read`, `write`
 - Permission Level
    - when Project and User Id match a stored record: `read`, `write`, `own`
    - implicit when no matches from stored: `none`
 - Current User Id
    - when logged in: `integer`
    - when no logged in: `null`
 - Resulting Level: `none`, `read`, `write`, `own`

<table>
    <thead>
    <tr>
        <th>Anonymous Level</th>
        <th>Logged In Level</th>
        <th>Permission Level</th>
        <th>User Id</th>
        <th>Result</th>
        <th>Notes</th>
    </tr>
    </thead>
    <tbody>
    <!-- guest user -->
    <tr>
        <td>none</td>
        <td>none</td>
        <td>none</td>
        <td>null</td>
        <td>none</td>
        <td>Guest user for a Project that does not allow anon or logged-in access.</td>
    </tr>
    <tr>
        <td>read</td>
        <td>none</td>
        <td>none</td>
        <td>null</td>
        <td>read</td>
        <td>Guest user for a Project that gives anon users read access, but logged-in users no access.</td>
    </tr>
    <tr>
        <td>none</td>
        <td>read</td>
        <td>none</td>
        <td>null</td>
        <td>none</td>
        <td>Guest user for a Project that gives anon users no access, but logged-in users read access.</td>
    </tr>
    <tr>
        <td>none</td>
        <td>none</td>
        <td>read</td>
        <td>null</td>
        <td>none</td>
        <td>This is not possible.</td>
    </tr>
<!-- logged in user -->
    <tr>
        <td>none</td>
        <td>none</td>
        <td>none</td>
        <td>1</td>
        <td>none</td>
        <td>Logged in user for a Project that does not allow anon or logged-in access, and no recorded Permissions.</td>
    </tr>
    <tr>
        <td>read</td>
        <td>none</td>
        <td>none</td>
        <td>1</td>
        <td>none</td>
        <td>Logged in user for a Project that gives anon users read access, but logged-in users no access, and no matching Permission.</td>
    </tr>
    <tr>
        <td>none</td>
        <td>read</td>
        <td>none</td>
        <td>1</td>
        <td>read</td>
        <td>Logged in user for a Project that gives anon users no access, but logged-in users read access, and no matching Permission.</td>
    </tr>
    <tr>
        <td>none</td>
        <td>none</td>
        <td>read</td>
        <td>1</td>
        <td>read</td>
        <td>Logged in user for a Project that gives anon users no access, logged-in users no access, and there is a matching Permission.</td>
    </tr>
<!-- mixtures -->
    <tr>
        <td>read</td>
        <td>write</td>
        <td>none</td>
        <td>1</td>
        <td>write</td>
        <td>Logged in user for a Project that gives anon users read access, logged-in users write access, and no matching Permission.</td>
    </tr>
    <tr>
        <td>read</td>
        <td>write</td>
        <td>none</td>
        <td>null</td>
        <td>read</td>
        <td>Guest user for a Project that gives anon users read access, logged-in users write access, and no matching Permission.</td>
    </tr>
    <tr>
        <td>read</td>
        <td>write</td>
        <td>read</td>
        <td>1</td>
        <td>write</td>
        <td>Logged in user for a Project that gives anon users read access, logged-in users write access, and matching Permission.</td>
    </tr>
    <tr>
        <td>read</td>
        <td>write</td>
        <td>own</td>
        <td>1</td>
        <td>own</td>
        <td>Logged in user for a Project that gives anon users read access, logged-in users write access, and matching Permission.</td>
    </tr>
    </tbody>
</table>