# Pin Specification

## Status

This is a list of all statuses. Under Saraban and Physical column showed what next statuses are possible for each role. **Note:** `Archived` pin will be treated as a flag, not status.

| Status | Description | Saraban | Physical |
| ----- |------| ----- | ----- |
| Pending | | Unassigned<br>Assigned<br>Processing<br>Resolved<br>Rejected<br>Duplicated | n/a |
| Unassigned (Verified) | | Assigned<br>Processing<br>Resolved<br>Rejected<br>Duplicated | n/a |
| Assigned | | Unassigned<br>Processing<br>Resolved<br>Rejected<br>Duplicated | Unassigned<br>Processing |
| Processing | | Unassigned<br>Assigned<br>Resolved<br>Rejected<br>Duplicated | Unassigned<br>Resolved |
| Resolved | | Unassigned<br>Assigned<br>Processing<br>Rejected<br>Duplicated | n/a |
| Rejected | | Unassigned<br>Assigned<br>Processing<br>Resolved<br>Duplicated| n/a |
| Duplicated | | Unassigned<br>Assigned<br>Processing<br>Resolved<br>Rejected| n/a |

## Location

Pin location can be represented in various forms. Minimum requirement is Geo Point. Some may argue that too should be optional because many client applications (e.g. web version of Facebook messenger) do not support Share Location. But for current specification, Geo Point is mandatory.

- **Geo Point** Latitude, longitude
- **Place Name** (optional) This can be derived from Facebook's place name
- **Location Description** (optional) More details such as room number, floor, etc.

