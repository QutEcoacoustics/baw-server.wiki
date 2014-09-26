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

The rows are the items that can be set, the columns specify the settings and result.

Possible options:
 - Project Anon. Level: `none`, `read`, `write`
 - Project Logged-In Level: `none`, `read`, `write`
 - Permission User Id: `integer` or `null`
 - Permission Project Id:  `integer` or `null`
 - Permission Level: `read`, `write`, `own`
 - Current User:  `integer` or `null`
 - Current Project:  `integer` or `null`
 - Resulting Level: `none`, `read`, `write`, `own`

<table>
<caption>truth table</caption>
<thead>
<tr>
<th>Project Anon. Level</th>
<th>Project Logged-In Level</th>
<th>Permission User Id</th>
<th>Permission Project Id</th>
<th>Permission Level</th>
<th>Current User</th>
<th>Current Project</th>
<th>Resulting Level</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>