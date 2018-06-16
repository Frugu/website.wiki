# Structure
| Column name | Type                           | Description            |
| ----------- | ------------------------------ | ---------------------- |
| id          | string                         | UUID (version 2)       |
| name        | string                         | Name of the Category   |
| slug        | string                         | Slug of the Name       |
| parent      | @[Category](Entity---Category) | Parent of the Category |
| type        | enum:group,forum               | Type of the Category   |

## Types
- Group: Used to regroup multiple categories under same label
- Forum: Regroup posts about same topic