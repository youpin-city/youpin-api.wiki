| Role | String constant | Permissions |
|------|------|------|
| Super Admin | `'super_admin'` | Able to do everything |
| Organization Admin | `'organization_admin'` |See all issues of all department in his/her organization <br/> - unverified (pending) issues <br/> - verified (unassigned) issues <br/> - assigned/processing/resolved issues of each department <br/> - resolved/rejected/archived issues |
| Department Admin| `'department_admin'` | - See only assigned issues to his/her department <br/> - Able to assign an issue to a Department Worker |
| Department Worker| `'department_worker'` | - See only issues assigned by his/her Department Admin |

## Related model
User model (`src/services/user/user-model.js`)

``` javascript
User.role: { type: String, required: true }
```